jQuery is a JavaScript file that you include in your web pages. It lets you find elemetns using CSS-style selectors and then do something with the elements using jQuery methods. 

Have to link jQuery in your index with other JS files.
Uses $(something) to call. 

If a jQuery selector holds more than one element it will only pull information from the first, however it will push information to all. 

When a variable contains a jQuery object start name with $. Example: $listItems = $('li');

No need to loop to apply to multiple elements. jQuery has implicit iteration.
When you want info from series of elements us .each() method.

Chaining - Placing several methods on same selector. Use dot notation. 

Place script at the end of the page before closing of the </body> tag. 

Retrieving:
.html() - Only retrieves the HTML inside the first element in the matched set along with descendants.

.text() - Returns content from every element along with descendants.

Updating:
.html()
.text()
.replaceWith()
.remove()

Inserting elements
.before()
.after()
.prepend()
.append()

Getting and setting attributes
.attr()
.removeAttr()
.addClass()
.removeClass()

.css method lets you retrieve and set the values of CSS properties. Indicate with parenthesis. 
Example: var backgroundColor = $('li').css('background-color');
