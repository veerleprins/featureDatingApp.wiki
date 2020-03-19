# Codeplan & Feedback

## Feature:
Filter for potential matches using movie hashtags.

## Progressive enhancement:
*Progressive enhancement* is a strategy within development that ensures websites to work in browsers in which stylesheets (CSS) and scripts (JavaScripts) are not supported. It's the idea of **content first**. [Source8](https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/)


I'm going to use this by:

### Browser with only HTML support (Basic page):

A form is created for each filter (gender, movies preferences).
When the user presses the 'save preferences' button, the filters are applied and the user is sent to the homepage.

Because only HTML is possible, my design cannot be seen here. It is a bare page with the colors black and white. In addition, there is no live update and no dynamic site.

### Browser with HTML & CSS support (Standard page):
Because CSS is now possible, my design from my style guide is reflected in the pages. Transitions have also been added so that the user goes through the flow more playfully.

### Browser with HTML, CSS & JavaScript (Pro page):
The JavaScript makes a live update possible. The movie preferences are now shown below the page and can also be removed.

## Progressive disclosure:
*Progressive disclosure* is a design pattern that only shows certain information on a new page when the user has gone through everything on the first page.[Source9](https://www.interaction-design.org/literature/topics/progressive-disclosure)


My application will take advantage of this because the user will only see the filtered list of users after he has saved his preferences.