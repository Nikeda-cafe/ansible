# Ansible で Laravel 11 を EC2 に載せる雛形

Amazon Linux 2023 の 3 台構成（Ansible マスター / アプリ / MariaDB）向けです。アプリは [laravel11](https://github.com/Nikeda-cafe/laravel11.git) の `main` を clone します。

**Ansible が初めての方** → [docs/ansible-for-beginners.md](docs/ansible-for-beginners.md) から読むと、このリポジトリの地図がつかめます。

設計の背景は [docs/laravel-ec2-ansible-plan.md](docs/laravel-ec2-ansible-plan.md) を参照してください。静的ページだけの練習用は [playbooks/install-nginx-sample.yml](playbooks/install-nginx-sample.yml) です。

## アーキテクチャ

Ansible はマスター上だけで動き、SSH で app と db に処理を送ります。ブラウザからの HTTP は app だけが受けます。

```text
利用者 --HTTP:80--> app (nginx + php-fpm + Laravel + Redis)
                      |                 |
                      | 127.0.0.1:6379  | TCP 3306
                      v                 v
                    Redis            db (MariaDB 10.5)

マスター --SSH:22--> app / db   （ansible-playbook）
```

| マシン | インベントリ | 載せるもの |
|--------|----------------|------------|
| Ansible マスター | インベントリには入れない | このリポジトリ、SSH 鍵、Ansible |
| アプリケーション | グループ `app`（`app1`） | nginx、PHP 8.5（php-fpm）、Composer、Redis 6、Laravel |
| データベース | グループ `db`（`db1`） | MariaDB 10.5。DB 名 `app`、ユーザー `app` |

リクエストの処理は次のとおりです。

1. nginx が `/var/www/lara/public` を document root にする。
2. PHP ファイルは Unix ソケット `/run/php-fpm/www.sock` 経由で php-fpm に渡す。php-fpm の実行ユーザーは `nginx`。
3. Laravel は DB 接続先に db のプライベート IP（`db_host`）を使う。セッションとキューは MariaDB、キャッシュは app 上の Redis（`127.0.0.1:6379`）。
4. MariaDB は全インターフェースで 3306 を待ち受ける。到達範囲はセキュリティグループで app からのみに絞る。

## 実行（本番一式）

```bash
ansible-galaxy collection install -r requirements.yml
ansible -m ping all --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass
```

`site.yml` はリポジトリ直下にあり、次の順で `playbooks/` を実行します。

1. `db.yml` — ロール `mariadb`（**Vault 必須**）
2. `app-stack.yml` — Redis → nginx（パッケージ）→ PHP → nginx（Laravel 設定）
3. `laravel-deploy.yml` — ロール `laravel_app`（**Vault 必須**）

`playbooks/site.yml` も同じ内容です（後方互換）。

## ディレクトリ構成

```text
ansible/
├── ansible.cfg                 # inventory、roles_path、SSH 鍵の既定
├── site.yml                    # ★ 本番構築の入口
├── requirements.yml            # community.mysql
├── install-nginx.yml           # サンプルへのラッパー（後方互換）
├── README.md
├── docs/
│   ├── ansible-for-beginners.md
│   └── laravel-ec2-ansible-plan.md
├── inventories/production/
│   ├── hosts.ini               # app1 / db1 の IP と ansible_user
│   └── group_vars/all/
│       ├── vars.yml            # 共通の非秘密変数（Git URL、パス、DB 名など）
│       └── vault.yml.example   # → vault.yml にコピーして ansible-vault encrypt
├── playbooks/
│   ├── site.yml                # 後方互換（中身はルート site.yml と同じ）
│   ├── db.yml
│   ├── app-stack.yml
│   ├── laravel-deploy.yml
│   └── install-nginx-sample.yml
└── roles/
    ├── mariadb/
    ├── redis/
    ├── nginx_laravel/          # tasks/install.yml と config.yml に分割
    ├── php/
    └── laravel_app/
```

インベントリと変数:

- `hosts.ini` のグループ名 `app` / `db` が、各プレイブックの `hosts:` と一致する。
- `group_vars/all/vars.yml` と暗号化した `vault.yml` は全ホストに読まれる。
- グループ専用の上書きが必要なら `group_vars/app.yml` や `group_vars/db.yml` をそのとき作成すればよい。

app 上の Laravel 配置先は `laravel_root`（既定 `/var/www/lara`）。アプリコードは Git から取得し、この Ansible リポジトリには含めません。

## 事前準備

1. `inventories/production/hosts.ini` の `ansible_host` を app / db の IP に書き換える。
2. マスターから両ホストへ SSH できること（`ec2-user`、鍵認証）。
3. セキュリティグループ
   - マスター → app / db: TCP 22
   - 利用者 → app: TCP 80
   - app → db: TCP 3306（db はそれ以外へ 3306 を開けない）
4. Vault

```bash
cp inventories/production/group_vars/all/vault.yml.example \
   inventories/production/group_vars/all/vault.yml
# パスワードを書き換えてから暗号化
ansible-vault encrypt inventories/production/group_vars/all/vault.yml
```

## 部分実行

```bash
ansible-playbook playbooks/db.yml --ask-vault-pass
ansible-playbook playbooks/app-stack.yml
ansible-playbook playbooks/laravel-deploy.yml --ask-vault-pass
```

`app-stack.yml` は Vault を使いません。`db.yml` と `laravel-deploy.yml` は使います。

## ロール

| ロール | 対象 | 内容 |
|--------|------|------|
| `mariadb` | db | dnf の `mariadb105-server`（MariaDB 10.5）、DB `app` / ユーザー `app` |
| `redis` | app | Redis 6（サービス名 `redis6`、127.0.0.1:6379） |
| `nginx_laravel` | app | nginx（document root は Laravel の `public`） |
| `php` | app | dnf の PHP 8.5、php-fpm、php8.5-pecl-redis6、Composer |
| `laravel_app` | app | git clone、`composer install`、`npm run build`、`.env`、`migrate` |

DB ホストでは、Ansible の DB 操作用に `/opt/ansible-mariadb-venv` を作成し、PyMySQL をインストールします。DB ホストから Python パッケージの取得先への接続が必要です。

## 再デプロイ

`laravel-deploy.yml` を再実行すると `git` が `main` を取り込み、`composer install` と `migrate` をやり直します。`.env` は毎回テンプレートで上書きしますが、既存の `APP_KEY` は維持します。DB パスワードを Vault で変えたあとはこのプレイブックを流すと `.env` に反映されます。