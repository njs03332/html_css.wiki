# Float and Display
> Last time we learned about the CSS box model. This time, let's learn ways to modify the positions of HTML elements on a page in more diverse ways!  
  
Before starting, please create a directory named `date-your name` in your computer or your USB.  
Then copy & paste or download below files.    
[index.html](4th_week/index.html)  
[seoul.jpg](4th_week/img/seoul.jpg)  
  
Additionally, make a file named `blog.css` in your directory.  
  
## HTML Flow
As we've already seen while dealing with pure HTML code, an HTML document already has its own rules for displaying and _positioning_ elements even without any CSS applied.  
* **fluidity**: how the content adapts to browser dimensions
* **ordering**: in which order elements appear
* **stacking**: how elements appear on top of each other  
  
This default behavior is called the _flow_ of elements in HTML.  
  
We can use several CSS properties like `height`, `width`, `float`, `position`, `z-index`, `display`, and `clear` to **disrupt** the flow.  
  
## Float
For now, the overall structure of our page looks like this.  
<img src="img/block_level.png" alt="block level elements" width="50%">  
All of the elements sit below and above one another, each taking up the entire horizontal space.  
  
Let's try adding a **sidebar** which enables navigating to other category pages like below.  
<img src="img/sidebar.png" alt="page with sidebar" width="50%">  
Here, the sidebar and the main area sit side by side one another.  
  
Before creating a sidebar, let's make the content of the whole page have a maximum width.  
This is important because it is hard for the human eye to read text when it is spread throughout the horizontal space of the entire browser window.  
To do this, let's create a `<div>` with `class="container"` and put the whole content in the `<body>` element inside the `<div>`.  
Then, let's add the following CSS code. 
```css
.container {
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}
```
If you set the `max-width` property for an element, the element will have a maximum width of 800 pixels, and no bigger.  
If you set `margin-left` and `margin-right` properties to `auto`, the content will be centered horizontally.  
  
<div style="margin-left: 20px;">
### `width` vs. `max-width`
As mentioned previously, block-level elements by default take up the full width available by default.  
To change this(_break the flow_), we can use the `width` or `max-width` property.  
If you use `width` (with pixels), the element will have a fixed width that _does not change_ according to the browser size.  
However, if you use `max-width`, the element will be _resized_ when the browser width is smaller than the `max-width` value.  
This is useful when making a site usable on small devices.  
Try resizing the browser window to less than 800 pixels wide, and see how the container resizes its width!  
  
> **Note**: If you set only the `max-width`, the width of the child elements need to be specified by %, not by pixels.  
This is because setting them by pixels might lead to overflows in small devices.  
  
</div>
  

![add div container](img/container_div.png)