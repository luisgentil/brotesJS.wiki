## Anotaciones sobre JS - reutilizar conocimiento  

### Phonegap - GitHub
En principio, basta con subir la carpeta www y el config.xml para que funcione. Pendiente de comprobar, aunque casi.

### JS - general
**Split**: separar textos según un signo / carácter (en este caso, según el carácter especial '/', por eso está "escapado")  
 var songLink = links[click_numero].split("\/");

### html - añadir varias fuentes en una etiqueta "audio"
Cómo añadir varias fuentes a la misma etiqueta, de forma que pueda sonar si falta el primer origen:
`<audio  id="sonido" width="" height="" controls preload="" autoplay>  

        **<source src=**"file:///storage/sdcard1/music/BrotesDeOlivo/ambiente.mp3" type="audio/mpeg">  

        <source src="res/ambiente.mp3" type="audio/mpeg">  

        <source src="https://dl.dropbox.com/s/ypqmvs7fdzqqsc0/ambiente.mp3" type="audio/mpeg">  

</audio>`

### JS - Cómo averiguar el tipo de variable
http://www.etnassoft.com/2011/08/16/como-obtener-el-tipo-de-datos-preciso-de-una-variable-en-javascript/
