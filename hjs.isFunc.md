##### API
> hjs.isFunc( `mixed` value )

##### **Arguments**
- `value` - Is required and accept mixed values to evaluate.

##### **Return**
This function return `true` if value is a `function` or `false` if is not a `function`.
##### **Examples**

    var fn = Math.max;
    var str = "hello";
    
    hjs.isFunc(function() {}) // return true
    hjs.isFunc(fn)            // return true
    hjs.isFunc(hjs.isString)  // return true
    hjs.isFunc(str)           // return true

> `Math.max` is a function part of `Math Object`. Learn more [here](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Math/max)