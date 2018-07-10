<h1>Uso de C9 y GitHub Pages</h1>
<blockquote><p>Vamos a codificar con C9 y haremos nuestra propia página usando GitHub pages!</p>
</blockquote>
<h2>Github Pages</h2>
<p>Usando GitHub Pages, podemos <strong>host</strong> las páginas públicas en el servidor de GitHub a través de Git depositarios.<br/>
Es una manera muy fácil (y  <strong>gratis</strong>) para host páginas estáticas!</p>
<h3>Antes de Empezar</h3>
<p>Cambiamos el archivo de index.html como abajo para que se parezca más ordenado.<br/>
Podemos poner nuestros nombres en el elemento de <code>&lt;title&gt;</code> en vez del mío!</p>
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
<p>Ya estamos listos.</p>
<h3>Empezamos!</h3>
<ol start='' >
<li>Entramos a <a href='https://github.com'>GitHub</a></li>
<li>Creamos nuestra cuenta de GitHub (con plan gratis)</li>
<li>Creamos un New User Pages Repository(depositorio)<br/>
<em>El nombre del depositorio debe ser <strong>&lt;cuenta del usar&gt;.github.io</strong></em>  <br/></li>

</ol>
<p>  <img src='img/github-account.png' alt='creating a repository' referrerPolicy='no-referrer' /></p>
<ol start='4' >
<li><p>Entramos a <a href='https://c9.io/login'>C9</a> y hacemos clic en el ícono de GitHub</p>
</li>
<li><p>Hacemos la autorización</p>
</li>
<li><p>Ponemos la cuenta de GitHub y la contraseña para registrarnos</p>
</li>
<li><p>Entramos a &#39;Repositories&#39; y los clonamos  <br/></p>
<p><img src='img/c9-clone_repo.png' alt='c9-clone repo' referrerPolicy='no-referrer' /></p>
</li>
<li><p>Creamos el Workspace desde el depositorio  <br/></p>
<p><img src='img/c9-create_workspace.png' alt='c9-create workspace' referrerPolicy='no-referrer' /></p>
</li>
<li><p>Subimos el archivo de <code>index.html</code>     <img src='img/c9-upload_file.png' alt='c9-upload file' referrerPolicy='no-referrer' /></p>
</li>
<li><p>Algunos tips para editar</p>
<ul>
<li>Ctrl + s = guardar el archivo presente</li>
<li>Ctrl + z = deshacer la acción anterior</li>
<li>Ctrl + Shift + z = rehacer la acción</li>
<li><a href='https://docs.c9.io/docs/keybindings'>and more</a></li>

</ul>
</li>
<li><p>Podemos utilizar &#39;Preview&#39; para revisar los cambios en tiempo real  <br/></p>
<p><img src='img/c9-preview.png' alt='c9-preview.png' referrerPolicy='no-referrer' /></p>
</li>
<li><p>También podemos verlo en el navegador</p>
<p><img src='img/c9-preview_browser.png' alt='c9-preview on browser' referrerPolicy='no-referrer' /></p>
</li>

</ol>
<blockquote><p>Para reflejar los cambios en C9 en el depositorio de GitHub, tenemos que realizar los siguientes pasos(13~16) cada vez.</p></blockquote>
<ol start='13' >
<li>Escribimos <code>git status</code> en el bash para chequear untracked files<br/>
<em>No te preocupes si no entiendes las ideas relacionadas con git! Por ahora, solo seguimos las instrucciónes para host las páginas que hicimos.</em></li>

</ol>
<p>   <img src='img/c9-bash-status.png' alt='c9-bash git status' referrerPolicy='no-referrer' /></p>
<ol start='14' >
<li>Escribimos <code>git add index.html</code> en el bash para añadir el archivo<br/>
<em>Alternativamente, podemos escribir <code>git add .</code> para añadir todos los archivos que hayan cambiandos!(en este caso, solo el archivo de <code>index.html</code> )</em></li>

</ol>
<ol start='15' >
<li>Escribimos <code>git commit -m &quot;initial commit&quot;</code> para commit los cambios</li>
<li>Escribimos <code>git push origin master</code> para push los commit a GitHub<br/></li>
<li>Entramos al depositorio en GitHub y vamos a ver los cambios</li>
<li>En un tab nuevo, entramos a la página, poniendo el enlace <code>&lt;username&gt;.github.io</code><br/>
<em>Necesitaríamos esperar unos 10 minutos.</em><img src='img/github-page_hosted.png' alt='github-page hosted' referrerPolicy='no-referrer' /></li>

</ol>