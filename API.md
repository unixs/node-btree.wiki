## Import module symbols
```js
// Constructor function
const { BTree } = require("node-btree");
```
## Constructor

Takes one argument - comparator function.
Should be like qsort() C function from libc:
Required for internal keys comparison operations.

```js
function comparator(a, b) {
  if (a > b) {
    return 1;
  }
  else if (a < b) {
    return -1;
  }
  else {
    return 0;
  }
}
```

### With new keyword
```js
const btree = new BTree(comparator);
```
### As function
```js
const btree = BTree(comparator);
```

## Static methods
### `BTree.from(comparator, iterable)`
Create new instance from some iterable objects.

#### From Map()

```js
const map = new Map();

map.set(10, "10");
map.set(30, "30");
map.set(80, "80");
map.set(20, "20");
map.set(50, "50");

const btree = BTree.from(comparator, map);
```
#### From array of arrays

```js
const array = [
  // [key, value]
  ["10", 10],
  ["30", 30],
  ["20", 20],
  ["50", 50],
  ["40", { number: 40, string: "40" }],
];

const btree = BTree.from(comparator, array);
```

#### From array of key-value _-able_ objects

```js
const array = [
  { key: "20", value: 20 },
  { key: "30", value: 30 },
  { key: "10", value: 10 },
  { key: "50", value: 50 },
  { key: "40", value: { number: 40, string: "40" } },
];

const btree = BTree.from(comparator, array);
```

#### From mixed array 😜

```js
const array = [
  { key: "20", value: 20 },
  ["30", 30],
  { key: "10", value: 10 },
  ["50", 50],
  { key: "40", value: { number: 40, string: "40" } },
];

const btree = BTree.from(comparator, array);
```

#### From key-value _-able_ iterator

```js
function* generator() {
  for (let i = 0; i < 100; i++) {
    yield {
      key: i,
      value: `${i}`
    };
  }
}
 
const btree = BTree.from(comparator, generator());
```

## Instance methods
### Iterations
#### forEach like
#### Iterators 😜