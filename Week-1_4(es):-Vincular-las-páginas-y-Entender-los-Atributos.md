<h1>Vincular las páginas y Entender los Atributos</h1>
<blockquote><p>Ahora vamos a hacer un vínculo entre páginas para utilizar HTML(<strong>HyperText</strong> Markup Language) completamente! </p>
</blockquote>
<h2>Crear un vínculo a la página existente</h2>
<p>El archivo de  <code>index.html</code> se muestra de la siguiente manera:<br/></p>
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
<p>Vamos a añadir la oración &#39;<em>Check out my GitHub repo!</em>&#39;. Y vamos a hacer que la palabra &#39;<em>GitHub repo</em>&#39; contenga el hipervínculo al depositorio de GitHub nombrado &lt;username&gt;.github.io.<br/>
Si hacemos clic en la palabra <em>GitHub</em>, vamos a entrar la página principal del depositorio de GitHub. </p>
<p>Para hacerlo, utilizamos el <code>&lt;a&gt;</code> tag.<br/>
Rectificamos el código como abajo. (Completamos la cuenta de GitHub con su  &lt;username&gt;.)</p>
<pre><code class='language-html' lang='html'>...
    &lt;h1&gt;This is my first page.&lt;/h1&gt;
    &lt;p&gt;
      Check out my first 
      &lt;a href=&quot;https://github.com/&lt;username&gt;/&lt;username&gt;.github.io&quot;&gt;GitHub repo&lt;/a&gt;!
    &lt;/p&gt;
...
</code></pre>
<p>Hacemos clic en Preview para revisar el resultado en el navegador.<br/></p>
<p><img src='img/c9-preview_a_browser.png' alt='c9-preview browser' referrerPolicy='no-referrer' /></p>
<h2>Introducción al <code>&lt;a&gt;</code> tag y atributo</h2>
<p>Como vemos above, el <code>&lt;a&gt;</code> tag convierte el contenido a un <em>HyperText</em>.<br/>
Si usamos el <code>&lt;a&gt;</code> tag, el atributo <code>href</code> es necesario.<br/>
Indicamos la <strong>dirección destinada</strong> del vínculo como el valor del atributo como en el código arriba.<br/></p>
<h3>Qúe es Atributo?</h3>
<ul>
<li>Todos los elementos de HTML elements pueden tener atributos</li>
<li>Los atributos proveen  la <strong>información adicional</strong> sobre un elemento</li>
<li>Los atributos son siempre especificado en el <strong>start tag</strong></li>
<li>Los atributos en general tienen la forma de un par de nombre/valor como <strong>nombre=&quot;valor&quot;</strong><br/></li>

</ul>
<p>Hay muchos tipos de atributos y cada tag necesita atributo adecuado.<br/></p>
<h2>Crear un vínculo a una página nueva</h2>
<h3>Crear una página nueva</h3>
<p>Primero, vamos a crear una página nueva.<br/>
Añadimos un archivo nuevo nombrado <code>details.html</code> en el workspace.<br/>
Escribimos el siguiente código y guardamos el archivo. (Podemos modificarlos contenidos del código!)<br/></p>
<pre><code class='language-html' lang='html'>&lt;!DOCTYPE html&gt;
&lt;html&gt;
  &lt;head&gt;
    &lt;meta charset=&quot;utf-8&quot;&gt;
      &lt;title&gt;Details&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;h1&gt;Details about me&lt;/h1&gt;
    &lt;ol&gt;
      &lt;li&gt;I live in Seoul.&lt;/li&gt;
      &lt;li&gt;I love dogs.&lt;/li&gt;
      &lt;li&gt;I have two sisters.&lt;/li&gt;
    &lt;/ol&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>Ahora añadimos el siguiente código justo después del elemento <code>&lt;h1&gt;</code> element en el archivo de<code>index.html</code>.</p>
<pre><code class='language-html' lang='html'>&lt;p&gt;
  &lt;a href=&quot;details.html&quot;&gt;Learn more about me.&lt;/a&gt;
