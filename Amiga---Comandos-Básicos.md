Abrir un terminal:
Tecla Amiga + E desde el Workbench : abre un requester para ejecutar un comando. Teclear CLI y pulsar ENTER

Comandos
***
1. Protect

A veces hemos querido ejecutar algo y no hemos podido porque faltaba marcar un archivo como ejecutable, por ejemplo. El comando Protect nos permite cambiar los permisos (protection bits) de ficheros o directorios.

1> PROTECT SYS:mifichero.txt +rwed

Establece los protections bits r (lectura), w (escritura), e (ejecución) y d (borrado) para el fichero “mifichero.txt” en SYS :

2> PROTECT L:#? e SUB o bien PROTECT L:#? -e 

Quita el bit e (ejecución) protection bit de todos los ficheros en el directorio L:

2. CD

Permite cambiar a un directorio. Por ejemplo :

CD sys:Devs/

cambia al directorio devs de la partición de sistema.

Lo bueno de AmigaDOS es que si se teclea sys:devs y se pulsa ENTER, se consigue lo mismo, sin necesidad de utilizar el comando CD.

3. COPY

Permite copiar un(os) fichero(s) de una carpeta a otra :

copy sys:devs/#?.device to work:

Copiaría todos los archivos del tipo .device a la partición llamada work:

(*) Si se tiene un sustituto del cli como el CSH, en vez de usar el #? como wildcard, puede usarse el asterisco de toda la vida (en Unix y DOS) con lo que el comando siguiente también funcionaría :

copy sys:devs/*.device to work:

4. CLS

Limpia la ventana del intérprete de comandos.

5. CPU

Muestra información de la CPU y permite cambiar ciertos parámetros de la misma. Por ejemplo, el siguiente comando :

CPU cache burst fastrom

Este comando lo tengo en mi startup-sequence. Tal y como está, indica que se activen  todas las caches y el modo burst de las mismas, además de especificar que se copie el contenido de la Kickstart ROM en RAM, porque es más rápida de acceder y redunda en más velocidad del sistema

6. DIR

Lista el contenido del directorio actual o del directorio que se le indique como parámetro. Admite wildcards :

Dir sys:devs/#?.device — Muestra todos los archivos del tipo device en sys:devs/

Dir sys:devs — Muestra el contenido de la carpeta sys:devs/

7. DELETE

Borra uno o más archivos.

*- Borrar todos los archivos de un directorio
   delete #?  all force

8. HELP

Permite obtener ayuda sobre el comando que se indique como parámetro.

9. MAKEDIR

Crea una carpeta (sin icono). Una carpeta lleva icono si existe un fichero con el mismo nombre que la carpeta y extensión .info

Makedir work:MyDrawer –Crearía una carpeta llamada “MyDrawer” en la partición Work:

10. PATH

Si se ejecuta sin parámetros, indica todas las rutas que están en el “path” o carpetas de búsqueda automática. Si tenemos cualquier aplicación en una de las carpetas del path, no es necesario escribir la ruta entera a la misma para ejecturarla puesta que es econtrada.

11. SAY

El comando say Hola ingloriond — reproduce por el altavoz “Hola ingloriond”

12. Lha
      *- Descomprimir un fichero:
         lha e -x prueba.lha
      *- Comprimir todo un directorio con lha
         lha -r a prueba.lha sys/

13. Recuperar chip ram con Blizard

c:Blizkick Speedrom localfirst estressbuf=131072

