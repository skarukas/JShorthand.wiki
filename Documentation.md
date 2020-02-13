**Note:** this page uses `JShorthand` to refer to the callable "wrapper" object at any point within a chain. All methods called from a `JShorthand` object (besides `.val()`) will store the computed return value internally and return the `JShorthand` object, meaning actions can be chained with ease. *As such, JShorthand is best suited for cases in which functions need to be called for their side effects and not their returned values.*
```javascript
const ____ = require('jshorthand');

____(myObj); // a JShorthand object
____(myObj).myMethod()()(); // also a JShorthand object
____(myObj).myMethod; // also a JShorthand object if myMethod is a Function (don't think about it too much)
```

An instance of `JShorthand` also stores the previously executed method, its arguments, and the value it returned.

***

##### `JShorthand.propName` or `JShorthand["propName"]` 
Returns the value of a property named `propName`, provided the property is not an instance of `Function`*. `propName` can be retrieved from any of these scopes, searched in the following order:
- The wrapped object
- The object last returned from a method
- Built-in JShorthand fields

**If `propName` is an instance of `Function`, it will be set as the current method and the `JShorthand` object will be returned rather than the function. In most use cases it will immediately be invoked, as in `JShorthand.propName()`, so this doesn't tend to make a difference.*

***

##### `JShorthand(...args)`
Calling the object at any point in the chain will re-execute the previously executed method* with `args` as its arguments. If none are provided, the previous set of arguments will be reused.

**This will be the wrapped object itself if it is an instance of `Function`.*


## JShorthand fields
***
##### `JShorthand.pass(targetObj?)`
Returns a new `JShorthand` object wrapping the return value of the last function (if possible). If `targetObj` is specified, it will be wrapped instead of the last return value. 

Beginning a separate wrapping statement with a new instance of `JShorthand` is generally syntactically clearer than using `pass`.

***

##### `JShorthand.val()`
Returns the stored return value of the last method call.

***

##### `JShorthand.set(name, value)`
Sets `value` as the value of the internal object's property `name`.

***

##### `JShorthand.do(fn, ...args?)`
Calls `fn`, a user-supplied callback function, with the wrapped object as its first argument and `args` as the rest.

***

##### `JShorthand.$_ref`
A reference to the object being wrapped.

***

*If properties with these same names already exist in the wrapped object, aliases will automatically be generated for the `JShorthand` methods by prepending `$` to the name.*

**Here are a few unimportant "edge-cases":**
- `____(myObj)()` and `____(myObj).pass()` have no effect and return the identical `JShorthand` wrapper, assuming no arguments are specified.
- `____(myObj).val()` returns `$_ref`, the wrapped object.

