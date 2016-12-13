##### API
> hjs.isInt( `mixed` value [, strict = false ] )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.
- `strict` - Optional. If this argument is `true`, then evaluate data type.

##### **Return**
This function return `true` if value is a `integer` or `false` if is not a `integer`.
> If `strict` is true, then evaluate data type.
##### **Examples**

    hjs.isInt(1)            // return true
    hjs.isInt(1.2)          // return false
    hjs.isInt("1.2")        // return true
    hjs.isInt("1.2", true)  // return false
