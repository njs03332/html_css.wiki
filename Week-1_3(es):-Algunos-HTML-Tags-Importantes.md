<h1>Algunos HTML Tags Importantes</h1>
<blockquote><p>Vamos a aprender algunos tags de HTML5 que son útiles!<br/>
Hay muchos tags en HTML5, y no podemos cubrir todos en este curso.<br/>
Si quieren aprender más tags, la siguiente página puede ayudarlos : <a href='https://www.w3schools.com/tags/default.asp'>w3schools</a>.</p>
</blockquote>
<h2>Antes de Empezar</h2>
<p>Vamos a crear un archivo nuevo en C9 workspace, nombrado <code>practice.html</code> para experimentar los  tags!</p>
<p><img src='img/c9-new_file.png' alt='c9-new file' referrerPolicy='no-referrer' /></p>
<p>Ponemos el siguiente código en el archivo de <code>practice.html</code>.</p>
<pre><code class='language-html' lang='html'>&lt;h1&gt;Becoming a Web Designer&lt;/h1&gt;
&lt;h2&gt;How do I become a Web Designer?&lt;/h2&gt;
&lt;h3&gt;Learn HTML and CSS&lt;/h3&gt;
&lt;p&gt;
  HTML and CSS are the most &lt;em&gt;basic&lt;/em&gt; languages for web designing!
&lt;/p&gt;
&lt;h3&gt;Learn JavaScript&lt;/h3&gt;
&lt;p&gt;
  Learn JavaScript to display dynamic web pages!
&lt;/p&gt;
&lt;h3&gt;Learn to use diverse libraries&lt;/h3&gt;
&lt;p&gt;
  &lt;strong&gt;Note:&lt;/strong&gt; 
  I recommend you to learn Vanilla JavaScript before getting into advanced libraries.
&lt;/p&gt;
&lt;h2&gt;What makes a better Web Designer?&lt;/h2&gt;
&lt;p&gt;
  As the famous quote goes, &lt;q&gt;Practice makes Perfect.&lt;/q&gt;
&lt;/p&gt;
</code></pre>
<p>Ahora, vamos a ver qúe muestra cada tag!<br/></p>
<h2>Headings</h2>
<p>Tags <code>&lt;h1&gt;</code> ~ <code>&lt;h6&gt;</code> define headings.<br/>
<code>&lt;h1&gt;</code> define el heading más importante, mientras <code>&lt;h6&gt;</code> define lo menos importante.<br/></p>
<blockquote><p><strong>OJO:</strong> No usen HTML headings para tipografía grande o negrita. Headings son solo para headings.</p>
</blockquote>
<h2>Negrita &amp; Cursiva</h2>
<p>El <code>&lt;strong&gt;</code> tag se usa para el texto importante.<br/>
La mayoría de navegadores lo traducen como tipografía negrita.<br/></p>
<p>El  <code>&lt;em&gt;</code> tag se usa para acentuar el texto.<br/>
La mayoría de navegadores lo traducen como tipografía cursiva.<br/></p>
<h2>Cita</h2>
<p>El <code>&lt;q&gt;</code> tag se usa para las citas cortas.<br/>
Los navegadores normalmente ponen comillas en las citas.<br/></p>
<h4>Por qúe usamos el  <code>&lt;q&gt;</code> tags en vez de escribir <code>&quot;&quot;</code>?</h4>
<p>Con el tag, el navegador sabe que el texto es una cita. Es útil porque</p>
<ul>
<li><p>Es  óptimo para los aparatos móviles o navegadores con la función del reconocimiento de voz para  las personas con discapacidad visual.</p>
</li>
<li><p>Es útil para los buscadores que traten de buscar las páginas con las citas.</p>
</li>
<li><p>Podemos aplicar estilos en una manera coherente.(Lo entenderemos después de aprender CSS.)</p>
<p>&nbsp;</p>
</li>

</ul>
<h2>Tipografía Especial</h2>
<p>Hay algunas tipografías especiales en HTML que no se puedan escribir simplemente en el editor. </p>
<p>Tenemos que usar códigos alternativos para aplicar algunas tipografías especiales.<br/></p>
<p>Son los ejemplos de las tipografías especiales más usadas en HTML.<br/></p>
<pre><code class='language-html' lang='html'>&lt;ul&gt;
  &lt;li&gt;Right single quote: &amp;rsquo;&lt;/li&gt;
  &lt;li&gt;Left single quote: &amp;lsquo;&lt;/li&gt;
  &lt;li&gt;Right double quote: &amp;rdquo;&lt;/li&gt;
  &lt;li&gt;Left double quote: &amp;ldquo;&lt;/li&gt;
  &lt;li&gt;Ampersands: &amp;amp;&lt;/li&gt;
  &lt;li&gt;Greater than: &amp;gt;&lt;/li&gt;
  &lt;li&gt;Less than: &amp;lt;&lt;/li&gt;
  &lt;li&gt;Copyright: &amp;copy;&lt;/li&gt;
  &lt;li&gt;Registered symbol: &amp;reg;&lt;/li&gt;
  &lt;li&gt;Trademark symbol: &amp;trade;&lt;/li&gt;
&lt;/ul&gt;
</code></pre>
<p>El código va a tener la siguiente representación.</p>
<ul>
<li>Right single quote: ’</li>
<li>Left single quote: ‘</li>
<li>Right double quote: ”</li>
<li>Left double quote: “</li>
<li>Ampersands: &amp;</li>
<li>Greater than: &gt;</li>
<li>Less than: &lt;</li>
<li>Copyright: ©</li>
<li>Registered symbol: ®</li>
<li>Trademark symbol: ™<br/></li>

</ul>
<p>No podemos escribir esas tipografías directamente porque se pueden equivocar como HTML markup.<br/>
No es necesario memorizar los códigos porque siempre podemos buscarlos en Google o en el siguiente enlace.<br/>
<a href='https://www.w3schools.com/htmL/html_symbols.asp'>See more special characters</a></p>