### Description

A generic iterator function, which can be used to seamlessly iterate over both objects and arrays. Arrays and array-like objects with a length property (such as a function's arguments object) are iterated by numeric index, from 0 to length-1. Other objects are iterated via their named properties.

### Examples:


#### With `Object`
```javascript
hjs.forEach({
    firstname: 'John',
    lastname : 'Smith'
}, function(key, value) {
    console.log ( 'key :'+key+'; value :'+value );
});
```

#### With `Array`
```javascript
hjs.forEach([1,2,3,4,5,6,7,8,9,0], function(index, value) {
    console.log ( 'index :'+index+'; value :'+value );
});
```

### Alias
You can use `hjs.each` or `hjs.foreach` as alias of `hjs.forEach`.