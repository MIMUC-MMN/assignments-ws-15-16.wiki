# FAQ - NodeJS and Express #
We'll try to collect some frequently asked questions about NodeJS and Express. All info is provided "as is", without claiming completeness or validity, but we do our best. Feel free to update the information on this page. 


## 1. Asynchronous programming with callbacks 
**When are functions executed sequentially and when asynchronously?**
Simply speaking, all function calls are executed sequentially (this is regular JavaScript behavior). Only if you use functions as arguments to function calls is when code is (probably) processed asynchronously. <br />
Example:
``` javascript
app.get('/',function(req,res){
    res.send('root')
});

app.get('/foo',function(req,res){
    res.send('bar');
});
```
Here, two function calls are actually executed: `app.get(...)`. The first parameters to these function calls are Strings that define routes. The second parameters are *callback functions*. They only get called when certain predefined events occur, in our case, whenever there is a GET request to the particular route. This also means that `app.get(...)` is called only twice here, whereas we do not know how often the individual callbacks are called (probably a lot more often). 


## 2. Middleware
**What does middleware do?**
Here's a simple example:
```javascript
app.use('/m',function(req,res,next){
    if(req.query.foo == 'bar'){
        req.secretMessage = "hi foo bar!"; // following middleware can read this.
        next(); // call next middleware function in the chain, i.e. on the same path.
    }
    else{
        res.send('foo is not bar.');
    }
});
app.use('/m',function(req,res){
    res.send(req.secretMessage); // hi foo bar!
});
```

Middleware sort of sits "in the middle" between request and response. 
In our example, we register two middleware functions for the `'/m'` route. The order is critical here. The first one checks if there is a GET parameter attached to the URL (`/m?foo=bar`). If there is, it modifies the request object (something that most middleware will do) and indicates that it is done and the next middleware function can be called, simply by calling `next()`. Also, if the query does not match foo=bar, it sends the response back to the client and the second middleware function will not be called for this request! 

The second function then can assume that `req.secretMessage` is present and send that back to the client (yes, I know, we could have done that in the first function, but I wanted to demonstrate that it's possible to pass a modified request object to the next middleware function)

Now, it's pretty clear what for example the [body-parser module](https://github.com/expressjs/body-parser) and its middleware does. It takes the request object and looks for payload in the HTTP body of the POST request. Then it parses it to an object and makes it available to all functions that follow it in the middleware chain. They can access the parsed information with `req.body['...']`. Nice huh?


## Got Questions? ##
Do not hesitate to send us your questions. You'll find our email on the [Official Online Multimedia WS1516 Webpage](http://www.medien.ifi.lmu.de/lehre/ws1516/mmn/).

## Credits ##
* Tobias Seitz