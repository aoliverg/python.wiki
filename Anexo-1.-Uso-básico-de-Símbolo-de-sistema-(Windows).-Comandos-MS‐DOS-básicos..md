## Introducción

En este anexo presentamos los comandos básicos de MS-DOS que son necesarios conocer si pretendemos ejecutar algún programa o script bajo línea de comandos. Este anexo se puede considerar una guía básica de supervivencia de MS-DOS. El uso de Símbolo de sistema es muy similar al de Terminal de Linux o Mac, pero algunas instrucciones son diferentes.

Empezamos con una pequeña introducción escrita de los comandos básicos y al final del anexo presento un vídeo resumen.

## Ejecutar Símbolo de sistema

Lo que denominamos **Símbolo de sistema** es el programa **cmd**. Para ejecutarlo simplemente lo tenemos que buscar y hacer clic. Recordad que para ejecutar cmd con permisos de administrador es necesario buscarlo, situarse sobre el programa con el ratón y con el botón derecho del ratón seleccionar la opción *Ejecutar como administrador* (o algún mensaje similar dependiendo de la versión de Windows).

## ¿Dónde estoy?
Cuando ejecutes Símbolo de sistema os aparecerá el directorio donde te encuentres en ese momento. Si el usuario se llama antoni aparecerá algo del estilo:

`C:\users\antoni>`

La letra mayúscula seguida de `:` es la unidad y el resto de información el directorio. Recuerda que la estructura de directorios (o carpetas) que tendrá Símbolo de sistema es exactamente la misma que la del ordenador y que si tenéis dudas la podrás ver en el explorador de archivos.

## ¿Cómo me muevo por la estructura de directorios?

Si el ordenador dispone de más de una unidad de disco, para cambiar de unidad simplemente tendremos que escribir la letra correspondiente a la unidad seguida de ":"

`D:`

para ir a la unidad D (si es que el ordenador tiene más de un disco). Para volver a la unidad C escribimos:

`C:`

Para cambiar de directorio utilizaremos la instrucción: 

`cd`

Por ejemplo, para ir al directorio C:\traducciones\ escribiremos

`cd C:\traducciones`

Si queremos ir a un subdirectorio que está por debajo del que nos encontramos actualmeten, solo tendremos que escribir cd y el nombre del directorio. Por ejemplo, si el directorio traducciones tiene un directorio que se llama economia, podremos escribir:

`cd economia`

Si queremos ir al directorio inmediatamente superior al que nos encontramos actualmente, simplemente tendremos que escribir 

`cd..`

(atención,  entre el cd i ..  no es necesario que haya un espacio, pero puede haberlo)

## Saber qué contiene un directorio

Para saber qué hay en un directorio escribiremos: 

`dir`

que nos mostrará los archivos y los subdirectorios.

## Creación de directorios, copia, borrar directorios y archivos

Para crear un nuevo directorio por debajo de nuestra posición actual tenemos que hacer (si queremos que el directorio se llame medicina):

`mkdir medicina`

Si queremos borrar un directorio (que tiene que estar vacío):

`rmdir medicina`

para copiar archivos haremos: 

`copy doc1.txt copia.txt`

(donde el archivo doc1.txt se copia al archivo copia.txt)

Para borrar un archivo (por ejemplo copia.txt) haremos: 

`del copia.txt`

## Comodines

En MS-DOS se pueden utilizar los siguientes comodines:

* \* (asterisco): que significa todo (uno o más caracteres)
* ? (interrogante): que significa cualquier caracter

Por ejemplo:

`del *.*`

o

`del *`

borra todo el contenido del directorio actual.

Si escribimos:

`copy doc?.txt C:\traduccions\medicina`

se copiarán todos los archivos que empiecen por doc y que tengan un carácter más al directorio indicado.

## Estoy harto/harta de escribir tanto

A primera vista podemos pensar que con Símbolo de sistema tendremos que escribir mucho, pero no es así, porque disponemos de dos funciones que nos ayudarán mucho:

* La tecla flecha arriba repite la última instrucción (y si la vamos pulsando irán apareciendo todas las instrucciones anteriores de la misma sesión)
* La tecla tabulador autocompleta, es decir, escribe automáticamente posibles terminaciones de lo que hemes empezado a escribir. Si lo que aparece no es lo que queremos, podemos ir pulsando la tecla e irán apareciendo diferentes opciones.

## No me puedo acordar de tantas instrucciones

Disponemos de muchos tutoriales y ayudas de MS-DOS en Internet y además, en el propio Símbolo de sistema podemos hacer:

`help`

y nos aparecerá toda la ayuda. Si queremos ayuda sobre una instrucción concreta podemos escribir help seguido de la instrucción que queremos consultar:

`help dir`

## Vídeo explicativo

En el siguiente enlace puedes encontrar un vídeo explicativo de las principales instrucciones de MS-DOS: [Instrucciones (muy) básicas de Símbolo de Sistema](https://youtu.be/MhTibwSaU0c)