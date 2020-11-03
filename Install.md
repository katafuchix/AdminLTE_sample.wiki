# AdminLTE

```
$ yarn add admin-lte
```

- app/asset/stylesheets/application.css

```
@import 'admin-lte/plugins/fontawesome-free/css/all.min';
@import 'admin-lte/dist/css/adminlte.min';
```

- app/javascript/packs/application.js

```
require("admin-lte")
```

- app/config/webpack/environment.js

```
const webpack = require('webpack')
environment.plugins.prepend('Provide',
  new webpack.ProvidePlugin({
    $: 'admin-lte/plugins/jquery/jquery',
    jQuery: 'admin-lte/plugins/jquery/jquery',
  })
)
```

# JQuery

```
$ yarn add jquery
```

- app/config/webpack/environment.js

```
const webpack = require('webpack')
environment.plugins.prepend('Provide',
  new webpack.ProvidePlugin({
    // $: 'admin-lte/plugins/jquery/jquery',
    // jQuery: 'admin-lte/plugins/jquery/jquery',
    $: 'jquery/src/jquery',
    jQuery: 'jquery/src/jquery'
  })
)
```

- app/javascript/packs/application.js

```
require('jquery')
require("admin-lte")
```

# images 

```
[変更前]
<img src="dist/img/user1-128x128.jpg"
↓
[変更後]
<img src="<%= image_path 'user1-128x128.jpg'%>
```
