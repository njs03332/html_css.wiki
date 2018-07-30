# Display and Position
## Display
We've learned about block and inline elements few weeks ago.  
For example, `<div>` and `<h1>` are _block elements_, which come above and below each other, while `<span>` and `<strong>` are _inline elements_ that only take up as much horizontal space as their content requires and can be directly next to other elements.  
This is because of the **default value of `display` property** that HTML elements have.  
The CSS `display` property provides the ability to change this default display into what we want.  
We will cover 3 values for the `display` property:  
* `inline`
* `block`
* `inline-block`  
  
### `display: inline;`
Inline elements  
* have a box that *wraps tightly* around their content, only taking up the amount of space necessary to display their content.  
* cannot be altered in size with the `height` or `width` properties.  
  
Currently, our navigation bar on the top of the page has each `<li>` element on a separate line.  
This is because `<li>` elements are block-level elements by default.  
We want to make the navigation bar look like the one on this GitHub page, all `<li>` elements on one line.  


### `display: block;`
Block-level elements  
* fill the entire width of the page by default, but their width property can also be set.  
* unless otherwise specified, they are the height necessary to accommodate their content.  
  
For example, let's try adding this CSS code.  
```css
span {
  display: block;
}
```
By doing this, we can change all `<span>` elements, which are inline by default, to block-level elements.  
  
### `display: inline-block`
The `inline-block` display combines features of both inline and block elements. 
