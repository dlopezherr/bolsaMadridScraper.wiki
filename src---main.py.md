## Contenido.
Punto de entrada del script.

## Configuración.
Modificando las siguientes constantes se pueden configurar distintos comportamientos:

* DRIVER_PATH: ubicación del driver de Google Chrome.
* CORPORATIONS_FILE_PATH: fichero de salida para la **tabla empresas**.
* MARKET_PRICES_FILE_PATH: fichero de salida para la tabla **cotizaciones_diarias**.
* TIME_DELTA_MONTHS: numero de meses que se desea consultar.
* NUM_OF_THREADS: número de tareas concurrentes de consulta a crear.
* BASE_TIMEOUT: Máximo tiempo de espera inicial para la recepción de un recurso. El tiempo de espera de la n-ésima petición se calcula como el producto del tiempo de espera inicial por dos elevado a n.
* NUM_OF_TRIALS: Número máximo de intentos de recuperar el recurso. En caso agotar el número máximo de intentos, se indica al usuario el error por la salida estándar.
