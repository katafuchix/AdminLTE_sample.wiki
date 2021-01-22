ArgumentError: Missing `secret_key_base` for 'production' environment, set this string with `rails credentials:edit`

## Credentialsの設定

```
EDITOR=vim rails credentials:edit --environment staging
```

```
secret_key_base: 任意の文字列を設定
```

* bundle exec rake secret    で出力した文字列を記述

キーが生成される。キーは .gitignore に登録されるのでローカルで保存しておく。
サーバーには先にアップしておく。 /var/www/app/shared/config/credentials

リンボリックリンクを生成。

・ config/deploy.rb

```
set :linked_files, %w{config/credentials/staging.key config/credentials/production.key}
```

・ config/environments/production.rb, staging.rb

```
config.require_master_key = true
```