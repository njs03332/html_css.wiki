# Tablas de HTML
> Vamos a aprender a hacer tablas para mostrar los datos efectivamente en HTML!
  
Digamos que queremos agregar la siguiente tabla al segundo artículo en la página `index.html`.  
![busiest flights](img/flight_table.png)
Para las tablas, utilizamos la etiqueta `<table>`.  
Cada línea está indicada por la etiqueta `<tr>` (table row), y cada celda está indicada por la etiqueta `<td>` (table data).  
La línea en el top con los nombres de cada columna puede aplicarse la etiqueta `<th>` (table header) en vez de la etiqueta `<td>`.
  
Ahora el código aparece como abajo.  
```html
        <table>
          <tr>
            <th>Rank</th>
            <th>From</th>
            <th>To</th>
            <th>Monthly Passengers</th>
          </tr>
          <tr>
            <td>1</td>
            <td>Jeju International</td>
            <td>Seoul Gimpo</td>
            <td>1,284,989</td>
          </tr>
          <tr>
            <td>2</td>
            <td>Sapporo New Chitose</td>
            <td>Tokyo Haneda</td>
            <td>688,394</td>
          </tr>
          <tr>
            <td>3</td>
            <td>Melbourne</td>
            <td>Sydney Kingsford Smith</td>
            <td>663,037</td>
          </tr>
          <tr>
            <td>4</td>
            <td>Fukuoka</td>
            <td>Tokyo Haneda</td>
            <td>622,882</td>
          </tr>
          <tr>
            <td>5</td>
            <td>Delhi</td>
            <td>Mumbai</td>
            <td>537,186</td>
          </tr>
        </table>
```
Es una buena idea utilizar las etiquetas de `<thead>` y `<tbody>` para añadir el significado.  
La primer línea va dentro del elemento `<thead>` mientras el resto va dentro del elemento `<tbody>`.  
La razón por la cual utilizamos las etiquetas es para **agregar significado semántico**, y **para aplicar estilo**. (Igual como los objetivos de los elementos estructurales semánticos!)  
También podemos utilizar el elemento `<tfoot>` para la columna que está de abajo de la tabla.  
```html
<tfoot>
  <tr>
    <td>Total</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>3,796,428</td>
  </tr>
<tfoot>
```
> **Nota:** No importa donde se pone el elemento `<tfoot>` dentro del elemento `<table>`. Siempre se aparece de abajo de la tabla.