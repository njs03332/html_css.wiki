### Aviso
1. Por la conexión de Internet, NO vamos a utilizar C9 , sino usaremos **VS code** desde ahora.  
  
Si quieren guardar los archivoes que hacemos durante la clase, les recomiendo **llevar sus llaves y guardar sus archivos**
 o mandarlos a sus correos.  
Pueden descargar [VS code](https://code.visualstudio.com/download) para practicar o modificar sus códigos en sus casas.  
  
VS code es un editor del texto, que les ayuda con escribir códigos!  
Provee funciónes útiles como resaltado sintaxis y más.   
  
2. Voy a enseñar cómo podemos host sus páginas web usando Hub Pages en el final del curso.  
  
# Agregar Imágenes a la página web
  
Antes de empezar, vamos a crear una carpeta con el nombre de `fecha-su nombre` en su escritor (o en sus llaves si las tienen).  
Abren VS code y hagan un archivo nuevo nombrado `index.html` y guardarlo en la carpeta que apenas creamos.  
Ahora estamos listos para empezar!

### Primer intento
Podemos agregar imágenes usando etiqueta de `<img>`.  
Sigan los siguientes pasos para agregar el imágen de Seúl a nuestra página!  
![Seoul City](img/seoul.jpg)  

Primero, vamos a copiar y pegar el siguiente código a sus archivos de `index.html` file.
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
Si revisan el archivo con el navegador, no pueden ver la imagen porque no han guardado el arcivo de la imagen todavía!
Entonces, vamos a guardar el archivo por el clic derecho encima de la imagen.  
Guarden el archivo como `seoul.jpg` en la carpeta de `fecha-su nombre`.  
  
Ahora, vamos a actualizar el navegador. Se ven la imagen ya?  
La imagen es demasiado grande y tiene que desplazarse para ver la imagen!  

### Cambiar el tamaño de imagen
Añadan los atributos de `width` y `height` en el elemento de `<img>` como abajo.
```html
<img src="seoul.jpg" width="300" height="200">
```
Mucho mejor!  
Los atributos de `width` y `height` tiene sus valores en _píxel_.  
Asegurense de que es en la mayoría de los navegadores, es recomendable tener ancho **menos que 800 píxeles**.  
Pueden chequear el ratio de ancho y altura de la imagen y cambiar el tamaño de la imagen.  
  
Alternativamente, pueden indicar el ancho y la altura de la imagen usando %.
```html
<img src="seoul.jpg" width="100%">
```
En esta manera, el tamaño de la imagen va a cambiarse según el tamaño del navegador.
### Atributos de la etiqueta de `<img>` 
Sabrían que el elemento de `<img>` es empty element.  
Escribimos el fuente de la imagen como el atributo de `src`, y podemos utilizar los atributos de `width` y `height` para cambiar el tamaño de la imagen.  
  
Otro atributo es el atributo de `alt`.
Modifiquen el código como abajo.
```html
<img src="seoul.jpg" width="80%" alt="Seoul City">
```
El atributo de `alt` se usa para añadir la descripción a la imagen.  
Eso puede leerse por el screen reading software, y también se ve la descripción cuando no se la imagen por el problema de la página.  

Les recomiendo siempre usar este atributo porque eso hace las páginas más accesible.  

### Elemento Inline element vs. Elemento Block 
Otra cosa que puedene notar es que el texto _Seoul is a truly fascinating and interesting city._ no va debajo de la imagen, sino empieza justo desde al lado de la imagen.  
Es porque el elemento `<img>` es el _elemento inline_.
![block vs inline](img/block_inline.png)  
Headings(Cabezas), `<p>`, `<ul>`, `<ol>` son _elemenots block_,  
minetras `<a>`, `<img>`, `<strong>`, `<em>` son _elementos inline_.  
Por eso necesitamos utilizar `<br>` para cambiar las líneas cuando usamos elementos inline elements, minetras elementos block contienen cambio de líneas con ellos.  
  
Usando la etiqueta `<p>`, podemos poner el texto debajo de la imagen.
```html
<p>Seoul is a truly fascinating and interesting city.</p>
```
  
### Usar Ruta Relativa
Si el web se vuelve más complicado, es buena idea organizar sus imágenes.  
Es común poner sus imágenes en archivos diferentes.  
Vamos a crear una carpeta se llama `img` dentro de sus carpetas `fecha-su nombre` y desplazar la imagen `seoul.jpg` a la carpeta nueva. (Ctrl + X, Ctrl + V corta y pega el archivo.)  
Ya no pueden ver la imagen en sus navegadores.  
  
Cambien el valor del atributo `src` a `"img/seoul.jpg"`. Ahora, sí se ve!  
Es cómo se indica la ruta del archivo en la manera relativa a `index.html`.  
  
Crean otra carpeta nombrada `cities` dentro de la carpeta de `img` y desplacen la imagen `seoul.jpg` a la carpeta.  
Ahora, cambien la dirección del archivo como `"img/cities/seoul.jpg"`.  
Qúe pasaría si la imagen esté en un directorio más algo que el directorio actual?  
Se usa `..` (dot dot) para indicar un directorio más alto. 
Desplacen el archivo al mismo nivel donde la carpeta de `fecha-su nombre` está situado.  
Cambien el atributo `src` a `"../seoul.jpg"`.  
  
Pueden navegar la ruta de los archivos para buscar sus archivos!
![relative paths](img/relative_path.png)  
Por ejemplo, digamos que quieren acceder el archivo de `logo.jpg` en `nick.html`.  
La ruta sería `../images/logo.jpg`.
  
### Notas
* Las imágenes no son parte de la página mientras sí son parte de Word o Powerpoint.
Recuerdan que HTML significa Hyper**Text** Markup Language?  
HTML consisten en puro texto.  
El navegador tiene que coleccionar la imagen desde algún lado cuando encuentr la etiqueta `<img>` tag.  
  
* Si hacemos nesting la etiqueta `<img>` dentro de la etiqueta`<a>`, pueden convertir la imagen a un enlace a otra página!