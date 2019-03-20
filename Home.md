# Welcome to geetools documentation
*ver. 0.2.0*

## Tools for [Google Earth Engine](https://earthengine.google.com/) (code editor)
Google Earth Engine is a web platform for satellite image processing. One way to use this platform (probably
the most popular way) is using an online tool called *The Code Editor*, which
let the user access the platform using a scripting language. I have develop a set of tools that may be helpful for you. Here is the documentation.

*API language: JavaScript*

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
## Available Modules:

* [Cloud Masks](https://github.com/fitoprincipe/geetools-code-editor/wiki/Cloud-Masks)
* [Indexes](https://github.com/fitoprincipe/geetools-code-editor/wiki/Indexes)
* [Tools](https://github.com/fitoprincipe/geetools-code-editor/wiki/Tools)
* [Batch](https://github.com/fitoprincipe/geetools-code-editor/wiki/Batch)
* [Widgets](https://github.com/fitoprincipe/geetools-code-editor/wiki/Widgets)
* [Composite](https://github.com/fitoprincipe/geetools-code-editor/wiki/Composite)

You can suggest new functions or report bugs in the [Issue Tracker](https://github.com/fitoprincipe/geetools-code-editor/issues).

If you want to contribute and don't know how, you can read [this](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project)