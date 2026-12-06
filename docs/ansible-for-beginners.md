# Ansible 初心者向け：このリポジトリの読み方

この文書は「何がどこにあり、実行すると何が起きるか」だけをまとめたものです。設計の詳細は [laravel-ec2-ansible-plan.md](laravel-ec2-ansible-plan.md) を参照してください。

## 用語（最小限）

| 用語 | このリポジトリでの意味 |
|------|------------------------|
| **インベントリ** | どのサーバーに繋ぐか。`inventories/production/hosts.ini` の `app1` / `db1` |
| **グループ** | サーバーのまとまり。`[app]` と `[db]` がプレイブックの `hosts:` と対応 |
| **変数** | 設定値。非秘密は `group_vars/all/vars.yml`、パスワードは暗号化した `vault.yml` |
| **プレイブック** | 「どのグループに何をするか」を書いた YAML |
| **ロール** | 再利用可能な作業のまとまり（`roles/mariadb` など）。中身は主に `tasks/main.yml` |

## 実行の入口

本番一式は **リポジトリ直下** から:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --ask-vault-pass
```

`ansible.cfg` がインベントリと SSH 鍵の既定を読むので、`-i` は通常不要です。

## site.yml がやること（順番が重要）

```text
site.yml
  ├── playbooks/db.yml          … db1 に MariaDB
  ├── playbooks/app-stack.yml   … app1 に Redis / nginx / PHP
  └── playbooks/laravel-deploy.yml … app1 に Laravel を配置
```

DB を先に用意してから、アプリサーバーの土台を入れ、最後にアプリコードと `.env` を置きます。

## 部分実行（よく使うもの）

| コマンド | いつ使うか | Vault |
|----------|------------|-------|
| `ansible-playbook playbooks/db.yml --ask-vault-pass` | DB だけ作り直す・初回 | 要 |
| `ansible-playbook playbooks/app-stack.yml` | nginx/PHP/Redis だけ | 不要 |
| `ansible-playbook playbooks/laravel-deploy.yml --ask-vault-pass` | コード更新・migrate・.env | 要 |

ルートの `site.yml` と `playbooks/site.yml` は同じ内容です（どちらでも可）。

## app-stack で nginx を二段階にする理由

php-fpm の実行ユーザーを `nginx` に揃えるため、**先に nginx パッケージで `nginx` ユーザーを作り**、PHP を入れたあとで **Laravel 用の server 設定** を置きます。

プレイブックではロールを二回ではなく、`import_role` で処理を分けています（読みやすさのため。結果は従来と同じです）。

```yaml
# playbooks/app-stack.yml の流れ（概念）
import_role: redis
import_role: nginx_laravel の install  # パッケージのみ
import_role: php
import_role: nginx_laravel の config   # Laravel 用 nginx 設定
```

## 変数はどこを見るか

1. **全ホスト共通** — `inventories/production/group_vars/all/vars.yml`  
   Git URL、`laravel_root`、`db_host`、MariaDB 名など。
2. **秘密** — `group_vars/all/vault.yml`（`vault.yml.example` から作成して `ansible-vault encrypt`）  
   DB の root / app パスワード。
3. **ホスト一覧** — `hosts.ini` の `ansible_host`（EC2 プライベート IP）。

グループだけ変えたいときは、必要になったら `group_vars/app.yml` や `group_vars/db.yml` を新規作成すれば足ります（空ファイルは置いていません）。

## ロール一覧（中身を追うとき）

| ロール | ホスト | ざっくりした仕事 |
|--------|--------|------------------|
| `mariadb` | db | MariaDB インストール、DB `app`、ユーザー `app` |
| `redis` | app | Redis 6 |
| `nginx_laravel` | app | nginx 本体と `conf.d/laravel.conf` |
| `php` | app | PHP 8.2、php-fpm、Composer |
| `laravel_app` | app | git clone、composer、`.env`、migrate |

各ロールは `tasks/main.yml` から読むと一本道です。`nginx_laravel` だけ `install.yml` / `config.yml` に分かれており、`app-stack.yml` から順序を制御します。

## つまずきやすいポイント

- **Vault なしで ping も失敗する** — 暗号化された `vault.yml` があると、パスワードなしではインベントリ読み込み自体が失敗します（`--ask-vault-pass` を付ける）。
- **SSH** — `Permission denied (publickey)` は鍵の不一致。`ansible.cfg` の `private_key_file` または `--private-key` を EC2 のキーペアに合わせる。
- **MariaDB と Python** — `vars.yml` の `ansible_python_interpreter: /usr/bin/python3` は `community.mysql` 用。消さないでください。

## サンプルプレイブック

静的 HTML だけ載せる練習用は `playbooks/install-nginx-sample.yml`（要インベントリの `[dev]` グループ）。ルートの `install-nginx.yml` は後方互換のラッパーです。