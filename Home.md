Welcome to the bolsaMadridScraper wiki!

## Contexto
Este proyecto ha sido realizado en el contexto de la práctica 1 de las asignatura "Tipología y Ciclo de Vida de los Datos" en el Máster de Ciencia de datos de la UOC.

## Contenido del dataset
Se dispone del listado de empresas cotizadas de la bolsa de Madrid, aportando detalles generales sobre ellas (sector, índice al que pertenecen, etc.) y el detalle de cotización diaria con varias métricas relevantes (valor de cierre, volumen, valor medio, etc.). El conjunto de datos se compone de dos tablas (empresas y cotizaciones_diarias) en las que el elemento común es el ISIN (https://www.cnmv.es/portal/ANCV/CodigoISIN.aspx), un identificador unívoco de los valores mobiliarios a nivel internacional, a través del cual se pueden relacionar los datos de ambas tablas.

Tabla [**empresas**](https://github.com/dlopezherr/bolsaMadridScraper/wiki/data_scraped---corporation.csv).

Tabla [**cotizaciones_diarias**](https://github.com/dlopezherr/bolsaMadridScraper/wiki/data_scraped-martket_price.csv).

## Scraper
**bolsaMadridScraper** permite obtener información detallada sobre las empresas que cotizan en la bolsa de Madrid y sus valores de cotización diarios. 
Véase [main.py](https://github.com/dlopezherr/bolsaMadridScraper/wiki/src---main.py) y [webparser.py](https://github.com/dlopezherr/bolsaMadridScraper/wiki/src---webparser.py).

### Dependencias y requerimientos previos.
* Se debe tener instalado Google Chrome y añadido al path
* [Driver](https://chromedriver.chromium.org/downloads) de Google Chrome en el directorio ../res/chromedriver 

## Agradecimientos
* En primer lugar, se agradece a Bolsa de Madrid la puesta a disposición al público general de información de máxima calidad y actualizada diariamente. El objeto de este proyecto ha cubierto una mínima parte de todos los datos que podrían recopilarse de forma periódica para obtener un conocimiento profundo sobre las empresas cotizadas de la bolsa de Madrid, ya que adicionalmente se dispone en el sitio web de
información relativa a dividendos, ampliaciones de capital, ofertas públicas de venta y suscripción y splits, entre muchos otros aspectos. 

* Sitio web: https://developer.ibm.com/articles/au-threadingpython/ . En el apartado "Listing 4.Multiple queues data mining websites" hay un ejemplo de múltiples worker threads empleando dos colas con un objeto que hereda de Thead. En nuestro diseño se optó por una solución de
corte similar para paralelizar el proceso, haciendo que la clase que extrae la información herede de Thread, reciba los trabajos de una cola y devuelva la tabla extraída a través de una segunda cola. No obstante, hay diferencias sustanciales de funcionamiento, como el envío de señales de salida a las tareas trabajadora, o el procesado por parte de main (escritura de resultados en fichero) de cada elemento de la cola inmediatamente después de su recepción (no se espera a que se completen todos los trabajos).

* Sitio web: https://www.youtube.com/watch?v=Xjv1sY630Uc&list=PLzMcBGfZo4-n40rB1XaJ0ak1bemvlqumQ . Video-curso de Selenium, donde se explican sus funcionalidades más destacadas de manera clara y detallada. Nos ha resultado muy ilustrativo para el diseño de la solución y la implementación de algunas de las funcionalidades.


## Autores
[Autores del proyecto.](https://github.com/dlopezherr/bolsaMadridScraper/wiki/Autores)