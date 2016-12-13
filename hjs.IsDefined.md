##### API
> hjs.IsDefined( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if variable exists or `false` if not exists.
##### **Examples**
    
    var a;
    var b;
    hjs.isObject('a')            // return true
    hjs.isObject('b')            // return true
    hjs.isObject('c')            // return false
    