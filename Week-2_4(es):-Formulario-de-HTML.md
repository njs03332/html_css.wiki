# HTML Forms
> Vamos a crear formularios en HTML donde los usuarios pueden llenar los datos! 
  
De vez en cuando los usuarios tienen que llenar la información y enviarla al servidor.  
Para hacerlo, necesitamos entradas y botón para enviar como abajo.  
<img src="img/facebook_signup.png" alt="facebook signup" width="50%">  

Mandar datos y guardarlos es el trabajo de back end, que no es el tema de nuestro curso. Pero, diseñar el formulario es el trabajo de front end.  
<img src="img/front_back.png" alt="front end and back end" width="80%">  
  
Antes de empezar, vamos a crear un archivo nuevo nombrado `form.html`.  
  
## Formulario con Entrada Simple
### Crear Entradas
Utilizamos la etiqueta `<form>` para indicar un formulario total con un botón de enviar.  
La etiqueta `<input>` crea un entranda y la etiqueta `<label>` muestra la etiqueta de la entrada. 
```html
<form>
  <label>First Name:</label>
  <input type="text">
</form>
```
Como pueden ver, el elemento `<input>` es un elemento vacío (empty element).  
Se ve bien porque la etiqueta y la entrada están situadas una al lado del otra.  
Pero necesitamos conectar la etiqueta de la entrada al elemento `<input>` en el código.  
Queremos mover el cursor automáticamente a la entrada(field) cuando hacemos el clic en el nombre de la etiqueta.  
Para hacerlo, utilizamos el atributo `for` en la etiqueta `<label>` como un valor y ponemos el mismo valor en el atributo `id` de la etiqueta `<input>`. 
```html
<form>
  <label for="firstName">First Name:</label>
  <input type="text" id="firstName">
</form>
```
Vamos a revisarlo en el navegador!  
También es posible conectar la entrada y la etiqueta si hacemos nesting el elmento `<input>` dentro del elemento `<label>` como abajo.  
```html
<form>
  <label for="firstName">
    First Name:
    <input type="text" id="firstName">
  </label>
</form>
```
Los resultados de dos códigos parecen iguales, pero el segundo código _no funciona en algunos lectores de pantallas._  
Por eso les recomiendo utilizar el primer código.  
  
Vamos agregar otra etiqueta y entrada para apellido.  
  
### Crear Botón
Ahora, necesitamos un botón para enviar. Para hacerlo, utilizamos la etiqueta `<input>` con el atributo `type` con su valor `"submit"`.  
Pueden poner la etiqueta del botón usando el atributo `value`.   
```html
<input type="submit" value="Save!">
```
  
Recuerden que el botón no va a funcionar en realidad!  
Porque es relacionado a back end, y en este curso estamos construyendo la parte que los usuarios ven que es front end.  
  
Pero, hay un atributo que necesitamos agregar a cada entrada para que el formulario sea accesible al los idiomas de programación (back end) para que pueda utilizar los datos.  
Por este propósitom existe el atributo `name`.

Utilizamos el atributo `name` para cada entrada(salvo una para el botón) para indicar el nombre de cada entrada.Y entonces el desarrollador de back end puede acceder cada entrada.  
```html
<form>
  <label for="firstName">First Name:</label>
  <input type="text" id="firstName" name="firstName">

  <label for="lastName">Last Name:</label>
  <input type="text" id="lastName" name="lastName">

  <input type="submit" value="Save!">
</form>
```
  
## Varios Tipos de Entradas
### Email
Pueden usar la etiqueta `<input>` con el tipo(type) `"text"` para recibir correos de los usuarios. Pero existe un tipo de elemento especial solo para los correos, se llama tipo(type) `"email"`.
```html
<input type="email">
```
  
Vamos a agregar las etiquetas y los atributos que hemos aprendido para completar el formulario. 
```html
  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Save!"> 
```
  
Es útil usar el tipoI `email` porque
* El navegador automáticamente valida los datos.  
Si ponen un texto que no tenga el formulario de correo, lo va a avisar a los usuarios.  
* Muestra el teclado adecuado en los aparatos táctiles.  
En las pantallas táctiles, saldrán `@` y `.` automáticamente en el teclado.  
<img src="img/touchscreen_email.jpg" alt="touchscreen email keyboard" width="40%">
  
### Número de Teléfono
Utilizamos el tipo(type) `"tel"` para poner los números de teléfono.  
Podemos escribir el código como abajo.  
```html
  <label for="telephone">Telephone:</label>
  <input type="tel" id="telephone" name = "telephone">

  <input type="submit" value="Save!">
```
Si utilizamos la etiqueta `<input>` con el valor de `type` como `"tel"`, saldrán los números para marcar el número de teléfono.  
<img src="img/touchscreen_tel.jpg" alt="touchscreen dial keyboard" width="40%">
  
