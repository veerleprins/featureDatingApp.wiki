# Setting up a server using Express
A server is a computer or a program that provides services to **clients**. Clients are browsers like *Google Chrome* and *Safari*.

## How it works
When a user starts the client (google chrome), the client sends a *request* to the server to request, for example, a webpage. The server then processes the request and *responds* to the client with the correct webpage.

The client and the server communicate with each other through a **protocol** (*= set of rules that both the client and the server agree to use when communicating with each other.*). Examples: HTTP (for websites), FTTP (for files).

## Code for creating server:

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
