# CSS Basics
> We learned in our first class that CSS is used for styling purposes as opposed to HTML, which defines the structure of our web page. Let's learn how to use CSS to add style to our page!  
  
Before starting, let's make a directory in your computer (or in your USB if you have one) named `date-your name`.  
Then click the below files to download them.  
Make sure you save them in the directory you have just created.  
[index.html](3rd_week/index.html)  
[about.html](3rd_week/about.html)  
[memo.html](3rd_week/memo.html)  
[seoul image](3rd_week/img/seoul.jpg)  
After downloading them, create a directory named `img` in your `date-your name` directory and move `seoul.jpg` into `img`. (Ctrl + X, Ctrl + V)  
  
## Adding CSS to HTML
Try adding the following code inside the `<head>` element in `index.html`.
```html
<style>
  h1 {
    color: red;
  }
</style>
```
On the browser, you will notice that your style has been applied.  
Putting in the CSS code inside the `<style>` element is the simplest way to add style to your page.  
However, to add style to all of our pages in a flexible way, it is better to make a separate CSS file.  
Let's make a directory named `stylesheets` in your directory and create a text file named `blog.css`.  
Now let's erase the `<style>` element and type in the following code instead.
```html
<link rel="stylesheet" href="stylesheets/blog.css">
```
By using this `<link>` tag, we can import the code inside `blog.css` and apply it to our `index.html` page.  
You can add the same code to both `about.html` and `memo.html`.  
In the `blog.css` file, write `h1 { color: red; }` and check the browser again.  
Note that a `.css` file is a pure CSS file, so we do not use any HTML code inside the file.  
  
## CSS Rule Structure
![css rule structure](img/css_rule.jpg)  
This is how a typical CSS rule looks like.  
* Selector: which part we are going to apply the style to
* Declaration Block: within the `{}`, specify how we want to style the part we selected
* Declaration: consisted of property and its value in the form of `property: value;`
* We can have as many declarations inside a rule as we like.
