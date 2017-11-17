+<!DOCTYPE html>
<html>
<meta charset="utf-8">
<title> Iníciate en HTML</title>
<style>
body{
background-color: rgb(202, 244, 244);
font-family: sans-serif;
font-type: cursive;
}
h1{
font-size: 6;
color: black;
background-color: rgb(255, 100, 0);
font-weight: bold;
border: 15px double;
margin-right: 600px;
margin-left:600px;
position:centre; 
}
p{
font-type:cursive;
}
.indice{
font-style: italic;
font-size: 4;
color: purple;
}
#H,#style, #title, #head, #body,#br {
color: blue;
}
#texto_html{
float: left;
width: 45%;
margin-top: 10px;
margin-left: 10px;
margin-right: 15px;
}
#texto_css{
right: -40px;
float: right;
width: 45%;
margin-top: 10px;
margin-left: 15px;
margin-right: 10px;
}
#principios{
margin-top: 250px;
}
#PB1{
float: left;
margin-left:0px;
width:45%;
border: dotted white 5px;
border: double orange;
border-width:10px
}
#PB2{
float:right;
width: 40%;
margin-left: 70px;
margin-top:-20px;
margin-right: 40px;
border: dotted white 5px;
border: double orange;
border-width:10px
}
#PB3{
float: left;
width:45%;
margin-left:0px;
margin-top: 100px;
border: dotted white 5px;
border: double orange;
border-width:10px
}
#PB4{
float: right;
width: 40%;
margin-left: 70px;
margin-top: 95px;
margin-right: 40px;
border: dotted white 5px;
border: double orange;
border-width:10px
}
#PB5{
float: left;
width:35%;
margin-left:0px;
margin-top: 100px;
border: double orange;
border-width:10px
}
#Ejemplos{
float: centre;
margin-top:850px;
margin-left: 0px;
}
#EP1{
float: right;
width:45%;
margin-right: 50px;
}
#EP2{
float: left;
width:45%;
}
#Reflexiones{
float:centre;
margin-top:650px;
}
#imagen{
margin-left: 700px;
margin-top:200px;
}
#I1{
margin-right:10px;
margin-left:100px;
margin-top:10px;

}
#I2{
margin-right:10px;
margin-left:600px;
margin-top:-28px;

}
#I3{
margin-right:10px;
margin-left:1000px;
margin-top:-28px;

}
#I4{
margin-right:10px;
margin-left:1400px;
margin-top:-28px;

}
#intro{
margin-top:100px;
}
#Antóon{
float: left;
width: 45%;
margin-left: 10px;
margin-right: 10px;
margin-top: 10px;
border:double orange;
border-width:10px;
margin-bottom: 10px;
}
#Adrian{
float: right;
width: 45%;
margin-left: 10px;
margin-right: 10px;
margin-top: 10px;
margin-bottom: 10px;
border: double orange;
border-width:10px;
}
#Final{
margin-top:500px;
}

</style>
<head>
<body>
<p>
<h1> Iníciate en HTML y CSS </h1><br>
<br>


<div id="I1"><font size=5><a href="#introduccion"> Introducción a HTML y CSS</a></font> </div>
<div id="I2"><font size= 5><a href="#principios"> Principios Básicos </a></font></div>
<div id="I3"><font size= 5><a href="#ejemplos"> Ejemplos Prácticos </a></font></div>
<div id="I4"><font size= 5><a href="#Reflexiones"> Reflexiones Personales</a></font></div>
<div id="imagen"><img src="http://web.tecnodus.com/wp-content/uploads/2015/05/html_css.png" width="480"></div><br>

