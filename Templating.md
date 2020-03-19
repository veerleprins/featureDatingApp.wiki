# Downloaded template engines

## Querys
Sometimes you get a dynamic request and not a static like '/contact'. This dynamic request can, for example, be the ID of a profile. Below I applied this example:

```javascript
app.get('/profile/:id', function(req, res) {
    res.send('You requested a profile with the id of ' + req.params.id);
});
```

## Template engines
To create a dynamic webpage, you need template engines. There are multiple template engines such as:
- ejs
- handlebars
- pug


### ejs
First I tested and downloaded ejs with the code line below:

``` npm install ejs -save ```

Then I needed to tell express that I want to use ejs as the view engine:

``` javascript
app.set('view engine', 'ejs');
```

The next step was to get the paths that 

<!-- Finish this -->