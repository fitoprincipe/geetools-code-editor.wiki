## string

### `format(string, dict)`
Format a string using curly brackets.

``` javascript
var string = ee.String('Hello {name}')
var formatted = tools.string.format(string, {name: 'Rodrigo'})
print('Formatted string', formatted)
// prints 'Hello Rodrigo'
```
https://code.earthengine.google.com/f827a5c9d39252fb8895bef5eede52c1