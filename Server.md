# Setting up a server using Express
A server is a computer or a program that provides services to **clients**. Clients are browsers like *Google Chrome* and *Safari*.

## How it works
When a user starts the client (google chrome), the client sends a *request* to the server to request, for example, a webpage. The server then processes the request and *responds* to the client with the correct webpage.

The client and the server communicate with each other through a **protocol** (*= set of rules that both the client and the server agree to use when communicating with each other.*). Examples: HTTP (for websites), FTTP (for files).

## Creating the server:
The first thing I did was install the express package from npm in the terminal:
``` npm install express -save```

With express we can create a server on our local computer. I've also installed other packages like camelcase to see how packages work. But the most important package I've download is the **nodemon** package. Nodemon will monitor any changes in the code and restart the server automatically. Then I put the JavaScipt code below in the main .js file:

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', function(req, res){
    res.send('This is the homepage.')
});

app.listen(PORT, () => {
    console.log(`Server is listening on port ${PORT}`);
});
```

## Different routes:
To load several html pages, I have added the code below:

```javascript
app.use(express.static('public'));

app.get('/', function(req, res){
    res.sendFile(__dirname + 'public/index.html');
});

app.get('/about', function(req, res){
    res.sendFile(__dirname + 'public/about.html');
});

app.get('/contact', function(req, res){
    res.sendFile(__dirname + 'public/contact.html');
});

app.get('/*', function(req, res){
    res.sendFile(__dirname + 'public/404.html');
});
```
