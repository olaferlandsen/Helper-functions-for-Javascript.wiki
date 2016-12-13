##### API
> hjs.isObject( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if value is a `object` or `false` if is not a `object`.
##### **Examples**

    hjs.isObject({})            // return true
    hjs.isObject([])            // return false
    hjs.isObject("{}")          // return false
    hjs.isObject(null)          // return true
    hjs.isObject(new Date)      // return true
    