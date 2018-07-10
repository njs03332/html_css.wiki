<h2>Antes de Empezar</h2>
<p>Vamos a aprender la estructura de la aplicación y qúe son HTML y CSS.<br/></p>
<p><a href='ppt/html_1.pdf'>html_1</a></p>
<h1>Empezamos con HTML</h1>
<blockquote><p>Vamos a hacer un código muy simple con HTML!</p>
</blockquote>
<h2>El Primer Código con HTML</h2>
<ol start='' >
<li><p>Abrimos la applicación de NotePad<br/>
<em>Asumimos que se usan Windows OS</em></p>
</li>
<li><p>Escribimos el siguiente código<br/>
<code>&lt;h1&gt;This is my first page.&lt;/h1&gt;</code> </p>
</li>
<li><p>Guardamos el archivo como <code>index.html</code><br/>
<em>El formato debe ser &#39;All files&#39;</em></p>
</li>
<li><p>Buscamos el archivo desde Explorador de Archivos y arrastramos el archivo al tab nuevo en Chrome </p>
<p><img src='img/simple-drag.png' alt='simple-drag' referrerPolicy='no-referrer' /></p>
</li>
<li><p>Ya hicimos nuestro primer código con HTML!<br/>
El &lt;h1&gt; es heading 1 tag, que se usa para definir el título es muy importante<br/></p>
</li>

</ol>
<h2>Vamos a añadir más codigos!</h2>
<p>Añadimos más códigos a nuestro archivo de <code>index.html</code> como abajo.<br/></p>
<pre><code class='language-html' lang='html'>&lt;!-- start of page --&gt;
&lt;h1&gt;This is my first page.&lt;/h1&gt;
&lt;!-- explanation about my feelings --&gt;
&lt;p&gt;I am very proud of it. 
  Hurray! &lt;br /&gt;
  Would you like to take a look at it?&lt;/p&gt;
</code></pre>
<p>Después, lo arrastramos de nuevo al navegador para ver cómo ha cambiado la página.<br/>
La página aparece como abajo.</p>
<p><img src='img/simple-code2.png' alt='simple-code' referrerPolicy='no-referrer' />
Qúe cambios podemos notar? Vamos a revisar cada uno.<br/></p>
<ul>
<li><p><strong>No podemos ver los contenidos entre <code>&lt;!--</code> and <code>--&gt;</code> en el navegador!</strong><br/>
Es porque <code>&lt;!--</code> and <code>--&gt;</code> se usa para indicar el comienzo y el final de un comentario.<br/></p>
<blockquote><p>Un <strong>comment</strong> es una pieza del codigo que ignora el navegador. Se usa para aclarar los códigos. Usar comments es una buena práctica para mejorar la legibilidad de código sobre todo cuando los códigos sean más complicados.</p>
</blockquote>
</li>
<li><p><strong>El contenido mostrado por  <code>&lt;p&gt;</code> tag es más pequeño</strong><br/>
El  <code>&lt;p&gt;</code> tag se usa para indicar los parragrafos.</p>
</li>
<li><p><strong>Pulsar Enter en el código no significa una nueva línea en el navegador!</strong><br/>
HTML ignora la nueva línea hecha por pulsar &lt;Enter&gt; key.<br/>
<em>(Tampoco se refleja dos o más espacios entre letras)</em></p>
</li>
<li><p><strong>El <code>&lt;br&gt;</code> tag cambia la línea. (br=break the line)</strong><br/></p>
</li>
<li><p><strong>El <code>&lt;br&gt;</code> tag no tiene end tag!</strong><br/>
Los elementos con solo un start tag sin contenido o sin un end tag se llaman <strong>empty element</strong>s.<br/>
Empty elements puede ser ambos opening tag y closing tag.( <code>&lt;br /&gt;</code> es exactamente igual con  <code>&lt;br&gt;</code>)</p>
</li>

</ul>
<h2>Nested Structure de HTML</h2>
<h3>Lista de HTML</h3>
<p>Cambiamos el archivo de <code>index.html</code> con el siguiente código.<br/></p>
<pre><code class='language-html' lang='html'>&lt;h1&gt;Things to do&lt;/h1&gt;
&lt;ol&gt;
  &lt;li&gt;Listen carefully to today&#39;s class&lt;/li&gt;
  &lt;li&gt;Have a splendid dinner&lt;/li&gt;
  &lt;li&gt;Go to the grocery store to buy the following items&lt;/li&gt;