&lt;/p&gt;
</code></pre>
<p>Hacemos preview para revisar si el vínculo funciona bien.<br/></p>
<p>Finalmente, añadimos el codígo abajo en el archivo de <code>details.html</code> w. </p>
<pre><code class='language-html' lang='html'>...
    &lt;/ol&gt;
    &lt;a href=&quot;index.html&quot;&gt;Go back to Yuri&#39;s page.&lt;/a&gt;
  &lt;/body&gt;
...
</code></pre>
<p>Hacemos preview en el navegador y vamos a ver si se vincula a las páginas!</p>
<h2>Más atributos del <code>&lt;a&gt;</code> tag</h2>
<blockquote><p>El  <code>&lt;a&gt;</code> tag puede tener otros atributos. Vamos a ver algunos!</p>
</blockquote>
<h3>El atributo de <code>title</code></h3>
<p>Modificamos parte del código de <code>index.html</code> como abajo.</p>
<pre><code class='language-html' lang='html'>...
&lt;p&gt;
  &lt;a href=&quot;details.html&quot; title=&quot;Yuri&#39;s Detail Page&quot;&gt;Learn more about me.&lt;/a&gt;
&lt;/p&gt;
...
</code></pre>
<p>Hacemos preview y tratamos de mover el ráton encima del texto &#39;<em>Learn more about me.</em>&#39;</p>
<p><img src='img/title_tooltip.png' alt='title_tooltip' referrerPolicy='no-referrer' /></p>
<p>Como podemos ver, el valor del atributo de <code>title</code> se muestra como un texto de tooltip text cuando el ráton se mueve encima del elemento en el navegador.<br/></p>
<h3>El atributo de  <code>id</code></h3>
<p>Usando el atributo de <code>id</code> , podemos ir a un punto específico en una página.<br/>
Para examinarlo, cambiamos el contenido el <code>details.html</code> como abajo. (Lo copiamos y pegamos usando Ctrl + v, Ctrl + z)</p>
<pre><code class='language-html' lang='html'>&lt;!DOCTYPE html&gt;
&lt;html&gt;
  &lt;head&gt;
    &lt;meta charset=&quot;utf-8&quot;&gt;
      &lt;title&gt;Details&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;h1&gt;Details about me&lt;/h1&gt;
    &lt;ol&gt;
      &lt;li&gt;I live in Seoul.&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;I love dogs.&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;I have two sisters.&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail4&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li id=&quot;detail5&quot;&gt;detail5&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail6&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail7&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail8&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail9&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
      &lt;li&gt;detail10&lt;/li&gt;
        &lt;p&gt;Hey do you ? I do to !&lt;/p&gt;
        &lt;p&gt;Me Too&lt;/p&gt;
        &lt;p&gt;Me three&lt;/p&gt;
        &lt;p&gt;Me four&lt;/p&gt;
    &lt;/ol&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>El quinto elemento de <code>&lt;li&gt;</code> tiene atributo de <code>id</code> como <code>detail5</code>.<br/>
Ahora, modificamos la parte del archivo <code>index.html</code> como abajo.</p>
<pre><code class='language-html' lang='html'>...
&lt;p&gt;
  &lt;a href=&quot;details.html&quot; title=&quot;Yuri&#39;s Detail Page&quot;&gt;Learn more about me.&lt;/a&gt;
  I am especially proud of my &lt;a href=&quot;details.html#detail5&quot;&gt;5th detail.&lt;/a&gt;
&lt;/p&gt;
...
</code></pre>
<p>Si ponemos el valor de id en un elemento específico después de <code>#</code> en el fin de la dirección del vínculo, podemos ir a un localización específica en una página.</p>
<h3>El atributo de <code>target</code></h3>
<p>Si queremos abrir un tab nuevo para vincular a una página nueva?<br/>
Si ponemos el atributo de target como &quot;_blank&quot; en el <code>&lt;a&gt;</code> tag, el navegador siempre abre la página vinculada en un tab nuevo.<br/>
Añadimos atributo de <code>target</code> donde queramos en el código para que el navegador funcione en esa manera!</p>