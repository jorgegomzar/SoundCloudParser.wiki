Hey, soy nuevo en GitHub y aunque mi conocimiento de programación no es nulo tampoco domino muchos lenguajes de programación.
Quería subir algo a modo de prueba, que fuera sencillo, y como por motivos personales me había visto en la necesidad de crear un programa, ¿qué mejor ocasión que ésta?

El proyecto consta de un único archivo, **parser.c**. Pero en éste se engloban las funciones: listado, contadorArchivos y parseador. A continuación explicaré en detalle el por qué y el para qué de cada una.

### void listado(char list[], char ruta[])

Primero, para cambiar el nombre a una serie de archivos dentro de una carpeta es necesario antes saber cuántos y cómo se llaman dichos archivos. Esta sencilla función hace uso del comando de Windows `dir /b [ruta] > listado.txt`. De esta manera ya tengo en un archivo una lista de los nombres de los ficheros separados por saltos de línea.

### int contadorArchivos(void)

Ahora que ya tengo en un fichero una lista de todos los archivos, solo necesito contar cuántos hay para más adelante ir parseando línea a línea: `while ((ch = fgetc(archivos)) != EOF) if (ch == '\n') cont++;`.

### void parseador(char ruta[], int n_archivos)

Esta función resulta la más "complicada". Por cada línea, guardo en una cadena nueva todos los caracteres hasta que llega al identificador que utiliza Soundcloud seguido de 9 dígitos. Después de guardar hasta el guión bajo, lo borro en la nueva cadena y sigo copiando en dicha cadena los caracteres detrás de los 9 números y el guión, es decir, 10 posiciones hacia adelante de la antigua cadena.
Una vez que ya tengo todo el nombre corregido, cierro la cadena añadiendo un '\0' en su última posición y hago uso de nuevo de un comando interno de Windows `rename [ruta][fichero1] [fichero2]`.


Para finalizar, como ya no necesito el fichero donde tenía un listado con los archivos de la ruta especificada, borro el fichero listado.txt .

_**Disclaimer tardío**_: Obviamente está mal descargar temas de Soundcloud sin el consentimiento de los dueños, no incito a que la gente se sume al carro pero para los que lo hagan y conozcan lo tedioso que es estar media hora corrigiendo nombres esta es una solución.
Personalmente opino que si se cuenta con el dinero suficiente para permitirse comprar canciones esta debería ser la única opción, pero por desgracia el mundo no es justo y la música es uno de los pocos placeres anestésicos al alcance de casi todos.