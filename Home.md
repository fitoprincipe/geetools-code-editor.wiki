# Tools for [Google Earth Engine](https://earthengine.google.com/) code editor
API language: JavaScript

## HOW TO USE IT

To use this module in the [code editor](https://code.earthengine.google.com/) you have to import it.

```javascript
var module = require('users/fitoprincipe/geetools:NAME_OF_FILE');
```

**Important**: Where it says `NAME_OF_FILE` replace with the name of the
module.

**Example**:

```javascript
var tools = require('users/fitoprincipe/geetools:tools');
```

## Currently available modules

- [`cloud_masks`](https://github.com/fitoprincipe/geetools-code-editor/wiki/Cloud-Masks)
- `decision_tree`
- `indexes`
- `list_algorithms`
- `tools`