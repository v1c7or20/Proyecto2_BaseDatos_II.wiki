Para la construccion del indice invertido se creo una clase que controle la funcionalidad basica del indice invertido. Se usa dos formas de contruir una que certera con el resultado que entrega y otra que no es totalmente certera.

**1. Sin manejo de memoria:**

* Esta funcion genera el indice todo en memoria principal, ya que no usa block sort. 
* Primero se obtiene los datos y por cada uno se retira las palabras que se acumulan y almancenan.
* Luego se genera diccionarios por cada uno de las palabras despues de realizar el filtrado de tokens y la reduccion de palabras.
* Finalmente se escribe cada uno de los diccionarios de palabras

**2. Manejo de memoria:**

* Esta trabaja con cada uno de los json guardando inmediatamente las palabras en disco, de esta manera solo se trabajan con un grupo de datos pequeño a la vez.
* Los datos luego son agrupados gracias a la funcion block_sort_based_index la cual lee cada uno de los indices por texto
* El problema pricipal es que la funcion de agrupacion se genero una version la cual no conocia como detener el algorimo si se usa de manera recursiva para ordenar todos los datos. Se discutira mas de esto en las posibles mejoras