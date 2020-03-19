# Breakdown

The breakdown is a representation of what my code will look like. There is a view for the HTML, the CSS and the JavaScript.

## HTML breakdown

### Index page
```html
<body>
  <header>
    <ul>
      <li><h1>loveback.</h1></li>
      <li><a href="filters"><img src="" alt="Filter icon"></a></li>
    </ul>
  </header>
  <main>
    <ul>
      <li>
        <section>
          <figure>
            <img src="" alt="Image user">
            <a href="" class="info"><img src="images/info.svg" alt=""></a>
            <p></p>
            <figcaption>
              <h2>Name user, age user</h2>
              <h3>Location user</h3>
              <form action="/">
                <button><img src="images/noLikeButton.svg" alt="No like"></button>
                <button><img src="images/likeButton.svg" alt="like"></button>
              </form>    
            </figcaption>
          </figure>
        </section>
      </li>
    </ul>
  </main>
  <footer>
    <nav>
      <ul>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
      </ul>
    </nav> 
  </footer>    
</body>
```

### Filter page
```html
<body>
  <header>
    <ul>
      <li><h1>loveback.</h1></li>
      <li><a href="filters"><img src="" alt="Filter icon"></a></li>
    </ul>
  </header>
  <main>
    <section>
      <form action="/" method="POST">
        <fieldset>
          <legend>Gender:</legend>
            <div>
              <input type="radio" name="gender" id="genderMan" value="Man">
              <label for="genderMen">Man</label>
            </div>
            <div>
              <input type="radio" name="gender" id="genderWoman" value="Woman">
              <label for="genderWoman">Woman</label>
            </div>
            <div>
              <input type="radio" name="gender" id="genderEveryone" value="Everyone">
              <label for="genderWoman">Everyone</label>
            </div>
        </fieldset>
        <fieldset>
          <legend>Movie genres:</legend>
          <div class="selectbox">
            <select name="movies" id="">
              <option value="">--Please choose an option</option>
              <option value="">Option 1</option>
              <option value="">Option 2</option>
              <option value="">Option 3</option>
            </select>
          </div>
        </fieldset>
        <button id="Submit">Save</button>
      </form>
    </section>
  </main>
  <footer>
    <nav>
      <ul>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
      </ul>
    </nav> 
  </footer>  
</body>
```

### Error page
```html
<body>
  <header>
    <ul>
      <li><h1>loveback.</h1></li>
      <li><a href="filter"><img src="" alt="Filter icon"></a></li>
    </ul>
  </header>
    <main>
      <section>
        <p>Oeps! Something went wrong...</p>
      </section>
    </main>
  <footer>
    <nav>
      <ul>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
        <li><a href="#"><img src="/"></a></li>
      </ul>
    </nav> 
  </footer>  
</body>
```

## CSS breakdown
```css
*, html {}
body {}

header {}
header nav {}
header nav ul {}
header nav ul li {}
header nav ul li h1 {}
header nav ul li a {}
header nav ul li a img {}

main {}
main section{}
main section h2 {}
main section h3 {}
main section p {}
main section figure {}
main section figure figcaption {}

main section form {}
main section form fieldset {}
main section form fieldset legend {}
main section form fieldset input {}
main section form fieldset label {}
main section form fieldset select {}
main section form fieldset select option {}
main section form button {}
main section form button img {}


footer {}
footer nav {}
footer nav ul {}
footer nav ul li {}
footer nav ul li a {}
footer nav ul li a img {}


```

## JavaScript breakdown
```javascript
// Don't know yet but it's going to be something like this:
function createInput() {
  let input = document.createElement("INPUT");
  document.body.appendChild(input);
};

function updateValues () {
  let selectedvalue = document.getElementById("movies").value;
  document.getElementById("p").innerHTML = selectedvalue;
};
```