[Otros tipos de entradas](https://www.w3schools.com/Html/html_form_input_types.asp)  
  
### Receiving Multiple Lines of Text
There is a special tag `<textarea>` for entries in which you want to receive multiple lines of text.  
* The `<textarea>` tag is not an empty element, as opposed to the `<input>` element.  
* By putting content inside a `<textarea>` element, we can set the default input of the entry.  
* The `<textarea>` element does not need the `type` attribute, because it is its own unique element.  
```html
<label for="yourMessage">Your Message:</label>
<textarea id="yourMessage" name="yourMessage">Thank you.</textarea>
```
Check it on your browser!  
The user can write multiple lines or paragraphs by pressing enter inside the entry.  
  
## Choosing Between a Set of Options
There are 3 types of form fields which let users choose between a set of options.  
1. Select (dropdown)  
<img src="img/select_example.png" alt="select example" width="50%">
  
The selectbox is useful when 
* users already know what they are going to select
* there are so many options that might cover a lot of space  
2. Radio  
<img src="img/radio_example.png" alt="radio example" width="80%">
  
The radio field is useful when 
* it is an important decison
* there are few options and the screen can afford it  
3. Checkbox  
<img src="img/checkbox_example.png" alt="checkbox example" width="80%">
  
The checkbox field is useful when you want to let the user select 2 or more fields simultaneously.  

### Select Field
We use the `<select>` tag to wrap the options and the `<option>` tag to indicate each option.  
```html
<select>
  <option>Red</option>
  <option>Green</option>
  <option>Blue</option>
</select>
```
We need to give each option a `value` attribute which contains the actual data we want to pass along the server (as apposed to the content the user sees).  
Let's say in this case, we need to send the data of the choice in the form of `colorRed` for the Red option, `colorGreen` for the Green option, and so on.  
```html
<select>
  <option value="colorRed">Red</option>
  <option value="colorGreen">Green</option>
  <option value="colorBlue">Blue</option>
</select>
```
  
Now let's add a `name` attribute to the `<select>` tag, through which the back end developer can access the tag.  
```html
<select name="favoriteColor">
```
  
Let's add a label for this set of options and associate the label and the options by using the `for` and `id` attribute as we learned above.
```html
<label for="favoriteColor">What is your favorite color?</label>
<select id="favoriteColor" name="favoriteColor">
  <option value="colorRed">Red</option>
  <option value="colorGreen">Green</option>
  <option value="colorBlue">Blue</option>
</select>
```
  
### Radio Field
By typing the code below, you will be able to see a single radio button on your browser. 
```html
<input type="radio">
```
Let's add labels.  
```html
  <input type="radio" id="fish"><label for="fish">Fish</label>
  <input type="radio" id="vegetables"><label for="vegetables">Vegetables</label>
  <input type="radio" id="salad"><label for="salad">Salad</label>
```
  
By adding the same name to each `<input>` elements, the browser will know that the three options are **associated** and that the user should be able to **select only one** of the three.  
Also, just like when using select fields, we need to indicate the actual data to be sent to the server using the `value` attribute. 
```html
  <input type="radio" id="fish" name="favoriteMenu" value="menu1"><label for="fish">Fish</label>
  <input type="radio" id="vegetables" name="favoriteMenu" value="menu2"><label for="vegetables">Vegetables</label>
  <input type="radio" id="salad" name="favoriteMenu" value="menu3"><label for="salad">Salad</label>
```
  
Now let's add the question for these set of fields.  
We use the `<legend>` tag to indicate the question of the choices and the `<fieldset>` tag to wrap up the question and the choices together.  
```html
<fieldset>
  <legend>Which menu do you prefer? (choose one)</legend>
  <input type="radio" id="fish" name="favoriteMenu" value="menu1"><label for="fish">Fish</label>
  <input type="radio" id="vegetables" name="favoriteMenu" value="menu2"><label for="vegetables">Vegetables</label>
  <input type="radio" id="salad" name="favoriteMenu" value="menu3"><label for="salad">Salad</label>
</fieldset>
```
  
### Checkbox Field
The checkbox field goes almost exactly the same way as the radio field.  
We use the `radio` type input instead.  
```html
<fieldset>
  <legend>Why do you like HTML? (check all that apply)</legend>
  <input type="checkbox" id="fun" name="htmlReason" value="reason1"><label for="fun">It's fun.</label>
  <input type="checkbox" id="easy" name="htmlReason" value="reason2"><label for="easy">It's easy.</label>
  <input type="checkbox" id="exciting" name="htmlReason" value="reason3"><label for="exciting">It's exciting.</label>
  <input type="checkbox" id="no" name="htmlReason" value="reason4"><label for="no">I don't like it. :( :( :(</label>
</fieldset>
```