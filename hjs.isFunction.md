##### API
> hjs.isFunction( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if value is a `function` or `false` if is not a `function`.
##### **Examples**

    var fn = Math.max;
    var str = "hello";
    
    hjs.isFunction(function() {}) // return true
    hjs.isFunction(fn)            // return true
    hjs.isFunction(hjs.isString)  // return true
    hjs.isFunction(str)           // return false
    hjs.isFunction(1)             // return false
    hjs.isFunction("world")       // return false
    hjs.isFunction([])            // return false

> `Math.max` is a function part of `Math Object`. Learn more [here](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Math/max)