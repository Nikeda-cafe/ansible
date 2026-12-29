# AGENTS.md

## プロジェクト概要

このリポジトリは、AnsibleでAmazon Linux 2023上にLaravel 11の実行環境を構築・デプロイするためのものです。AnsibleマスターからSSH経由でappホストとdbホストを管理します。全体の構成や利用者向けの手順は`README.md`、Ansibleの構成を読み解く説明は`docs/ansible-for-beginners.md`を参照してください。

## 構成と実行順序

- `ansible.cfg`: インベントリ、ロールパス、SSH鍵などの既定値。
- `inventories/production/hosts.ini`: `[app]`と`[db]`のホスト定義。プレイブックの`hosts:`とグループ名を一致させてください。
- `inventories/production/group_vars/all/vars.yml`: Git URL、配置先、DB接続先など秘密ではない共通変数。
- `inventories/production/group_vars/all/vault.yml`: 暗号化して使う秘密変数。ひな形は同じディレクトリの`vault.yml.example`です。
- `site.yml`: 本番構築のルート入口。次の順序を保ってください。
  1. `playbooks/db.yml` — `mariadb`ロールでDBを準備。
  2. `playbooks/app-stack.yml` — Redis、nginxパッケージ、PHP、Laravel用nginx設定を順に適用。
  3. `playbooks/laravel-deploy.yml` — `laravel_app`ロールでアプリを配置。
- `playbooks/site.yml`はルートの`site.yml`と同じ内容を保つ後方互換用の入口です。
- `roles/`には`mariadb`、`redis`、`nginx_laravel`、`php`、`laravel_app`の各ロールがあります。通常のロール処理は`tasks/main.yml`から追い、ハンドラーやテンプレートも関連ロール内に置いてください。

## 変更時の注意

- Ansibleの設定は既存のYAML・INI形式とモジュール名の流儀に合わせ、再利用可能なホスト設定はロールに、実行順序はプレイブックに記述してください。
- app基盤の順序は重要です。nginxパッケージ導入で`nginx`ユーザーを作成してからPHP/php-fpmを導入し、その後にLaravel用nginx設定を適用します。`playbooks/app-stack.yml`の順序を崩さないでください。
- `vars.yml`には秘密情報を置かず、パスワードなどはVault変数として扱ってください。`vault.yml.example`の初期値を実運用に使わないでください。
- `.env`、実パスワード、秘密鍵、Vaultの復号済み内容をコミットしないでください。Vaultが必要な操作では、暗号化済みの`vault.yml`と`--ask-vault-pass`を使用してください。
- `community.mysql`を使う処理を変更する際は、`requirements.yml`のコレクション依存関係と、共通変数`ansible_python_interpreter: /usr/bin/python3`を確認してください。
- `db`のMariaDBは3306番で待ち受けます。ネットワーク到達範囲はセキュリティグループでappからのみに制限する前提です。公開範囲を広げないでください。
- `roles/laravel_app`はデプロイ対象アプリをGitから取得します。このAnsibleリポジトリにアプリ本体を追加する前提にしないでください。
- 実ホストへの変更を伴う`ansible-playbook`実行は、依頼でデプロイが求められている場合に限ってください。設定変更の検査ではまず構文チェックや差分確認を行ってください。

## 検証

リポジトリ直下から、変更した範囲に応じて次の読み取り・検査系コマンドを使ってください。

```bash
ansible-playbook --syntax-check site.yml --ask-vault-pass
ansible-playbook --syntax-check playbooks/db.yml --ask-vault-pass
ansible-playbook --syntax-check playbooks/app-stack.yml
ansible-playbook --syntax-check playbooks/laravel-deploy.yml --ask-vault-pass
```

Vaultパスワードが利用できない場合、Vaultを必要とする検査は実行できない旨を報告してください。実ホストへの接続を必要とする疎通確認やデプロイは、構文チェックとは分けて扱ってください。

## READMEとドキュメント

実行手順・構成を変えた場合は、必要に応じて`README.md`および`docs/ansible-for-beginners.md`の記述も整合させてください。設計背景を確認するときは`docs/laravel-ec2-ansible-plan.md`を参照してください。
