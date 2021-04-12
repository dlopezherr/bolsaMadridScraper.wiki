# Dependencias y requerimientos previos
* Librerías:
* Se debe tener instalado Google Chrome y añadido al path el driver de Google Chrome en el directorio _../res/chromedriver_


# Salida
La solución genera 3 ficheros de salida:
* Script std out.txt
* corporation.csv
* market_price.csv
A continuación, se describe el contenido de cada uno de ellos.
## Script std out.txt
Informa del número de registros a analizar en base al número de empresas identificadas en la tabla principal. Si se identifican errores (por ejemplo, por _timeout_), también se detallan.
## corporation.csv
Ofrece la información general sobre las empresas identificadas en un fichero _CSV_ delimitado por "," sin cabeceras, presentando los siguientes campos (en el orden indicado): "isin", "nombre", "sector - subsector", "mercado", "indices"
## market_price.csv
Ofrece la información detallada sobre los valores de cotización en un fichero _CSV_ delimitado por "," sin cabeceras, presentando los siguientes campos (en el orden indicado): "isin", "fecha", "valor_cierre", "valor_referencia", "volumen_titulos_negociados", "efectivo_titulos_negociados", "valor_ultimo", "valor_maximo", "valor_minimo", "valor_medio" 
# Documentación
El documento "TCVD_Practica1" ofrece documentación detallada sobre la solución: contexto, decripción del conjunto de datos, representación gráfica, contenido, agradecimientos, inspiración y licencia.