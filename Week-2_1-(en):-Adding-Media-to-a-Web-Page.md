### Notice
1. Due to unstable network, we will not use C9. Instead, we will use **VS code** from now.  
  
If you would like to keep your files, I recommend you to **bring a USB from home and save your files** or send them to your own email.  
You can download [VS code](https://code.visualstudio.com/download) to practice or modify your codes at home.  
  
VS code is a text editor that helps you with writing codes!  
It provides useful features like syntax highlighting, indentation, and a lot more.  
  
2. I will introduce how to host your web page using GitHub Pages later throughout this course.  
  
# Adding Media to a Web Page
> Let's start adding images, audio, and video files to our page!  
  
Before starting, let's make a folder named `date-your name` in your computer (or your USB if you have one).  
Open VS code and create a new file named `index.html` and save it in that folder.  
Now we are ready to start!

## Images
### First Try
We can add images using the `<img>` tag.  
Let's try adding the following image to our page!  
![Seoul City](img/seoul.jpg)  

First, let's copy and paste the following code to your `index.html` file.
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
      <title>My Blog!</title>
  </head>
  <body>
    <img src="seoul.jpg">
    Seoul is a truly fascinating and interesting city.
  </body>
</html>
```
If you view the file using the browser, you will not be able to see the image because we did not save the image file yet!  
Go ahead and save the file by right clicking on the image above.  
Save the file as `seoul.jpg` in your `date-your name` folder.  
  
Now let's refresh the browser. Do you see the image?  
You will notice that the image is too big that you have to scroll through the image!  

### Resizing Images
Add the `width` and `height` attributes to your `<img>` element like below.
```html
<img src="seoul.jpg" width="300" height="200">
```
Much better!  
The `width` and `height` attributes have values as _pixels_.  
Note that it's safe to have a width **less than 800 pixels** in most browsers.  
You can check the ratio of width and height of your image and resize your image according to it.  
  
Alternatively, you can indicate the width and height of your image using %.
```html
<img src="seoul.jpg" width="100%">
```
This way the image will change its size as you resize the browser.
### Attributes of `<img>` tag
alt src width height

### Inline element vs. Block element

### 
Remember that HTML stands for Hyper**_Text_** Markup Language?  
HTML marks up pure text.  
This means that images are not directly a part of a page like we use them in Word or Powerpoint.  
The browser needs to collect the image from somewhere when encountering the `<img>` tag.  




<h1>My Perfect Blog</h1>
<h2>Seoul, the Lively Fascinating City</h2>
Written at 17 July 2018