<br>
<p><h3><div id="intro"><a name="introduccion"> Introducción a HTML Y CSS</a></div></h3>
<div id="texto_html"><a href="https://es.wikipedia.org/wiki/HTML"> HTML</a> es un lenguaje de código lanzado en el año 1993, que se utiliza principalmente para el desarrollo de páginas web, estas siglas significan  <strong>HyperText Markup Language</strong>. <br>
Actualmente nos encontramos en la 5ª versión de este lenguaje, que es el estándar que define una estructura básica y un código para la definición de contenido de una página web, como texto, imágenes, vídeos, juegos, entre otros.<br>
<br>
El lenguaje HTML basa su filosofía de desarrollo en la diferenciación. Para añadir un elemento externo a la página (imagen, vídeos, entre otros), este no se incrusta directamente en el código de la página, sino que se hace una referencia a la ubicación de dicho elemento mediante texto. De este modo, la página web contiene solamente texto mientras que recae en el navegador web (interpretador del código) la tarea de unir todos los elementos y visualizar la página final.<br>
Una de sus mejores características es que, aunque corran diferentes versiones de HTML, la mayoría de páginas se siguen pudiendo leer, ya que estas actualizaciones generalmente son optimizaciones para mejorar la experiencia de uso y que otros dispositivos (móviles, tablets, etc.) puedan abrirlas para así poder ver estas páginas desde cualquier parte del mundo.
<br></div></p><br>
<br>
<br> <br>
<div id="texto_css">
<p>Hablemos ahora de <a href="https://es.wikipedia.org/wiki/Hoja_de_estilos_en_cascada">CSS</a>, estas siglas significan <strong>Cascade Style Sheets</strong>, o lo que es lo mismo hojas de estilos en cascada. Este tipo de código fue lanzado el 17 de diciembre de 1996 y la última versión es CSS3. <br>
<br>
Este lenguaje nos permite cambiar el diseño de la página aplicando bordes, márgenes, cambiando el tipo de letra e incluso el color de la misma o su propio tamaño. <br> 
Este estilo de código se complementa a la perfección con HTML, anteriormente citado, debido a que sus funcionamientos son muy similares y nos permite decorar la página anteriormente creada gracias al código HTML. Por tanto, podemos hacer una web sin CSS (solo HTML) pero no podemos hacer una web utilizando únicamente este lenguaje (CSS).<br>
<br></div></p><br>
<br>

<div id="principios">
<h3><a name="principios"> Principios básicos </a></h3>

<p> Debemos saber que el lenguaje HTML está basado en etiquetas y marcas, estas etiquetas las marcamos con los signos "<" y ">", para marcar el fin de la etiqueta tenemos que poner / y dentro de ellas introduciremos el nombre de las etiquetas. Algunas de las etiquetas mas importantes son las siguientes: <br>
</div>
<ul> 
<div id="PB1"><li> <em  id="H">h</em> acompañado de un número, según el nivel de importancia, siendo el 1 el más importante, etc: para indicar un título.<br> <img src="http://www.programandomiweb.com/wp-content/uploads/2014/11/Codigo-h1-html.jpg" width="480">
<br> (Imagen tomada de <a href="http://www.programandomiweb.com/wp-content/uploads/2014/11/Codigo-h1-html.jpg"> programando mi web</a>)<br>
<br></div></li><br>
<div id="PB2"> <li> <em id="title">title</em> , en medio de esta etiqueta escribiremos el título de la web.<br> <img src="http://media.tumblr.com/tumblr_lzayi9PZaR1qh2zb3.jpg" width="480">
<br> (Imagen de <a href="http://d03collaguazosteeven1d2.blogspot.com.es/2015/04/titulo-de-pagina.html"> d03collaguazosteeven1d2</a>)<br>
<br></div></li><br>
<br>
<div id="PB3"><li> Hay algunas etiquetas que no deben faltar nunca; la primera que tenemos que poner en el código es HTML, para indicar que estamos usando este lenguaje de código. Luego las etiquetas <em id="head">Head</em> y <em id="body">Body</em> no deben faltar nunca, <strong>Head</strong> es la información que el ordenador lee para reconocer que es una página web, y <strong>Body</strong> englobará todo el contenido visible dentro de una página web.<br> <img src="https://disenowebakus.net/imagenes/articulos/estructura-basica-de-una-pagina-web-en-html.jpg" width="480"><br>
(Imagen tomada de <a href="https://disenowebakus.net/domine-html-y-dhtml-primeros-pasos.php"> disenowebakus </a>)<br>
<br></div></li>
<div id="PB4"><li> <em id="style">style</em>, esta etiqueta nos permite introducir el código CSS para diseñar la web. <br> <img src="https://misapuntesyacimientos.files.wordpress.com/2016/02/css-intro-3.png" width="480"><br>
(Imagen tomada de <a href="https://misapuntesyacimientos.wordpress.com/2016/02/17/css-introduccin-a-las-hojas-de-estilo-en-cascada/">misapuntesyacimientos</a>)<br>
<br></div></li>
<div id="PB5"><li> <em id="br">br</em>, esta etiqueta realiza la función de la tecla <strong>intro</strong>, es decir, un salto de línea.<br><br><img src="https://cdn-images-1.medium.com/max/1600/1*XSf_MTsDVHVTcjogZ0M68A.png" width="480"><br>
<(Imagen tomada de <a href="https://didactum.mx/aprendiendo-html-en-5-minutos-ilustrado-fd99049c5644">didactum.mx</a>)<br></div></li><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
</p><br>

