# Batch
This module holds batch processes. It's divided in scopes. At the moment there is only one:

* [Download](#download)

**NOTE**: Import the module:
``` javascript
var batch = require('users/fitoprincipe/geetools:batch');
```

## Download

### `ImageCollection.toAsset(collection, assetFolder, options)`
Download every image of an `ee.ImageCollection` to an Asset. 

**IMPORTANT**: It can't create folders or collections in assets, so they must be created before executing this function

Argument `options`:

* `name`: name of the **ImageCollection** (not the images inside)
* `scale`
* `maxPixels`
* `region`: if this argument is not defined or null it will try to use each image footprint