&lt;/ol&gt;
</code></pre>
<p>Vamos a revisar cómo aparece en la página en el navegador.<br/></p>
<ul>
<li>El <code>&lt;ol&gt;</code> tag se usa para lista ordenada<br/></li>
<li>El  <code>&lt;li&gt;</code> tag se usa para representar cada artículo en la lista <br/></li>

</ul>
<p>Si queremos añadir otra lista abajo del tercer  <code>&lt;li&gt;</code> elemento?
Como ponemos  <code>&lt;li&gt;</code> tags entre la comienzo y el fin de  <code>&lt;ol&gt;</code> tags, podemos añadir elementos en otros elementos! Eso se llama <strong>nesting</strong>.<br/></p>
<p>Cambiamos parte del archivo <code>index.html</code> como siguiente.</p>
<pre><code class='language-html' lang='html'>...
  &lt;li&gt;Go to the grocery store to buy the following items
    &lt;ul&gt;
      &lt;li&gt;Eggs&lt;/li&gt;
      &lt;li&gt;Onions&lt;/li&gt;
      &lt;li&gt;Cereal&lt;/li&gt;
    &lt;/ul&gt;
  &lt;/li&gt;
...
</code></pre>
<p>Revisamos cómo se ve en el navegador.<br/>
Como podemos suponer, el <code>&lt;ul&gt;</code> tag se usa para la lista desordenada.<br/>
En HTML, es general cambiar líneas y dejar 2 espacios cuando se usa los elementos nesting, pero no es obligatorio. (Aun así, les recomiendo seguir esta costumbre para la legibilidad de código.)<br/></p>
<p><a href='https://www.w3schools.com/html/html_lists.asp'>Learn more about HTML lists</a></p>
<h3>Entendimiento de Nested Relations</h3>
<p>Podemos mejorar nuestro entendimiento de nested relations usando <strong>trees</strong> para visualizarlas.<br/>
Aquí hay un ejemplo de un código simple de HTML.<br/></p>
<pre><code class='language-html' lang='html'>&lt;html&gt;
  &lt;head&gt;
    &lt;title&gt;About Nested Relations&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;p&gt;
      To quote Yuri, &lt;q&gt;It is very important to understand nested relations in HTML.&lt;/q&gt;
    &lt;/p&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>La estructura del código puede convertirse en el diagrama de árboles(tree diagram).<br/></p>
<p><img src='img/nested-tree.jpg' alt='nested-tree' referrerPolicy='no-referrer' />
El el diagrama, el tag  <code>&lt;html&gt;</code> es el root tag.<br/>
El padre de <code>&lt;head&gt;</code> es <code>&lt;html</code>, mientras <code>&lt;head&gt;</code> tiene un hijo, <code>&lt;title&gt;</code>.<br/></p>
<h2>Estructura de Documento HTML</h2>
<p>La siguiente es la estructura básica de documento HTML.</p>
<pre><code class='language-html' lang='html'>&lt;!DOCTYPE html&gt;
&lt;html&gt;
  &lt;head&gt;
    &lt;meta charset=&quot;utf-8&quot;&gt;
    &lt;title&gt;Yuri&#39;s Page!&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;h1&gt;This is my first page.&lt;/h1&gt;
    &lt;p&gt;I am very proud of it.&lt;/p&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<ul>
<li><p><code>&lt;!DOCTYPE html&gt;</code> permite al navegador para que sepa que estamos usando el código moderno de HTML.<br/>
Debe estar en el inicio del código para que el navegador lea el código con HTML5.<br/></p>
</li>
<li><p>El código entero está dentro del elemento de  <code>&lt;html&gt;</code> .
El navegador ya sabe que el archivo es de HTML.<br/></p>
</li>
<li><p>El elemento de  <code>&lt;head&gt;</code> tiene información sobre la página web.</p>
<ul>
<li>El <code>&lt;meta&gt;</code> tag  con el atributo <code>charset</code> definido como <code>&quot;utf-8&quot;</code> informa al navegador que queremos acceso a utf-8 character sets en la página.<br/>
<i> <code>&lt;meta&gt;</code> es también empty element, como <code>&lt;br&gt;</code>!</i><br/>
(Vamos a aprender qúe son atributos pronto. No te preocupes si no los sabes ahora.)<br/></li>
<li>El <code>&lt;title&gt;</code> tag contiene el título de la página, que se ve en la parte arriba en el tab del navegador.<br/></li>

</ul>
</li>
<li><p>El contenido está dentro del elemento de <code>&lt;body&gt;</code> .<br/>
<strong>Solo</strong> el contenido dentro del elemento de <code>&lt;body&gt;</code> está mostrado en el navegador.</p>
</li>

</ul>