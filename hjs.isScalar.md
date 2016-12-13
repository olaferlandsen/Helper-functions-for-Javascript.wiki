##### API
> hjs.isScalar( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if value is a `integer`, `float`, `string`, `boolean` or `false` if not.
##### **Examples**

    hjs.isScalar("Hello")       // return true
    hjs.isScalar(1)             // return true
    hjs.isScalar(1.2)           // return true
    hjs.isScalar(true)          // return true
    hjs.isScalar(false)         // return true
    hjs.isScalar([])            // return false
    hjs.isScalar({})            // return false
    hjs.isScalar(null)          // return false
    hjs.isScalar(undefined)     // return false
    hjs.isScalar(function() {}) // return false

