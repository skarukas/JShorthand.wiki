## public `Wrapper` class* methods
**Each `Wrapper` created is technically not an instance of a class because it's a callable object created within `makeWrapper()` rather than with the `new` keyword. It's technically an instance of `Function`, which is important because this may lead to property name conflicts (see **Known Issues** below).*
#### `.pass(targetObj?)`
Returns the wrapped (if possible) return value of the last function, `$currValue`. If `targetObj` is specified, it will be wrapped instead of the last return value. However, beginning a separate wrapping statement is probably syntactically clearer.
#### `.val()`
Returns `$currValue`, the (unwrapped) return value of the last function.
#### `.unwrap()`
Returns `$ref`, the inner object. The object is stored by reference, so `unwrap()` is not usually necessary.
#### `.do(fn, ...args?)`
Calls `fn` with `Wrapper` as its first argument and `args` as the rest.
## private fields
#### `.$currMethod`
The name of the last called method. Initialized to `"$pass"`                 
#### `.$ref`
A reference to the object being wrapped; immutable.
#### `.$currValue`
The value returned by the last function. Initialized to `$ref`.
#### `.$currArgs`
The last arguments passed to `$currMethod`.Initialized to `[]`.

**The initialized values listed above result in the following "edge-cases":**
- `makeWrapper(myObj)()` calls `pass()`, see below.
- `makeWrapper(myObj).pass()` returns the wrapper, assuming no arguments are specified.
- `makeWrapper(myObj).val()` returns `$ref`, the inner object.

**There are also aliases for public methods, in case methods with the same name already exist in the wrapped object:**
- `.$pass()`
- `.$val()`
- `.$unwrap()`
- `.$do()`

### Known Issues
- As a `Function`, `Wrapper` has read-only properties `length` and `name` which cannot be overwritten. This creates a conflict when wrapping any collection-type object or any other object with those named properties. In general, properties whose names create a conflict may be accessed by prepending $, like `.$length` or `.$name`.