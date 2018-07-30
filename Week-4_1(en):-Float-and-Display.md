# Float and Display
> Last time we learned about the CSS box model. This time, let's learn ways to modify the positions of HTML elements on a page in more diverse ways!  
  
Before starting, please create a directory named `date-your name` in your computer or your USB.  
Then copy & paste or download below files.    
[index.html](4th_week/index.html)  
[screen.css](4th_week/css/screen.css)  
[seoul.jpg](4th_week/img/seoul.jpg)  
  
## HTML Flow
As we've already seen while dealing with pure HTML code, an HTML document already has its own rules for displaying and _positioning_ elements even without any CSS applied.  
* **fluidity**: how the content adapts to browser dimensions
* **ordering**: in which order elements appear
* **stacking**: how elements appear on top of each other  
  
This default behavior is called the _flow_ of elements in HTML.  
  
We can use several CSS properties like `height`, `width`, `float`, `position`, `z-index`, `display`, and `clear` to **disrupt** the flow.  
  
## Float
For now, the overall structure of our page looks like this.  
<img src="img/block_level.png" alt="block level elements" width="60%">  
All of the elements sit below and above one another, each taking up the entire horizontal space.  
Let's try adding a sidebar which enables navigating to other category pages like below.  
<img src="img/sidebar.png" alt="page with sidebar" width="60%">  

![add div container](img/container_div.png)