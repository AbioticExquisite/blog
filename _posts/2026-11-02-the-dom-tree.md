# 4A. The Dom Tree
Ever really wondered how the Document Object Model (DOM) trees worked but just couldn't branch it out in your head? <br>
Here, not only will you figure out how they work, but you will find out through family trees!

The DOM tree is a tree-like hierarchical structure the browser builds from your HTML. Programmers use this anytime they're coding with JavaScript. The DOM tree gives JavaScript a way to access and manipulate web pages. It can change content, add new elements, remove elements, and respond to user actions. I chose to write about this because *everything* in JavaScript revolves around the DOM tree. If a code was to be put out of place or not written correctly according to the DOM tree, the web page wouldn't display what was intended.

Before I give examples, here's what you should know: window is the top-level object, the browser tab. Everything lives inside this. In family terms, this is like the great-great-great-great... many great grandfather (depending on how many elements are used in the code).

Next, you have the document. This holds every element of HTML, and is a property of window, the loaded page. Within the document is html, head, body, etc. We'll get into that later in this **document**. See what I did there? Heh.

Anywho, after the document is html (the root element), then the head and body. They're siblings with their parent being html. These two tags divide the page into two primary sections. The head is what you don't see on the page: the title, meta, and the other stuff that you find in html:5. The body is what you find on the page: lists, paragraphs, headings, etc. Those elements--lists, headings--are the children of body (direct parent), and html is their grandparent and so on. <br>
Here's an image for visuals:

(image here)

// <html> - holds every single element
// <head>
//  <title>DOM Tree</title> - child of <head>
// </head> \
//          - children of <html>, siblings of each other
// <body>  /
//  <p>I love DOM trees!</p> - child of body, sibling of ul
//   <ul> - child of body, parent of li
//    <li>Uno</li>  \
//                    - children of <ul>, siblings of each other
//    <li>Deux</li> /
//  </ul>
// </body>
// </html>


With that being said, here are a few examples.

## Example 1 - Accessing an Element
Beneath is a piece of code.
// **HTML:** <p id="fact">Welcome</p>
**JavaScript:**
// let para = document.getElementById("fact");
// console.log(para);
// console.log(para.textContent);
What each part does is that the document is referring to the webpage.
