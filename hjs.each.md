Object
```javascript
var person = {
    firstname: 'John',
    lastname : 'Smath'
};
hjs.each(person, function(key, value) {
    console.log ( 'key :'+key+'; value :'+value );
});
```

Array
```javascript
var person = [1,2,3,4,5,6,7,8,9,0]
hjs.each(person, function(index, value) {
    console.log ( 'index :'+index+'; value :'+value );
});
```