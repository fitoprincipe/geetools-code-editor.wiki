## list

### `sequence(start, end, step)`
Make a sequence from `start` to `end` each `step`. Similar to `ee.List.sequence` but with the difference that
the remaining last is included.

``` javascript
var seq = tools.list.sequence(0, 21, 2)
print(seq) // [0,2,4,6,8,10,12,14,16,18,20,21]
var ee_seq = ee.List.sequence(0, 21, 2)
print(ee_seq) // [0,2,4,6,8,10,12,14,16,18,20]
```

### `removeDuplicates(list)`
Remove duplicated items

### `intersection(list1, list2)`
Return the intesection between `list1` and `list2`

``` javascript
var tools = require('users/fitoprincipe/geetools:tools');
var list1 = ee.List([1, 2, 3, 4, 5])
var list2 = ee.List([2, 4, 6, 8])
var intersection = tools.list.intersection(list1, list2)
print(intersection)  // [2, 4]
```

### `difference(list1, list2)`
Return the difference between `list1` and `list2`. It's the opposite to `tools.list.intersection`

``` javascript
var tools = require('users/fitoprincipe/geetools:tools');
var list1 = ee.List([1, 2, 3, 4, 5])
var list2 = ee.List([2, 4, 6, 8])
var difference = tools.list.difference(list1, list2)
print(difference)  // [1, 3, 5, 6, 8]
```
### `removeIndex(list, index)`
Remove an element by its index.

``` javascript
var tools = require('users/fitoprincipe/geetools:tools');
var list = ee.List([1, 2, 3, 4, 5])
var rem_0 = tools.list.removeIndex(list, 0)
print(rem_0)  // [2, 3, 4, 5]
var rem_last = tools.list.removeIndex(list, 4)
print(rem_last)  // [1, 2, 3, 4]
var rem_mid = tools.list.removeIndex(list, 2)
print(rem_mid)  // [1, 2, 4, 5]
var rem_out = tools.list.removeIndex(list, 5)
print(rem_out)  // -1
```
