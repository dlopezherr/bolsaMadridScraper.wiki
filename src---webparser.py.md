## Contenido.

1. Clase ```Task```: Clase contenedor para representar las tareas de descarga de una tabla html desde una página web. Contiene:
   * la URL de la página, y
   * un iterable con un conjunto de valores que se desean añadir a cada fila de la tabla.

2. Clase ```WebParserThread```: Clase heredera de ```Thread``` que posibilita la extracción de una tabla html a partir de la URL de una página web. Funcionamiento:
   * Por una cola de entrada recibe un objeto ```Task```.
   * Si se ha configurado, rellena y envía un formulario.
   * Espera la respuesta extrae el contenido de la tabla html a una lista de listas. 
      * En caso de error se activa el mecanismo de reenvio de la petición hasta un número máximo de intentos, con tiempos de espera exponenciales entre dos peticiones consecutivas. 
      * Si se agotan todos los intentos se envía el error por la cola de salida.
   * Devuelve el resultado/error por la cola de salida.
   * Se señaliza en la cola de entrada que el trabajo se ha finalizado, y se toma un nuevo trabajo de la cola, hasta encontrar la señal de salida ```None```.

