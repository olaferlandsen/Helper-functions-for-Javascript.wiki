##### API
> hjs.isFloat( `mixed` value [, strict = false ] )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.
- `strict` - Optional. If this argument is `true`, then evaluate data type.

##### **Return**
This function return `true` if value is a `float` or `false` if is not a `float`.
> If `strict` is true, then evaluate data type.
##### **Examples**

    hjs.isFloat(1)            // return false
    hjs.isFloat(1.2)          // return true
    hjs.isFloat("1.2")        // return true
    hjs.isFloat("1.2", true)  // return false
    
    