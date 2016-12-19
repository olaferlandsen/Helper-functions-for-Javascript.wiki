##### API
> hjs.isDefined( `string` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if variable exists or `false` if not exists.
##### **Examples**
    
    var a;
    var b;
    hjs.isDefined('a')            // return true
    hjs.isDefined('b')            // return true
    hjs.isDefined('c')            // return false
    