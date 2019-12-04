Modifying an array:
```javascript
// const ____ = require('jshorthand');

// vanilla javascript
var myArr = [6, 1, 2];
myArr.push(9);
myArr.push(4);
myArr.push(3);
myArr.push(0.1);
myArr.push(0.1);
myArr.push(0.1);
myArr.sort();
myArr.splice(0, 2);
console.log(myArr);
```
`[0.1, 1, 2, 3, 4, 6, 9]`
```javascript
// with wrapper
var myArr = [6, 1, 2];
____(myArr)
    .push(9)(4)(3)(0.1)()()
    .sort()
    .splice(0, 2);
console.log(myArr);
```
`[0.1, 1, 2, 3, 4, 6, 9]`  
Logging many messages:
```javascript
____(console.log)
    ("First Message")
    ("Second Message")
    ("Third message");
   ``` 
```
> First Message
> Second Message
> Third Message
```


Repeatedly calling a function with the same arguments:
```javascript
____(console.log)("Hello, World")()();
```
```
> Hello, World
> Hello, World
> Hello, World
```

Creating a table of test cases:
```javascript
function assertEqual(a, b) {
    if (a == b) return;
    else throw new Error("Test failed. " + a + " != " + b);
}

____(assertEqual)
    (1034,     1035-1)
    (-0,       +0)
    ('str',    "str")
    (23,       !!23)  // Error: Test failed. 23 != true
    (56,       56.0); // not executed
```  
Editing properties:

```javascript
var obj = {
    foo: "foobar",
    bar: 12
}

____(obj).set
    ("foo", "foo")
    ("bar", 12)
    ("prop", 0);

obj.foo; // "foo"
obj.bar; // 12
obj.prop; // 0
```