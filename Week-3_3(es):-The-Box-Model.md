# Modelo de Caja(The Box Model)
> El _box model_ es un concepto muy importante para entender como los elementos están situados y demostrados en la página web. Vamos a aprender sobre el box model!  
## El Concepto de Box Model
El concepto principal de box model es que **todos los elementos en una página web puede interpreterse por un navegador como una vida dentro de una caja**.  
Básicamente, una página web es una colección de las cajas.  
El box model incluye el tamaño(_width_ and _height_), _padding_, _border_, y _margin_.
![box model](img/box_model.png)
La imagen arriba es una representación visual del box model.  
Cada propiedad indica el siguiente:
1. **Width and Height**: ancho y altura del área del contenido
2. **Padding**: espacio entre el área del contenido y el borde
3. **Border**: el espesor y el estilo del borde que envuelve el área del contenido y padding
4. **Margin**: espacio entre el border y el borde fuera del elemento
  
## Height y Width
El contenido de un elemento tiene dos dimensiones: altura y ancho. 
Por defecto, las dimensiones de un box de HTML envuelve los contenidos crudos del box. 
Las propiedades `height` y `width` se pueden usar para modificar las dimensiones.  
  
Vamos a poner `width` y `height` de la clase `.article-body` como se muestra abajo.  
```css
.article-body {
  background-color: orange;
  height: 650px;
  width: 700px;
}
```
La propiedad `background-color` está agregada para revisar el tamaño del box.  
En el navegador, podemos ver que la altura y el ancho son 650 píxeles y 700 píxeles respectivamente.  
Usamos píxeles para decidir el tamaño exacto del box de un elemento.  
> **Nota:** Cuando el ancho y la altura de un elemento están en píxeles, en todos los aparatos el box será el mismo tamaño. (Algunos elementos con el tamaño adecuado para la pantalla de computador portátil se demarraría en la pantalla de un celular.)
  
## Border
Border se usa para dibujar la línea que envuelve un elemento.  
Border puede ser específico con las siguientes propiedades:
1. `width`: el espesor de border (en píxeles **o** `thin` / `medium` / `thick`)
2. `style`: diseño de border (incluye `none`, `dotted`, `solid`)
[Todos los estilos de border](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style#Values)
3. `color`: el color de border ([built-in color keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#colors_table), [RGB cubic-coordinate system](https://en.wikipedia.org/wiki/RGB_color_model#Geometric_representation), o [HSL cylindrical-coordinate system](https://en.wikipedia.org/wiki/HSL_and_HSV))
Vamos a agregar la siguiente declaración a la regla de `.article-body`.
```css
border: 3px solid darkorchid;
```
Como podemos ver en el código arriba, todas las tres propiedades están en una línea del código, separadas por un espacio. 
Por defecto, la propiedad de border tiene el valor de `medium none color`, en el que el `color` el el color actual del elemento.  
Si una o dos de las tres propiedades no están especificadas en el archivo de CSS, el valor por defecto va a mostrarse. 
  
Con la propiedad de`border-radius`, podemos crear un box con el borde redondeado o podemos crear un círculo.  
Vamos a agregar la siguiente regla a `.article-body`.  
```css
border-radius: 5px;
```
Los cuatro esquina del borde tienen radio de 5 píxeles. Eso significa que las esquinas tiene la misma curvatura de un círculo con el radio de 5 píxeles.  
Si ponemos el valor de radio igual como la altura del box o como 100%, tendremos un círculo perfecto.  
  
## Padding
Padding es el espacio entre el contenido y el borde del box, como el espacio entre la pintura y el marco en la imagen abajo.  
![frame padding](img/frame_padding.png)
Vamos a agregar la siguiente declaración a la regla de `.article-body` y vamos a revisar la diferencia en el navegador.  
```css
padding: 10px;
```
Pueden ser más específico en padding con las siguientes propiedades.  
1. `padding-top`
2. `padding-right`
3. `padding-bottom`
4. `padding-left`
  
### Atajos para la propiedad `padding`
Hay atajos para especificar cada lado de padding.  
En vez de escribir
```css
padding-top: 6px;
padding-right: 11px;
padding-bottom: 4px;
padding-left: 9px;
```
Pueden escribirlo de una vez como pueden ver abajo.
```css
padding: 6px 11px 4px 9px;
```
Cada valor significa cada lado en el sentido de las agujas del reloj.  
Cuando utilizan esa manera, **tienen que ponder valores para todos cuatro lados.**  
  
Si los valores para top y bottom son iguales, y los valores de left y right son iguales como abajo,
```css
padding-top: 5px;
padding-right: 10px;
padding-bottom: 5px;
padding-left: 10px;
```
pueden utilizar el siguiente atajo.  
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