## geometry

### `maskInside(geometry)`
Mask pixels inside a geometry. It return a function to `map` over an `ImageCollection`.

``` javascript
var i = ee.Image.random(1)
var masked = tools.geometry.maskInside(geometry)(i)
Map.addLayer(masked, {}, 'maskInside')

// over a collection
var col = ee.ImageCollection('collectionID')
var masked_col = col.map(tools.geometry.maskInside(geometry))
```
https://code.earthengine.google.com/e9eb4aba7465abfbdbfaeb45bd404b1f

### `paint(geometry, options)`
Paints geometries. Similar to `ee.Image.paint` but with some differences. Argument `options` must be an object
with none, one or more of the following:

* `fillColor`
* `borderColor`
* `border` (border's thickness)
* `idFld` (field that contains a **numeric** property)

https://code.earthengine.google.com/87c00a8b9796d601553051c84652694f