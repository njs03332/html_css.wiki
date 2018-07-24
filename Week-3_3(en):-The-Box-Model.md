# The Box Model
> The _box model_ is an important concept to understand how elements are positioned and displayed on a website. Let's learn about the box model!  
## The Concept of Box Model
The main concept of the box model is that **all elements on a web page are interpreted by the browser as living inside of a box**.  
Essentially, a web page is a collection of boxes.  
The box model includes the content area's size(_width_ and _height_) and the element's _padding_, _border_, and _margin_.
![box model](img/box_model.png)
The above image is a visual representation of the box model.  
Each of the properties specify the following:
1. **Width and Height**: width and height of the content area
2. **Padding**: amount of space between the content area and the border
3. **Border**: thickness and style of the border surrounding the content area and padding
4. **Margin**: amount of space between the border and the outside edge of the element
  
## Height and Width
The content of an element has 2 dimensions: height and width.  
By default, the dimensions of an HTML box are set to hold the raw contents of the box.  
The CSS `height` and `width` properties can be used to modify these default dimensions.  
  
Let's set the `width` and `height` of the `.article-body` class like below.  
```css
.article-body {
  background-color: orange;
  height: 650px;
  width: 700px;
}
```
The `background-color` property is added to check the size of the box.  
On the browser, you will notice that the height and width have each been set to 650 and 700 _pixels_.  
Pixels allow you to set the exact size of an element's box.  
> **Note:** When the width and height of an element are set in pixels, it will be the same size on all devices. (Some elements that are sized according to the size of the laptop screen might overflow a mobile screen.)
  
## Border
Borders are used to draw a line that surrounds an element.  
Borders can be specified with the following three properties:
1. `width`: thickness of border (pixels **or** `thin` / `medium` / `thick`)
2. `style`: design of the border (includes `none`, `dotted`, `solid`)
[See all border styles](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style#Values)
3. `color`: color of border (using [built-in color keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#colors_table), [RGB cubic-coordinate system](https://en.wikipedia.org/wiki/RGB_color_model#Geometric_representation), or [HSL cylindrical-coordinate system](https://en.wikipedia.org/wiki/HSL_and_HSV))
Let's add the following declaration to our `.article-body` rule.
```css
border: 3px solid darkorchid;
```
As you can see in the above code, all three properties are set in one line of code, separated by a space.  
The default border is `medium none color`, where `color` is the current color of the element.  
If at least one of the three properties are not set in the CSS file, the default value will be shown.  
  
By setting the `border-radius` property, we can make the box look more like a rounded box, or even like a circle.  
Try adding the following declaration to the `.article-body` rule.  
```css
border-radius: 5px;
```
This will turn all four corners of the border to a radius of 5 pixels. This means the corners will have the same curvature that a circle with radius 5 pixels has.  
If you set the radius equal to the height of the box, or to 100%, you can create a border that is a perfect circle.  
  
## Padding
Padding is the space between the content of a box and the orders of a box, just like the space between a picture and the frame surrounding it in the image below.  
![frame padding](img/frame_padding.png)
Try adding the following declaration to the `.article-body` rule and check the difference on your browser.  
```css
padding: 10px;
```
You can be more specific about the amount of padding on each side of a box's content using the following properties.  
1. `padding-top`
2. `padding-right`
3. `padding-bottom`
4. `padding-left`
  
### Shortcuts for the `padding` property
There is a more simple way to specify the padding of all four sides.  
Instead of writing
```css
padding-top: 6px;
padding-right: 11px;
padding-bottom: 4px;
padding-left: 9px;
```
you can write it all at once like the following.
```css
padding: 6px 11px 4px 9px;
```
Each of the values correspond to the amount of padding in a clockwise rotation.  
When using this method, **you must specify a padding value for all 4 sides.**  
  
If the top and bottom values are equal, and the left and right values are equal like below,
```css
padding-top: 5px;
padding-right: 10px;
padding-bottom: 5px;
padding-left: 10px;
```
you can use the following shortcut.  
```css
padding: 5px 10px;
```
  
## Margin
Margin refers to the space directly outside of the box.  
This property is used when you want different boxes to **have space between each other**.  
Try adding the following declaration to your `.article-body` rule and check it on your browser.  
```css
margin: 20px;
```
Just like the `padding` property, you can be specific about the amount of margin on each side of a box with the following properties: 
1. `margin-top`
2. `margin-right`
3. `margin-bottom`
4. `margin-left`  
  
It is common to see margin values used for a specific side of an element.  
  
### Shortcuts for the `margin` property
Just like the `padding` property, `margin` property has the same shortcuts.  
```css
margin: 6px 10px 5px 12px;
```
```css
margin: 5px 10px;
```
Both of the above codes are valid CSS codes.  
  
## Margin Collapse
One major difference between `padding` and `margin` is that top and bottom margins, also called vertical margins, _collapse_, while top and bottom padding does not.  
![margin collapse](img/margin_collapse.png)
Horizontal margins (left and right) are always displayed and added together.  
However, _vertical margins do not add._  
The larger of the two adjacent vertical margins sets the distance between adjacent elements.  
  
## Overflow
All of the components(width, height, padding, border, margin) add up to comprise an element's size.  
But sometimes, these components result in an element that is **larger than the parent's containing area**.  
To ensure that we can view all such elements, we can use the `overflow` property.  
The `overflow` property controls what happens to content that overflows outside its box.  
It can be set to one of the following:
1. `hidden`: any content that overflows will be **hidden** from view
2. `scroll`: a **scrollbar** will be added to the element's box so that the rest of the content can be viewed by scrolling
3. `visible`: the overflow content will be displayed **outside** the containing element. (default)  
  
For example, if a `div`'s `overflow` property is set to `scroll`, all children of this `div` will display overflowing content with a scroll bar.  
Try changing the `height` and adding a `overflow` property to the `.article-body` rule.  
```css
height: 300px;
overflow: scroll;
```
  
## Visibility
Elements can be hidden from view with the `visibility` property.  
The visibility property can be set to one of the following values:
1. `hidden`: hides an element
2. `visible`: displays an element (default)  
  
Try adding the following declaration to the `.article-body` rule.  
```css
visibility: hidden;
```
You will notice that the contents of the element is hidden but _there is still an empty space where the element is intended to be displayed._  
(To completely remove the element from the web page, you should use `display: none;`)