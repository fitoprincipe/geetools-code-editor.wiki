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

### `difference(list1, list2)`
Return the difference between `list1` and `list2`. It's the opposite to `tools.list.intersection`