# Laravel（lara）EC2 + Ansible デプロイ計画

## 1. 目的とスコープ

3 台の EC2（Ansible マスター / アプリケーション / DB）上に、既存 Laravel プロジェクト **lara** を Ansible で構築・デプロイする。

| 項目 | 方針 |
|------|------|
| OS | Amazon Linux 2023（AMI: SSM `al2023-ami-kernel-default-x86_64`） |
| DB | MariaDB |
| アプリ | [https://github.com/Nikeda-cafe/laravel11.git](https://github.com/Nikeda-cafe/laravel11.git) の `main` を clone（実装雛形はリポジトリ直下の `playbooks/` と `roles/`） |
| 既存資産 | 本リポジトリの `install-nginx.yml` をアプリ層用に発展させる |

**スコープ内**

- MariaDB のインストール・DB/ユーザー作成
- アプリサーバーへの PHP 8.5 + Composer + nginx + PHP-FPM
- lara の clone / 依存関係インストール / `.env` / マイグレーション
- セキュリティグループ・ファイアウォールの設計指針（Ansible で可能な範囲）

**スコープ外（初期リリース）**

- ElastiCache / マネージド Redis（代替としてアプリサーバー上の Redis を計画に含める）
- CI/CD（GitHub Actions は lara 側に既存。EC2 デプロイ連携は別フェーズ）
- TLS（ACM + ALB 等）は任意フェーズとして末尾に記載

---

## 2. 前提条件

### 2.1 EC2 役割

| ホスト群（案） | 役割 | 主なソフトウェア |
|----------------|------|------------------|
| `control`（ローカル / マスター） | プレイブック実行 | Ansible、Git、（任意）lara の `../lara` チェックアウト |
| `app` | Web + アプリ | nginx、php-fpm 8.5、Composer、Redis 6（キャッシュ用）、Laravel |
| `db` | データベース | MariaDB |

マスターは **管理用** とし、本番トラフィックは `app` のみで受ける想定。

### 2.2 lara の技術要件（参照）

- PHP **^8.2**、Laravel **11.x**（`composer.json`）
- DB: MySQL 互換（MariaDB で可）。`.env.example` では `DB_DATABASE=app`、`DB_USERNAME=app`
- `SESSION_DRIVER=database`、`QUEUE_CONNECTION=database`
- `CACHE_STORE=redis`（Docker では Valkey）。EC2 では **Redis を app 上に同居**させるか、キャッシュドライバを一時的に `database` / `file` に変更する（後述）

### 2.3 ネットワーク

- マスター → `app` / `db`: SSH（22）
- インターネット → `app`: HTTP 80（検証用。本番は 443 推奨）
- `app` → `db`: MariaDB **3306**（プライベート IP。SG で app のみ許可）
- `app` → Redis: **127.0.0.1:6379**（同居の場合）

### 2.4 マスター上のディレクトリ構成（想定）

```
/home/ec2-user/projects/
  ansible/          # 本リポジトリ
  lara/             # ../lara（デプロイ対象）
```

---

## 3. アーキテクチャ概要

```mermaid
flowchart LR
  subgraph Internet
    User[Browser]
  end
  subgraph VPC
  Master[Ansible Master]
  App[App EC2\nnginx + php-fpm + Laravel + Redis]
  DB[(DB EC2\nMariaDB)]
  end
  User -->|HTTP :80| App
  Master -->|SSH + ansible-playbook| App
  Master -->|SSH + ansible-playbook| DB
  App -->|3306| DB
  App -->|6379 localhost| App
```

**リクエスト経路**: nginx（`root` → `public/`）→ php-fpm → Laravel。DB は `db` ホストのプライベート IP。

nginx 設定の参考: lara リポジトリの `docker/nginx/default.conf`（`try_files` + `fastcgi_pass`）。

---

## 4. Ansible リポジトリ拡張案

### 4.1 推奨ディレクトリ構成

```
ansible/
  ansible.cfg
  inventories/
    production/
      hosts.ini
      group_vars/
        all.yml
        app.yml
        db.yml
      host_vars/          # 必要に応じて
  playbooks/
    site.yml              # 全体オーケストレーション
    db.yml                # MariaDB のみ
    app-stack.yml         # PHP / nginx / Redis
    laravel-deploy.yml    # clone / composer / artisan
  roles/
    mariadb/
    php/
    nginx_laravel/
    redis/
    laravel_app/
  docs/
    laravel-ec2-ansible-plan.md   # 本ドキュメント
  install-nginx.yml             # 既存（app-stack へ統合後は非推奨化可）
```

### 4.2 インベントリ例（`hosts.ini`）

```ini
[app]
app1 ansible_host=<APP_PRIVATE_OR_PUBLIC_IP> ansible_user=ec2-user

[db]
db1 ansible_host=<DB_PRIVATE_IP> ansible_user=ec2-user

[app:vars]
laravel_root=/var/www/lara
laravel_app_url=http://<APP_PUBLIC_IP>

[db:vars]
mariadb_bind_address=0.0.0.0   # app からの接続のみ SG で制限すること
```

マスターで実行する場合、`ansible.cfg` の `inventory` を `inventories/production/hosts.ini` に向ける。

### 4.3 実行順序（`site.yml`）

1. `db.yml` — MariaDB 構築（`db` グループ）
2. `app-stack.yml` — PHP / nginx / Redis（`app` グループ）
3. `laravel-deploy.yml` — Git・Composer・Artisan（`app` グループ）

DB を先に立ち上げ、`app` から疎通確認後にマイグレーションを行う。

---

## 5. フェーズ別タスク詳細

### Phase 0: マスター準備

| # | タスク | 備考 |
|---|--------|------|
| 0.1 | `dnf install ansible-core git`（未導入時） | Amazon Linux 2023 |
| 0.2 | SSH 鍵を `app` / `db` に配布（または EC2 同一キーペア） | `~/.ssh/config` 推奨 |
| 0.3 | 本リポジトリと `../lara` をマスターに配置 | lara はデプロイ用にリモート URL があればそれを優先 |
| 0.4 | `ansible -m ping all` で疎通確認 | |

### Phase 1: DB サーバー（`db`）— MariaDB

| # | タスク | 実装メモ |
|---|--------|----------|
| 1.1 | MariaDB パッケージインストール | AL2023: `dnf install mariadb105-server`（サービス名は `mariadb`） |
| 1.2 | `mariadb` サービス有効化・起動 | `systemd` |
| 1.3 | root パスワード / セキュアインストール | Ansible Vault で `db_root_password` |
| 1.4 | DB `app`、ユーザー `app`、権限付与 | lara `.env.example` に合わせる |
| 1.5 | `bind-address` とファイアウォール | app サブネット / セキュリティグループのみ 3306 許可 |

**Ansible モジュール案**: `ansible.builtin.dnf`, `ansible.builtin.systemd`, `community.mysql.mysql_db`, `community.mysql.mysql_user`（`community.mysql` コレクション要インストール）。AL2023 の Python は externally managed なので PyMySQL は `pip install --break-system-packages`。

### Phase 2: アプリサーバー（`app`）— ランタイム

#### 2.A PHP 8.5（lara は ^8.2。AL2023 の `php8.5` を使う）

Amazon Linux 2023 には `amazon-linux-extras` がない。PHP は dnf の `php8.5` 系を入れる。

| # | タスク | 備考 |
|---|--------|------|
| 2.1 | `php8.5`、`php8.5-fpm`、`php8.5-cli`、拡張 | `mbstring`, `xml`, `mysqlnd`, `bcmath`, `gd`, `process`。opcache は `php8.5-common`。Redis は `php8.5-pecl-redis6` |
| 2.2 | Composer グローバルインストール | `/usr/local/bin/composer` |
| 2.3 | nginx（既存 `install-nginx.yml` をベース） | AL2023 は `dnf install nginx`。extras は使わない |
| 2.4 | nginx バーチャルホスト | `root` = `{{ laravel_root }}/public`、`fastcgi_pass` unix socket または 127.0.0.1:9000 |
| 2.5 | php-fpm プールユーザーと `laravel_root` の所有者整合 | 通常 `nginx` または専用 `laravel` ユーザー |
| 2.6 | Redis | `dnf install redis6`。サービス名は `redis6`。`.env` の `REDIS_HOST=127.0.0.1`、`REDIS_CLIENT=phpredis` |

#### 2.B セキュリティ・FW

| # | タスク |
|---|--------|
| 2.7 | `firewalld` 未使用時は SG のみでよい（AWS では SG が主） |
| 2.8 | SELinux: Enforcing のとき `httpd_can_network_connect` が必要な場合あり（AL2023 既定は Permissive） |

### Phase 3: Laravel デプロイ（`app`）

#### 3.1 ソース取得（`../lara` / Git clone）

アプリサーバー上では兄弟パス `../lara` は存在しないため、次のいずれかを採用する。

| 方式 | 説明 | 推奨度 |
|------|------|--------|
| **A. リモート URL** | `ansible.builtin.git` で `repo: git@github.com:.../lara.git` を `{{ laravel_root }}` に clone | 本番向け |
| **B. マスターから同期** | マスターの `../lara` を `synchronize` / `archive` で app へ（初回・オフライン） | 検証・プライベート Git 未整備時 |
| **C. マスターで clone 後 push** | マスターに `../lara` があり、app は同一 remote を clone | 開発フローと一致 |

**計画上のデフォルト**: 変数 `lara_git_repo` にリモート URL を設定し **`git clone` を正式手順**とする。ローカル開発のパス `../lara` は「マスター上の作業コピー」としてドキュメント化する。

| # | タスク |
|---|--------|
| 3.2 | `git` で `{{ laravel_root }}` に配置（`version`: ブランチ / タグ） |
| 3.3 | `composer install --no-dev --optimize-autoloader` | 本番。検証環境では `--no-dev` 省略可 |
| 3.4 | `.env` テンプレート配置 | `group_vars/app.yml` + Vault |
| 3.5 | `php artisan key:generate`（初回のみ） | `.env` に `APP_KEY` が空のとき |
| 3.6 | `storage` / `bootstrap/cache` 権限 | `chmod` / `chown` |
| 3.7 | `php artisan migrate --force` | `--seed` は検証時のみ明示 |
| 3.8 | （任意）`php artisan config:cache` `route:cache` `view:cache` | 本番最適化 |

#### 3.2 `.env` 主要項目（app 向け）

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL={{ laravel_app_url }}

DB_CONNECTION=mysql
DB_HOST={{ db_private_ip }}    # inventories から注入
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD={{ vault_db_app_password }}

SESSION_DRIVER=database
QUEUE_CONNECTION=database

CACHE_STORE=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

Redis を入れない最小構成にする場合は `CACHE_STORE=database` に変更し、Redis ロールをスキップ可能とする。

#### 3.3 フロントアセット

lara に `public/build` がリポジトリに含まれるか、サーバーで `npm ci && npm run build` が必要かをデプロイ前に確認する。

- **ビルド成果物を Git に含める** → app では Node 不要
- **含めない** → app に Node.js を入れデプロイタスクに Vite ビルドを追加

### Phase 4: 検証

| # | チェック |
|---|----------|
| 4.1 | `curl -I http://<APP_IP>/` → 200 |
| 4.2 | `curl http://<APP_IP>/api/v1/users` → lara README の API 例 |
| 4.3 | app 上で `php artisan migrate:status` |
| 4.4 | DB ホストで `app` ユーザー接続ログ / エラーなし |

### Phase 5（任意）: HTTPS・運用

- ALB + ACM、または Certbot（nginx）
- `supervisor` + `php artisan queue:work`（QUEUE が database の場合）
- ログローテーション、`php-fpm` / nginx のチューニング

---

## 6. 変数・秘密情報（Ansible Vault）

| 変数名（例） | 用途 |
|--------------|------|
| `vault_db_root_password` | MariaDB root |
| `vault_db_app_password` | ユーザー `app` |
| `lara_git_repo` | clone URL（平文可） |
| `vault_git_deploy_key` | プライベート repo 用（必要時） |

Vault ファイル例: `inventories/production/group_vars/vault.yml`（`ansible-vault encrypt`）。

**リポジトリに `.env` 本番値や鍵をコミットしない。**

---

## 7. 既存 `install-nginx.yml` との関係

- 現行プレイブックは `hosts: dev` で静的 HTML を配置している。
- 本計画では **ロール `nginx_laravel`** に統合し、`root` を Laravel `public` に変更、`fastcgi_pass` を追加する。
- 移行完了後、`install-nginx.yml` は README で「レガシー」とし、`site.yml` を正とする。

---

## 8. リスクと対策

| リスク | 対策 |
|--------|------|
| AL2023 で PHP のパッケージ名がバージョン付き | `php8.5-*` をロール `php` に固定する。`amazon-linux-extras` は使わない |
| MariaDB への外部暴露 | SG で app のみ。可能なら DB はプライベートサブネットのみ |
| lara の Redis 依存 | app に Redis を同居、または `CACHE_STORE` を変更 |
| `migrate` 失敗 | DB フェーズ完了・疎通テストタスクを `laravel-deploy` の前に挿入 |
| Git `../lara` を app でそのまま使えない | 本計画 3.1 の方式 A/B/C をインベントリ変数で明示 |

---

## 9. 実装チェックリスト（プレイブック作成用）

- [x] `ansible.cfg` / `inventories/production/hosts.ini`
- [x] `community.mysql` コレクション（`requirements.yml`）
- [x] ロール `mariadb`
- [x] ロール `php`（PHP 8.5 + fpm + 拡張）
- [x] ロール `nginx_laravel`（既存 nginx タスクの移植）
- [x] ロール `redis`
- [x] ロール `laravel_app`（git / composer / env / artisan / permissions）
- [x] `playbooks/site.yml` および個別 playbook
- [x] Vault 変数テンプレート（`vault.yml.example`）
- [x] README に実行コマンド例（`ansible-playbook playbooks/site.yml`）

---

## 10. 実行コマンド例（完成後）

```bash
cd /home/ec2-user/projects/ansible
ansible-galaxy collection install -r requirements.yml   # 作成後
ansible-playbook -i inventories/production/hosts.ini playbooks/site.yml --ask-vault-pass
```

部分実行:

```bash
ansible-playbook -i inventories/production/hosts.ini playbooks/db.yml
ansible-playbook -i inventories/production/hosts.ini playbooks/laravel-deploy.yml
```

---

## 11. 参照

- lara: `composer.json`（PHP ^8.2 / Laravel ^11.31）
- lara: `.env.example`（DB / Session / Cache）
- lara: `docker/nginx/default.conf`（nginx 設定のベース）
- 本リポジトリ: `install-nginx.yml`（AL2023 の dnf nginx）

---

*ドキュメント版本: 1.1 — Git URL は `https://github.com/Nikeda-cafe/laravel11.git`（`main`）。雛形はリポジトリ直下に追加済み。実行前に `hosts.ini` の IP と Vault パスワードを確定すること。*