## keyExists

Check for the existence of a specified key in a specified object.

### Code:

```
function keyExists(objectToSearch, keyToFind) {
  var arrayOfKeys = Object.getOwnPropertyNames(objectToSearch);
  var isKeyInArray = arrayOfKeys.indexOf(keyToFind) > -1;
  return isKeyInArray;
}
```
 
### Usage:

keyExists tests for a key or property's existence in an object. It returns true even if the key has a falsy or undefined value.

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

In myObject, keys "a", "b", and "c" exist.
Key "d" does not.

### Explanation:
 
in JavaScript, `undefined` can mean one of two things. 
It's returned when something does not exist. 
But it is also a type of value.

```
var obj = {
  "here": undefined
};
```

The key "here" exists, with a value of undefined.
The key "notHere" doesn't exist.
 
However, checking for equality to `undefined` will give the same result in both cases.

```
obj.here === undefined; // true
obj.notHere === undefined; // true
```
 
Likewise with the typeof operator.
In both cases, it returns the string 'undefined'.

```
typeof obj.here === 'undefined'; // true
typeof obj.notHere === 'undefined'; // true
```

So here's how to accurately test for a key's existence.

```
keys = Object.getOwnPropertyNames(obj);
```
 
This function returns an array containing the keys of `obj`, including the non-enumerable keys that `for prop in obj` and `Object.keys(obj)` would not detect.

So now, check for the existence of a key in that array. The array method indexOf() returns -1 if a value is not present in an array.

```
keys.indexOf("here") > -1; // true
keys.indexOf("notHere") > -1; // false
```

That should do it.
 
Remember in older browsers you'll need a polyfill for Object.getOwnPropertyNames() and indexOf(). Here's one:

https://github.com/Financial-Times/polyfill-service

POSSIBLE EDGE CASE: This polyfill works in IE 8 because IE 8 doesn't support non-enumerable properties. However, there's a [hack](http://stackoverflow.com/questions/17934888/how-to-add-non-enumerable-property-in-javascript-for-ie8) that allows adding the property `enumerable: false` to objects in IE 8. Not sure how that would affect the polyfill...
