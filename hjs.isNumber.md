##### API
> hjs.isNumber( `mixed` value [, strict = false ] )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.
- `strict` - Optional. If this argument is `true`, then evaluate data type.

##### **Return**
This function return `true` if value is a `number` or `false` if is not a `number`.
> If `strict` is true, then evaluate data type.
##### **Examples**

    hjs.isNumber(1)             // return true
    hjs.isNumber(1.2)           // return true
    hjs.isNumber("1.2")         // return true
    hjs.isNumber("1.2", true)   // return false
    hjs.isNumber("1", true)     // return false
    