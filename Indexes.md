# Vegetation Indexes

A shorthand to the most popular vegetation indexes. All functions in this module return a function to map over an `ImageCollection`

## HOW TO USE IT

### Import module

```javascript
var indexes = require('users/fitoprincipe/geetools:indexes');
```

### Import the desired function
```javascript
var ndvi = indexes.ndvi('B5', 'B4'); // Landsat 8
```

### Apply to a whole collection
```javascript
var collection_ndvi = collection.map(ndvi);
```

### Indexes available
- ndvi
- nbr
- nbr2
- evi