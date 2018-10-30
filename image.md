## image

### `getValue(image, point, scale)`
Get image band's values from point at certain scale. Return a `ee.Dictionary`

### `replaceBand(image, replace_band, add_band)`
Replace an image band with another band. Arguments:

* `replace_band`: the name of the band to replace (str)
* `add_band`: the band that will replace the `replace_band` (one band `ee.Image`)

### `removeBands(image, bands)`
Remove bands from an image.

### `addSuffix(suffix, bands)`
Add a suffix to the specified bands. Return a function for mapping over an `ImageCollection`

### `addPrefix(prefix, bands)`
Add a prefix to the specified bands. Return a function for mapping over an `ImageCollection`