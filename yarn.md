## install

```
$ yarn install --check-files
$ yarn add admin-lte@3.0.5
$ yarn add jquery
$ yarn add popper.js
$ yarn add @fortawesome/fontawesome-free
$ yarn add font-awesome

```

## config/webpack/environment.js

```
const { environment } = require('@rails/webpacker')

const webpack = require('webpack')
environment.plugins.prepend('Provide',
  new webpack.ProvidePlugin({
    $: 'jquery/src/jquery',
    jQuery: 'jquery/src/jquery',
    Popper: 'popper.js'
  })
)

module.exports = environment
```