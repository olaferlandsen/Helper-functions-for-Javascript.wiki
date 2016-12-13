##### API
> hjs.isEmpty( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if value is a `null`, empty `string`, `0`, empty `array`, empty `object` or `false` if is not.
##### **Examples**

    hjs.isEmpty([])         // return true
    hjs.isEmpty({})         // return true
    hjs.isEmpty("")         // return true
    hjs.isEmpty(0)          // return true
    hjs.isEmpty(false)      // return true
    hjs.isEmpty(null)       // return true
    hjs.isEmpty(undefined)  // return true

    hjs.isEmpty([1])         // return false
    hjs.isEmpty({a : 1})     // return false
    hjs.isEmpty(" ")         // return false
    hjs.isEmpty(1)           // return false
    hjs.isEmpty(true)        // return false
