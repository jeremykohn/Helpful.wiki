## keyExists

Check for the existence of a specified key in a specified object.

### Code:

```
function keyExists(obj, key) {
    var objectProperties = Object.getOwnPropertyNames(obj);
    return objectProperties.indexOf(key) > -1;
}
```
 
### Usage:

`keyExists(obj, key)` tests for a key or property's existence in an object. It returns true for any key that is present, even if the key has a falsy or undefined value.

``` 
var myObject = {
    "a": 1, 
    "b": null, 
    "c": undefined
};
 
keyExists(myObject, "a"); // true
keyExists(myObject, "b"); // true
keyExists(myObject, "c"); // true
keyExists(myObject, "d"); // false
```

In myObject, keys "a", "b", and "c" exist. Key "d" does not.

### Explanation:
 
In JavaScript, `undefined` can mean one of two things.  It's returned when something does not exist.  But it is also a type of value.

```
var obj = {
    "yesInObject": undefined
};
```

In that object, the string "yesInObject" is a key and the string "notInObject" isn't. However, checking for equality to `undefined` will give the same result in both cases.

```
obj.yesInObject === undefined; // true
obj.notInObject === undefined; // true
```
 
Likewise with the typeof operator. In both cases, it returns the string 'undefined'.

```
typeof obj.yesInObject === 'undefined'; // true
typeof obj.notInObject === 'undefined'; // true
```
So how do you tell the difference?

Here's how.

```
Object.getOwnPropertyNames(obj);
```

This method returns an array containing _all_ the properties of an object, even non-enumerable properties which are skipped by `for prop in obj` and `Object.keys(obj)`. And it includes properties of _only_ the specified object, not the object's ancestors on the prototype chain.

So, just use `getOwnPropertyNames` to get an array of an object's properties...

```
var objectProperties = Object.getOwnPropertyNames(obj);
```

...and check for the existence of a particular key in that array. The array method indexOf() returns -1 for an element that is not present in an array, so...

```
objectProperties.indexOf("yesInObject") > -1; // true
objectProperties.indexOf("notInObject") > -1; // false
```

And now put it all together.

```
function keyExists(obj, key) {
    var objectProperties = Object.getOwnPropertyNames(obj);
    return objectProperties.indexOf(key) > -1;
}
```
- - - - - 

Remember in older browsers you'll need a polyfill for Object.getOwnPropertyNames() and indexOf(). Here's one:

https://github.com/Financial-Times/polyfill-service

POSSIBLE EDGE CASE: This polyfill works in IE 8 because IE 8 doesn't support non-enumerable properties. However, there's a [hack](http://stackoverflow.com/questions/17934888/how-to-add-non-enumerable-property-in-javascript-for-ie8) that allows adding the property `enumerable: false` to objects in IE 8. Not sure how that would affect the polyfill...
