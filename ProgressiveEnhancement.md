**Progressive enhancement** is the technique of focussing on the content / structure first and improving the user experience layer by layer. If we use progressive enhancement, we ensure that users who, for example, use an older version of a browser (without support for CSS and / or Javascipt), can still access a website. A well-known illustration of explaining progressive enhancement in webdevelopment is the M&M illustration by Dave Stewart:

![m&m explenation Progressive enhancement](https://user-images.githubusercontent.com/35265583/84570868-50c1de80-ad90-11ea-890e-8eed890fcee5.jpg)


This M&M illustration shows how the M&M is constructed. We start with the peanut (or the content) that must consist of semantic HTML code. Through the semantic code we ensure that every user can read and understand the content well. As we can see, this is also the largest and therefore the most important part of the M&M. A new layer is added over the peanut, the soft filling that enhances the appearance and taste of the peanut. This is the CSS that ensures that the content is displayed in a beautiful and creative way. Finally, you can see the hard chocolate layer that makes the peanut a tasty snack: The JavaScript to give an optimal experience to the user. Without the hard chocolate layer and without the soft filling, the peanut can still be eaten, but these two layers ensure that the experience of the user increases. This is *progressive enhancement* [(Gustafson, 2008)](https://alistapart.com/article/understandingprogressiveenhancement/), [(Matuzovic, 2020)](https://www.matuzo.at/blog/beauty-of-progressive-enhancement/).

## How I used Progressive Enhancement in my application:
For my filter feature of the dating application 'loveback', I used the progressive enhancement technique. I did this by first looking closely at the basic function that the user should be able to perform. This is filtering the other users by movie preferences. After that, I looked at how I could improve the user experience while filtering by movie preferences by layer.


Below I have described per layer how I used Progressive Enhancement. In addition, I added my code to explain progressive enhancement using self-written code:

### HTML - layer 1:
Because progressive enhancement focuses on content first, the first layer is the most important. For the filter feature to filter by movie preferences I have decided to create a select box in which users can click on specific options. This ensures that the user does not necessarily have to filter, but if he wants to filter that the options are already available. This prevents frustration from, for example, spelling errors without the user knowing why the filters do not work. 

In my HTML version you can see things like: 
```html 
<%if(gender === "man"){%>
<%="checked"%>
<%}%>```
This is the template ejs that I'm using to load my data. Below you can see my HTML-structure:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <%- include ("partials/head.ejs") %>
    <title>Filters | loveback</title>
</head>

<body class="filtersPage">
    <header>
        <a href="/"><img src="images/exit.svg" alt=""></a>
        <h1>My filters</h1>
    </header>
    <main>
        <section>
            <form action="/" method="POST">
                <fieldset>
                    <legend>Gender:</legend>
                    <div>
                        <input type="radio" name="gender" id="genderMan" value="man" <%if(gender === "man"){%>
                            <%="checked"%> <%}%>>
                        <label for="genderMan">Men</label>
                    </div>
                    <div>
                        <input type="radio" name="gender" id="genderWoman" value="woman" <%if(gender === "woman"){%>
                            <%="checked"%>
                            <%}%>>
                        <label for="genderWoman">Women</label>
                    </div>
                    <div>
                        <input type="radio" name="gender" id="genderEveryone" value="everyone" <%if(gender === "everyone" || gender === undefined){%>
                            <%="checked"%> <%}%>>
                        <label for="genderEveryone">Everyone</label>
                    </div>
                </fieldset>
                <fieldset>
                    <legend>Movie genres:</legend>
                    <div class="movieGenres">
                        <label for="movies">Insert your movie preference:</label>
                        <select name="movies" id="movieSelector">
                            <option value=""<%if(movie === ""){%> <%="selected"%> <%}%>>--Choose an option</option>
                            <option value="action"<%if(movie === "action"){%> <%="selected"%> <%}%>>Action</option>
                            <option value="adventure" <%if(movie === "adventure"){%> <%="selected"%> <%}%>>Adventure</option>
                            <option value="animation" <%if(movie === "animation"){%> <%="selected"%> <%}%>>Animation</option>
                            <option value="comedy" <%if(movie === "comedy"){%> <%="selected"%> <%}%>>Comedy</option>
                            <option value="crime" <%if(movie === "crime"){%> <%="selected"%> <%}%>>Crime</option>
                            <option value="disney" <%if(movie === "disney"){%> <%="selected"%> <%}%>>Disney</option>
                            <option value="drama" <%if(movie === "drama"){%> <%="selected"%> <%}%>>Drama</option>
                            <option value="fantasy" <%if(movie === "fantasy"){%> <%="selected"%> <%}%>>Fantasy</option>
                            <option value="historical" <%if(movie === "historical"){%> <%="selected"%> <%}%>>Historical</option>
                            <option value="horror" <%if(movie === "horror"){%> <%="selected"%> <%}%>>Horror</option>
                            <option value="romance" <%if(movie === "romance"){%> <%="selected"%> <%}%>>Romance</option>
                            <option value="science" <%if(movie === "science"){%> <%="selected"%> <%}%>>Science</option>
                            <option value="thriller" <%if(movie === "thriller"){%> <%="selected"%> <%}%>>Thriller</option>
                            <option value="western" <%if(movie === "western"){%> <%="selected"%> <%}%>>Western</option>
                        </select>
                    </div>
                </fieldset>
                <div class="buttonDiv">
                    <button id="Submit">
                        Save preferences
                    </button>
                </div>
                <input id="remove" type="submit" name="remove" value="Remove preferences">
            </form>
        </section>
    </main>
    <script src="scripts/client-filterpage.js"></script>
</body>

</html>
```

### CSS - layer 2:
To enhance the user experience when filtering by film preferences, I added a styling for the second layer in my progressive enhancement technique. For example, I styled the submit and remove button and made my pages responsive. Below is a part of my styling file, in which I styled these parts that I named:

```css
.filtersPage main section form div button {
  /* Save preferences button: */
  display: block;
  width: 100%;
  border-radius: 0.5em;
  font-size: 1em;
  font-weight: 400;
  color: white;
  background-color: #FF8484;
  box-shadow: 1px 1px 2px rgb(49, 49, 49);
  border: none;
  padding: 0.8em 1em;
  cursor: pointer;
}

#remove {
  /* Remove preferences button */
  display: block;
  width: 100%;
  border-radius: 0.5em;
  font-size: 1em;
  font-weight: 400;
  color: #FF8484;
  background-color: White;
  box-shadow: none;
  border: 1px solid #FF8484;
  position: absolute;
  bottom: 2em;
  padding: 0.8em 1em;
  cursor: pointer;
}

.filtersPage main section form fieldset select {
  /* Select styled: */
  font-size: 1em;
  background: white;
  border: solid 2px #DCABA7;
  border-radius: 0.3em;
  padding: 0.5em;
}

@media (min-width: 768px) {
  .swipe main ul {
    display: grid;
    grid-template-columns: 50% auto;
    column-gap: 40px;
  }
}

@media (min-width: 1200px) {
  .swipe main ul {
    grid-template-columns: 33% auto auto;
  }

  .swipe main ul li section {
    width: 100%;
  }
}

```

### JavaScript - layer 3:
To ensure that the user experience is optimally improved, I converted the select box in my JavaScript to an input type with live input and form validation. The input type text gives the user the feeling that he is in control. The live input ensures that the user can and should still be lazy: if he does not want to type further, he can click on the film preference that he wants to choose. The form validation also ensures that the user cannot just type in anything. He also gets feedback when he goes the wrong way.


Below you can see my JavaScript code:
```javascript
// Global initializations:
let selectField,
  movieGenres,
  optionList,
  section,
  buttonDiv,
  message,
  button,
  inputAttributes,
  ul,
  listItems;

// Global declarations:
selectField = document.querySelector('select');
button = document.getElementById('Submit');
buttonDiv = Array.from(document.getElementsByClassName('buttonDiv'));
section = document.querySelector('section');
movieGenres = document.getElementsByClassName('movieGenres');

optionList = [
  'action', 'adventure', 'animation', 'comedy', 'crime',
  'disney', 'drama', 'fantasy', 'historical', 'horror',
  'romance', 'science', 'thriller', 'western'
];
inputAttributes = {
  'name': 'movies',
  'placeholder': 'Movie genre',
  'autocomplete': 'off',
  'id': 'movieSelector'
};

// Calling the functions:
removeElement(selectField);
addElement(movieGenres[0], 'input', inputAttributes, 'normal');
addElement(section, 'p', {
  'class': 'errorMessage'
}, 'before');
addElement(movieGenres[0], 'ul', {
  'class': 'optionList',
  'id': 'list'
}, 'normal');


//Global declaration after removing and adding elements:
inputField = document.querySelector('#movieSelector');
message = document.querySelector('.errorMessage');
ul = document.getElementById('list');
createLi(optionList, ul);
listItems = Array.from(document.getElementsByTagName('li'));

//Adding event listeners:
listItems.forEach(items);
inputField.addEventListener('focusin', focusInput);
inputField.addEventListener('input', checkInput);
buttonDiv[0].addEventListener('click', clicked);

function items(li) {
  //Adding a click event on each list item and when clicked,
  //the submit button can be clicked, classes are added to 
  //the input type and the dropdown ul is not showing.
  li.addEventListener('click', clicked, false);

  function clicked(e) {
    inputField.classList.remove('falseInput');
    button.classList.remove('disabledButton');
    ul.classList.remove('focussed');
    inputField.classList.add('correctInput');
    inputField.value = e.target.innerHTML;
    message.innerHTML = '';
  }
}

function removeElement(element) {
  // Removing the parentNode of the given element:
  element.parentNode.removeChild(element);
}


function addElement(parent, element, Obj, place) {
  // Function for creating a new element and adding attributes:
  let createdElement = document.createElement(element);
  let entries = Object.entries(Obj);
  for (const [prop, val] of entries) {
    if (entries.length !== 0) {
      createdElement.setAttribute(prop, val);
    }
  }
  if (place === 'before') {
    parent.insertBefore(createdElement, parent.firstChild);
  } else if (place === 'normal') {
    parent.appendChild(createdElement);
  }
}

function createLi(options, parent) {
  //Creates a li-item for each option in the options variable:
  options.forEach(function (option) {
    let li = document.createElement('li');
    var text = document.createTextNode(option);
    li.appendChild(text);
    parent.appendChild(li);
  })
}

function focusInput() {
  //Toggles between showing and not showing the ul:
  ul.classList.toggle('focussed');
}

function checkInput(e) {
  //Checks the input and displays the right li-items and styling:
  //Source: https://www.youtube.com/watch?v=In0nB0ABaUk
  //Source: https://www.udemy.com/course/modern-javascript/learn/lecture/9862416#overview
  inputField.classList.remove('correctInput');
  inputField.classList.remove('falseInput');
  let userInput = e.target.value.toLowerCase();
  message.innerHTML = '';

  listItems.forEach(function (li) {
    let text = li.innerHTML.toLowerCase();
    let found = text.indexOf(userInput);
    if (userInput === '') {
      li.style.display = 'block';
    } else if (found === -1) {
      li.style.display = 'none';
    } else {
      li.style.display = 'block';
    }
  })


  if (optionList.includes(userInput)) {
    inputField.classList.add('correctInput');
    button.classList.remove('disabledButton');
  } else if (userInput === '') {
    button.classList.remove('disabledButton');
    inputField.classList.remove('correctInput');
    inputField.classList.remove('falseInput');
  } else {
    inputField.classList.add('falseInput');
    button.classList.add('disabledButton');
  }
}

function clicked() {
  // Checks if button is disabled and then adds a innerHTML:
  if (button.classList.contains('disabledButton')) {
    message.innerHTML = 'Please type a movie from the list.';
  }
}
```

