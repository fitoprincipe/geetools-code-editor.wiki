## dictionary

### `extractList(dictionary, list)`
Extract values from a dictionary that match keys from the given list

``` javascript
var list = ['a', 'c']
var dict = {a: 1, b:2, c:3}
var values = tools.dictionary.extractList(dict, list)
print(values) // [1, 3]
```
https://code.earthengine.google.com/e6200496f6089e6cd4eab8d7f009668a