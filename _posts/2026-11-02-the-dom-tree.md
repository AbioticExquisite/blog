# 4A. The Dom Tree
Ever really wondered how the Document Object Model (DOM) tree worked but just couldn't branch it out in your head? <br>
Here, not only will you figure out how they work, but you will find out through family trees!

The DOM tree is a tree-like hierarchical structure the browser builds from your HTML. Programmers use this anytime they're coding with JavaScript. The DOM tree gives JavaScript a way to access and manipulate web pages. It can help change content, add new elements, remove elements, and respond to user actions. I chose to write about this because *everything* in JavaScript revolves around the DOM tree. If a code was to be put out of place or not written correctly according to the DOM tree, the web page wouldn't display what was intended.

Before I give examples, here's what you should know: 

window is the top-level object, the browser tab. Everything lives inside this. In family terms, this is like the great-great-great-great... many great grandfather (depending on how many elements are used in the code).

Next, you have the document. This holds every element of HTML, and is a property of window, the loaded page. Within the document is html, head, body, etc. We'll get into that later in this **document**. See what I did there? Heh.

Anywho, after the document is html (the root element), then the head and body goes inside. They're siblings with their parent being html. These two tags divide the page into two primary sections. The head is what you don't see on the page: title, meta, and the other stuff that you find in html:5. The body is what you find on the page: lists, paragraphs, headings, etc. Those elements--lists, headings--are the children of body (the direct parent), and html is their grandparent and so on. <br>

Here's an image for visuals:

![This is the diagram of a DOM tree](/blog/images/dom-tree.png "DOM Tree")

With that being said, below are a few examples. <br>
## Example 1 - Finding a Child Node
**HTML:** <br>
<div\ id="box"> (ignore the backslash)<br>
<p\>Paragraph 1</p\> <br>
<p\>Paragraph 2</p\> <br>
</div\>

**JavaScript:** <br>
let box = document.getElementById("box"); <br>
console.log(box.firstElementChild.textContent);

**Explanation:**
Inside the HTML is the code that is building out the text, paragraphs 1 and 2 inside the div. Using JavaScript, box is defined, then the first element child is being consoled.

The output of this would send the first <p\> tag into the console because that is the first child node of the <div\>. Putting .textContent at the end sends it into the console. Without it, nothing would show since firstElementChild is only a read-only DOM property.

## Example 2 - Creating a New Element
**HTML:** <br>
<ul\ id="list"></ul\>

**JavaScript:** <br>
let list = document.getElementById("list"); <br>
let food = document.createElement("li"); <br>
food.textContent = "Pizza"; <br>
list.appendChild(food);

**Explanation:**
The first let statement searches for the ul element, then the second creates a new li element. The food.textContent adds "Pizza" in the <li\> element, and finally, list.appendChild(food) sends the new li inside of ul. This is because li is a child of ul.<br>

The final output has <li\>Pizza</li\> between the <ul\> because list.appendChild(food) takes "Pizza" and sends it inside the list.

A common mistake would be writing food.appendChild(list) and not the other way around. To fix this, keep in mind that in this case, since <ul\> is the one with the id="list," it should be written as list first and not food.

## Example 3 - 
**HTML:** <br>


**JavaScript:** <br>


©2026 AbioticExquisite. All rights reserved.
