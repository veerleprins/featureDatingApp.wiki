# Code standards

## HTML
### Use semantic elements
HTML5 uses many different elements. It is important that this is semantic. Why would you use divs if there are already elements that uses the thing you're looking for?

#### Bad code :heavy_exclamation_mark::
````html
<div class="footer"> 
  <div class="navigation">
    <ul>
      <li>licence</li>
    </ul>
  </div>
</div>
````

#### Good code :white_check_mark::
````html
<footer> 
  <nav>
    <ul>
      <li>licence</li>
    </ul>
  </nav>
<footer>
````
[Source11](https://learn.shayhowe.com/html-css/writing-your-best-code/)

### Use alt attribute with images
Images should include the alt attribute. Imagine the image is not working. The user should still be able to know what he should have seen.


Also for screen readers so that blind / visually impaired people can understand what is on the page.

#### Bad code :heavy_exclamation_mark::
````html
<img src="rabbit.jpg">
````

#### Good code :white_check_mark::
````html
<img src="rabbit.jpg" alt="A white rabbit laying in the grass">
````
[Source11](https://learn.shayhowe.com/html-css/writing-your-best-code/)

### Formatting
Formatting is the way you write readable code. For example, this could be nesting your code.
#### Bad code :heavy_exclamation_mark::
````html
<nav>
<ul>
<li>
</li>
<li>
</li>
</ul>
</nav>
````

#### Good code :white_check_mark::
````html
<nav>
  <ul>
    <li></li>
    <li></li>
  </ul>
</nav>
````
[Source12](https://developer.joomla.org/coding-standards/html.html)

## CSS
### Don't use inline styles
Never use inline style within your HTML file. The reason: Pages take longer to load and are difficult to read & maintain.

#### Bad code :heavy_exclamation_mark::
````html
<p style="color: #00000; font-size: 18px;">Hi there!</p>
````

#### Good code :white_check_mark::
````html
<p>Hi there!</p>
````
````css
p {
  color: #00000;
  font-size: 18px;
}
````
[Source11](https://learn.shayhowe.com/html-css/writing-your-best-code/)

### Use multiple lines & spaces
It is better to place all the selectors and declarations on a new line. It is better for readability & to maintain.

#### Bad code :heavy_exclamation_mark::
````css
body {background-color: black;color: white;font-size: 18px;}
````

#### Good code :white_check_mark::
````css
body {
  background-color: black;
  color: white;
  font-size: 18px;
}
````
[Source11](https://learn.shayhowe.com/html-css/writing-your-best-code/)

### Document CSS with a style guide in mind
This prevents you from typing anything at the top of your document, which is overwritten at the bottom of your code.

#### Bad code :heavy_exclamation_mark::
````css
p:nth-of-type() {
  color: blue;
}

p {
  color: black;
}
````

#### Good code :white_check_mark::
````css
p {
  color: black;
}

p:nth-of-type() {
  color: blue;
}
````
[Source13](https://webdesign.tutsplus.com/articles/css-documentation-best-practices--cms-30139)

## JavaScript
### Declare variables outside of for loop
The for loop constantly has to do more work because you request every time something that only needs to be done once.

#### Bad code :heavy_exclamation_mark::
````javascript
for(let i = 0; i < someArray.length; i++) {
   let name = document.getElementsByClassName('name');
   name.innerHtml +=  'The names are: ' + i;
   console.log(i);
}
````

#### Good code :white_check_mark::
````javascript
let name = document.getElementsByClassName('name');
for(let i = 0; i < someArray.length; i++) {
   name.innerHtml +=  'The names are: ' + i;
   console.log(i);
}
````
[Source13](https://code.tutsplus.com/tutorials/24-javascript-best-practices-for-beginners--net-5399)
### Reduce globals
By reducing the amount of global variables, you reduce the change of bad interactions. In addition, it ensures clear code.

#### Bad code :heavy_exclamation_mark::
````javascript
let name = "Noah";
let lastName = "Adams";
let age = 26;
let location = "England";
console.log(name);
````

#### Good code :white_check_mark::
````javascript
let person = {
  name: "Noah",
  lastName: "Adams",
  age: 26,
  location: "Englang"
}
````
[Source13](https://code.tutsplus.com/tutorials/24-javascript-best-practices-for-beginners--net-5399)

### Use semicolons
Although the page often works without semicolons, it is better to use semicolons for legibility and certainty.

#### Bad code :heavy_exclamation_mark::
````javascript
let num1 = 2
let num2 = 5
function logSomething(num1, num2) {
  return num1 * num2
}
console.log(name);
````

#### Good code :white_check_mark::
````javascript
let num1 = 2;
let num2 = 5;
function logSomething(num1, num2) {
  return num1 * num2;
}
````
[Source13](https://code.tutsplus.com/tutorials/24-javascript-best-practices-for-beginners--net-5399)
