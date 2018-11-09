## featureCollection

### `propertyValue(collection, property)`
Get all existing values for the given property. Values in the resulting list do not repeat.

``` javascript
var tools = require('users/fitoprincipe/geetools:tools')

var ft = ee.FeatureCollection("USDOS/LSIB_SIMPLE/2017");
var property = 'country_na'

// keep 10 for speed reasons
ft = ft.limit(10)

var names = tools.featureCollection.propertyValues(ft, property)
print(names)
// Return [Brazil, St Helena, Cabo Verde, Portugal,...] 
```
https://code.earthengine.google.com/bbddbca42fd8e813dff3799633c76a3a