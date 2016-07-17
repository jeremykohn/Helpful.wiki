When using `select.js`, these functions do the same thing as their native JavaScript equivalents, except they are shorter to type.

    select.js | native
    -----|-----
    byId(id) | document.getElementById(id)
    byClass(className) | document.getElementsByClassName(className)
    byTag(tagName) | document.getElementsByTagName(tagName)

Also, these are available in [modern browsers](http://caniuse.com/#search=queryselector):

    select.js | native
    -----|-----
    query(queryString) | document.querySelector(queryString)
    queryAll(queryString) | document.querySelectorAll(queryString)

In very old browsers you'll need a polyfill for docuemnt.querySelector and cocument.querySelectorAll, or use jQuery 1.x [which supports old versions of IE](https://blog.jquery.com/2013/04/18/jquery-2-0-released/).