<div id="Ejemplos">
<h3><a name="ejemplos"> Ejemplos prácticos</a></h3>
</div>
<iframe width="1280" height="720" src="https://www.youtube.com/embed/ItZN6o0ylao" frameborder="0" gesture="media" allowfullscreen></iframe>
<br><br><br><br><br>
<div id="EP1"><img src="http://cefire.edu.gva.es/file.php/1/Comunicacion_y_apertura/B3_PaginaWeb/F3_3_2_CodHTML.JPG" width="860"><br>
<br>Esta segunda imagen representa la parte del código más visible a la hora de abrir la web, es decir: los textos, las imágenes o los encabezados de cada apartado. 
</div>

<div id="EP2"><img src="http://188.226.138.109/wp-content/uploads/2010/07/css.png" width="400"><br>
<br>Esta captura nos muestra la parte del código correspondiente,mayoritariamente, a CSS. Por lo tanto, podemos ver como es la personalización de una página web, es decir, el color del algunas palabras, los agrupamientos de imágenes y textos o listas de elementos numerados y sin numerar.  
</div>

<div id="Reflexiones">
<h3><a name="Reflexiones"> Reflexiones personales</a></h3>
</div>
Como esta página web ha sido creada por Antón Caeiro Insua y Adrián Botana Lata que cursan 2º Bachillerato en el <a href="http://www.edu.xunta.gal/centros/iesblancoamorculleredo/">IES Eduardo Blanco Amor</a>, cada uno va a contar su experiencia:
<div id="Antóon"> 
<h4>Antón</h4><br>

Ha sido un proceso bastante laborioso, sobretodo al principio ya que lo más difícil a la hora de realizar una página web es crearla y estructurarla desde cero. Una vez que ya tienes una idea de como puede llegar a verse tu web, la tarea se vuelve más sencilla debido a que gracias al curso online de HTML y CSS de <a href="https://es.khanacademy.org/">Khan Academy</a> he aprendido muchos de los conceptos básicos necesarios para poder crear una buena página web. <br>
La verdad es que me resultó entretenido todo el proceso de pensar el contenido y la estructuración de la página web y no resultó una tarea demasiado compleja, aunque si laboriosa.<br>
<br>
</div>
<div id="Adrian">
<h4>Adrián</h4><br>
<br>
Desarrollar una página web no me parece difícil, lo que si es un proceso complejo y bastante largo, hay que tener en cuenta que es la primera vez que realizamos una, por eso el tiempo que necesitamos fue más largo, esta web ha sido posible gracias al curso online de HTML y CSS de <a href="https://es.khanacademy.org/">Khan Academy</a>, curso que ambos realizamos para aprender a desarrollar las cosas básicas de estos dos lenguajes de código, algo, sin duda alguna, útil.<br>
Todo el proceso realizado me ha gustado bastante, al principio tuvimos muchas dudas de como estructurar la web, pero una vez las resolvimos y decidimos su estructura base, el resto ha sido bastante sencillo, y es recomendable tener una estructura base en mente si no darás muchos cambios y harás y desharás una y otra vez. <br>
Este proyecto ha sido una buena experiencia que añadir a la curva de aprendizaje.<br>
<br>
</div>

<div id="Final">
<h1> Adrián Botana Lata 2ºBac "B"<br>
Antón Caeiro Insua 2ºBac "A"<br>
<a href="http://www.edu.xunta.gal/centros/iesblancoamorculleredo/">IES Eduardo Blanco Amor</a>
<img src="https://pbs.twimg.com/profile_images/825107888569991168/0wp72Ola_400x400.jpg" width="480"></h1>
</div>

