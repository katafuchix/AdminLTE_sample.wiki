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

## app/javascript/packs/application.js

```
require('jquery')
require("admin-lte")

global.toastr = require("toastr")
import 'bootstrap'
import "../stylesheets/application"

import "@fortawesome/fontawesome-free/js/all";
```

## app/javascript/stylesheets/application.scss

```
@import 'toastr';
@import 'admin-lte';
@import 'bootstrap';
@import '@fortawesome/fontawesome-free';
```

## Gemfile

```
gem 'bootstrap-sass'
```




