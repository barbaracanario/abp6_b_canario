# ABP6 BOOKLIST SPA - gestor de libros interactiva Vue.js 
Bárbara Canario Lorca

## Paso a paso

Como primera parte del proyecto se coloca en la terminal npm create vue@latest para crear las dependencias de vue.

+ .vscode
+ public
+ src :
    + assets
    + component
    + router
    + stores
    + views

Luego se instala la carpeta node_modules.

Se crea una pagina para enlistar una serie de libros utilizando las directivas v-model para los formularios y v-if para iterar entre los libros.

Capturamos eventos para que el administrador pueda agregar o eliminar libros y poder ver sus detalles.

Se crearon rutas como las de home, login, books con el objetivo de crear una página SPA.


Listado de libros:

![Listado de libros](image.png)


Vista de administrador:

![login admin](image-1.png)

Agregar o eliminar libros, administrador:

![Vista administrador de libros vue](image-2.png)