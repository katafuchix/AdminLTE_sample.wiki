## yarn
・ config/deploy.rb

```
set :rbenv_map_bins, %w{rake gem bundle ruby rails yarn webpack webpack-dev-server}
set :nodenv_map_bins, %w{yarn webpack webpack-dev-server}
```