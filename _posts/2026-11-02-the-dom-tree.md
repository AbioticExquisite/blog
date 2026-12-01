# 4A. The Dom Tree
Ever really wondered how the Document Object Model (DOM) tree worked but just couldn't branch it out in your head? <br>
Here, not only will you figure out how they work, but you will find out through family trees!

The DOM tree is a tree-like hierarchical structure the browser builds from your HTML. Programmers use this anytime they're coding with JavaScript. The DOM tree gives JavaScript a way to access and manipulate web pages. It can help change content, add new elements, remove elements, and respond to user actions. I chose to write about this because *everything* in JavaScript revolves around the DOM tree. If a code was to be put out of place or not written correctly according to the DOM tree, the web page wouldn't display what was intended.

Before I get to the main content, here's what you should know: <br>
window is the top-level object, the browser tab. Everything lives inside this. In family terms, this is like the great-great-great-great... many great grandfather (depending on how many elements are used in the code).

Next, you have the document. This holds every element of HTML, and is a property of window, the loaded page. Within the document is html, head, body, etc. We'll get into that later in this **document**. See what I did there? Heh.

Anywho, after the document is html (the root element), then the head and body goes inside. They're siblings with their parent being html. These two tags divide the page into two primary sections. The head is what you don't see on the page: title, meta, and the other stuff that you find in html:5. The body is what you find on the page: lists, paragraphs, headings, etc. Those elements--lists, headings--are the children of body (the direct parent), and html is their grandparent and so on. <br>

Here's an image for visuals:

![This is the diagram of a DOM tree](/blog/images/dom-tree.png "DOM Tree")

With that being said, below are a few examples. <br>
## Example 1 - Finding a Child Node
**HTML:** <br>
// (ignore the backslash) <br>
<div\ id="box"><br>
<p\>Paragraph 1</p\> <br>
<p\>Paragraph 2</p\> <br>
</div\>

**JavaScript:** <br>
let box = document.getElementById("box"); <br>
console.log(box.firstElementChild.textContent);

**Explanation:**
Inside the HTML is the code that is building out the text, paragraphs 1 and 2 inside the div. Using JavaScript, box is defined, then the first element child is being consoled.

The output of this would send the first <p\> tag into the console because that is the first child node of the <div\>. Putting .textContent at the end sends it into the console.

**Common Mistake:** A common mistake would be forgetting to write .textContent. Without it, nothing would show in the console since firstElementChild is only a read-only DOM property. On the page, both Paragraph 1 and Paragraph 2 would show. So be sure to put .textContent if you want to see the output from the console.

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

## Example 3 - Moving Through Sibling Nodes
**HTML:** <br>
<ul\> <br>
  <li\ id="list">Apple</li\> <br>
  <li\>Banana</li\> <br>
  <li\>Smoothie</li\> <br>
</ul\>

**JavaScript:** <br>
let list = document.getElementById("list"); <br>
console.log(list.nextElementSibling.textContent);

**Explanation:** Inside the HTML there's a bullet-point list. The first li has an id of "list." In JavaScript, we get the element by the id, then log list.nextElementSibling.textContent. This will show the output as "Banana" shown in the console. This is because all the li are in the ul, making them siblings with ul as their direct parent. The nextElementSibling goes from "Apple" to "Banana," since "Apple" is the one with the id followed by "Banana" (the next element sibling).

**Common Mistake:** A common mistake might be to type out console.log(list[1]). The output of this would be undefined. However, to fix this and still use square brackets, it has to be written like this: <br>
HTML: <br>
// (move id="list" from the first li inside ul)
<ul\ id="list"><br>
  <li\>Apple</li\> <br>
  <li\>Banana</li\> <br>
  <li\>Smoothie</li\> <br>
</ul\>

JavaScript: <br>
let list = document.getElementById("list"); <br>
console.log(list.children[1].textContent);

Then inside the console you will find, "Banana".

## Why's the DOM tree so important?
Understanding the DOM tree is an incredibly valuable skill as it connects HTML, CSS, and JavaScript all together. Without the DOM, a webpage would just be static and, well, boring (minus CSS). Not only will you be able to make web pages interactive, but you'll better understand how websites are structured through the hierarchy. Content will be more dynamic, debugging will be easier, and even CSS selectors can be written better. 

Ultimately, this concept will help me in future endeavors because knowing where each element lies and their purpose in the code helps keep it together and properly functional. Did I mention it's basically like a family tree? They're holding each other up and everything falls apart if an element is on the wrong branch, or trunk. Get it?

Happy coding!

©2026 AbioticExquisite. All rights reserved.
