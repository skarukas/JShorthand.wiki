Modifying an array:
```javascript
// const makeWrapper = require('jshorthand');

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
makeWrapper(myArr)
    .push(9)(4)(3)(0.1)()()
    .sort()
    .splice(0, 2);
console.log(myArr);
```
`[0.1, 1, 2, 3, 4, 6, 9]`
Logging many messages:
```javascript
makeWrapper(console.log)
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
makeWrapper(console.log)("Hello, World")()();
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

makeWrapper(assertEqual)
    (1034,     1035-1)
    (-0,       +0)
    ('str',    "str")
    (23,       !!23)  // Error: Test failed. 23 != true
    (56,       56.0); // not executed
```
### Object example with built in wrapper methods
In this code, `pass()` transfers the wrapper from `myObject` to the object returned by the second call to `myObject.myOtherMethod()`.
```javascript
makeWrapper(myObject)
    .myMethod
    (/* ...args */)
    (/* ...args */)
    .myOtherMethod     // this method returns a different object
    (/* ...args */)
    (/* ...args */)
    .pass()            // now, calls refer to the object returned from myOtherMethod()
    .otherObjectsMethod     
    (/* ...args */)
    (/* ...args */)
    .val();            // the return value of otherObjectsMethod(), (unwrapped)
```
