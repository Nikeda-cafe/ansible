# Ansible で Laravel 11 を EC2 に載せる雛形

Amazon Linux 2 の 3 台構成（Ansible マスター / アプリ / MariaDB）向けです。アプリは [laravel11](https://github.com/Nikeda-cafe/laravel11.git) の `main` を clone します。

設計の背景は [docs/laravel-ec2-ansible-plan.md](docs/laravel-ec2-ansible-plan.md) を参照してください。既存の `install-nginx.yml` は静的ページ用の初期サンプルで、アプリ配信は `playbooks/site.yml` を使います。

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
| アプリケーション | グループ `app`（`app1`） | nginx、PHP 8.2（php-fpm）、Composer、Redis、Laravel |
| データベース | グループ `db`（`db1`） | MariaDB 10.5。DB 名 `app`、ユーザー `app` |

リクエストの処理は次のとおりです。

1. nginx が `/var/www/lara/public` を document root にする。
2. PHP ファイルは Unix ソケット `/run/php-fpm/www.sock` 経由で php-fpm に渡す。php-fpm の実行ユーザーは `nginx`。
3. Laravel は DB 接続先に db のプライベート IP（`db_host`）を使う。セッションとキューは MariaDB、キャッシュは app 上の Redis（`127.0.0.1:6379`）。
4. MariaDB は全インターフェースで 3306 を待ち受ける。到達範囲はセキュリティグループで app からのみに絞る。

`playbooks/site.yml` は次の順でプレイブックを読みます。DB を先に作り、ランタイムを入れてからアプリを配置します。

1. `db.yml` — ロール `mariadb`
2. `app-stack.yml` — ロール `redis`、`nginx_laravel`（パッケージのみ）、`php`、`nginx_laravel`（設定）
3. `laravel-deploy.yml` — ロール `laravel_app`

nginx を二回呼ぶのは、php-fpm を `nginx` ユーザーで動かすためです。先に nginx パッケージでユーザーを作り、PHP を入れたあとで Laravel 向けの server ブロックを置きます。

## ディレクトリ構成

```text
ansible/
├── ansible.cfg                 # inventory と roles_path の既定値
├── requirements.yml            # community.mysql
├── install-nginx.yml           # 初期サンプル（静的 HTML）。site.yml とは別
├── README.md
├── docs/
│   └── laravel-ec2-ansible-plan.md
├── inventories/production/
│   ├── hosts.ini               # app1 / db1 の IP と ansible_user
│   └── group_vars/
│       ├── all/
│       │   ├── vars.yml            # Git URL、Laravel のパス、DB 名、db_host
│       │   └── vault.yml.example   # コピーして vault.yml にし、暗号化する
│       ├── app.yml                 # app だけの上書き
│       └── db.yml                  # db だけの上書き
├── playbooks/
│   ├── site.yml                # 3 本を順に import
│   ├── db.yml
│   ├── app-stack.yml
│   └── laravel-deploy.yml
└── roles/
    ├── mariadb/                # インストール、bind-address、DB とユーザー
    ├── redis/                  # redis6 のインストールと起動
    ├── nginx_laravel/          # nginx.conf と conf.d/laravel.conf
    ├── php/                    # extras PHP 8.2、www.conf、Composer
    └── laravel_app/            # git clone、composer、.env、migrate
```

インベントリと変数の対応は次のとおりです。

- `hosts.ini` のグループ名 `app` / `db` が、各プレイブックの `hosts:` と一致する。
- `group_vars/all/vars.yml` は両方のグループに読まれる。`db_host` は db グループ先頭ホストの `ansible_host` になる。
- `group_vars/all/vault.yml` も全ホストに読まれる。`vault.yml.example` は拡張子が `.yml` ではないので自動では読まれない。
- 各ロールの `tasks/main.yml` が実処理、`templates/` が配置する設定ファイル、`handlers/` が再起動、`defaults/main.yml` があるロールはその既定値。

app 上の Laravel 配置先は `laravel_root`（既定 `/var/www/lara`）です。中身は Git の clone であり、この Ansible リポジトリにはアプリケーションコードは含まれません。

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
ansible-galaxy collection install -r requirements.yml
```

## 実行

```bash
ansible -m ping all
ansible-playbook playbooks/site.yml --ask-vault-pass
```

部分実行:

```bash
ansible-playbook playbooks/db.yml --ask-vault-pass
ansible-playbook playbooks/app-stack.yml
ansible-playbook playbooks/laravel-deploy.yml --ask-vault-pass
```

`app-stack.yml` は Vault を使いません。`db.yml` と `laravel-deploy.yml` は使います。

## ロール

| ロール | 対象 | 内容 |
|--------|------|------|
| `mariadb` | db | Amazon Linux extras の MariaDB 10.5、DB `app` / ユーザー `app` |
| `redis` | app | Redis 6（127.0.0.1） |
| `nginx_laravel` | app | nginx（document root は Laravel の `public`） |
| `php` | app | amazon-linux-extras の PHP 8.2、php-fpm、Composer |
| `laravel_app` | app | git clone、`composer install`、`.env`、`migrate` |

## 再デプロイ

`laravel-deploy.yml` を再実行すると `git` が `main` を取り込み、`composer install` と `migrate` をやり直します。`.env` は毎回テンプレートで上書きしますが、既存の `APP_KEY` は維持します。DB パスワードを Vault で変えたあとはこのプレイブックを流すと `.env` に反映されます。
