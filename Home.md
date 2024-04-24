Welcome to the tl1-tp4-2024-patojeder wiki!

Una wiki es una colección de páginas web que permite a los usuarios colaborar y editar contenido de forma colectiva y sencilla. Se utiliza principalmente para la creación y gestión de documentación, ya sea para proyectos de software, manuales, libros, enciclopedias, y más. Las wikis permiten a los usuarios crear, modificar y organizar el contenido de manera colaborativa a través de la web.

7) 
Diferencias entre memoria estática y dinámica: La memoria estática es una memoria que se asigna en tiempo de compilación mientras que la memoria dinámica se asigna en tiempo de ejecución, es decir, que la primera ocupara un tamaño fijo, mientras que la segunda, será solicitada por el usuario según las necesidades del momento.
## Características de la memoria estática
* Asignación en tiempo de compilación.
* Almacenamiento fijo.
* Los datos se ubican en el stack (pila).
* La memoria se libera al finalizar el programa.
* No necesita punteros

## Características de la memoria dinámica
* Asignación en tiempo de ejecución.
* El almacenamiento es variable (según lo solicitado).
* Los datos van a parar al heap.
* La memoria debe ser liberada manualmente y con carácter obligatorio mediante la función free().
* es fundamental el uso de punteros para su implementacion.


## ¿Cuándo debo utilizar cada una?

* Memoria Estática: Cuando el tamaño de la estructura de datos es conocido y fijo, o cuando los datos necesitan retener su valor entre llamadas de * función.
* Memoria Dinámica: Cuando el tamaño de la estructura de datos no es conocido de antemano, o cuando se necesita una cantidad significativa de memoria y el tamaño no puede ser predefinido.