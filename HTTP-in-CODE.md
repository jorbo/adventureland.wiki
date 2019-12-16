Things to note about doing HTTP in CODE:  
+ The sending of the request but be using the Steam version and now the browser.

Fetch is probably the easier way.
```js
fetch("http://98.185.243.44:6969/", {
        headers: { "Content-Type": "application/json; charset=utf-8" },
        method: "POST",
        body: JSON.stringify(obj)
})```