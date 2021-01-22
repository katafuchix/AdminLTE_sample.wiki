## assets が認識されない場合
environments/staging.rb

```
config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?
↓
config.public_file_server.enabled = true
```