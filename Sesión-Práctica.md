Tour por piratepad y por github.
Datos: indicadores de Udalmap. https://github.com/BilbaoDataLab/udalmap-r-maps/tree/master/out/csv 

Usaremos los siguientes datos:

+ M.1.1.1 Generación de residuos urbanos por habitante y año (kg./hab./año). CSV: https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-M.1.1.1.csv 
+ E.4.1.1 PIB municipal per cápita (€). CSV: https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-E.4.1.1.csv
+ S.1.1.1 Población total (habitantes). CSV:  https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-S.1.1.1.csv

## A. Gráficos con hoja de cálculo
Para el taller usaremos Google Spreadsheets pero cualquier procesador de hojas de cálculo (Libre Office, Gnumeric, Excel) tendrá las mismas funciones.

### 1. Preparar los datos

Importar los datos.
Ojo: indicar el delimitador para tsv y csv.
Google spreadsheets lo hace solo, pero otros programas te preguntan qué quieres hacer.

Vamos a trabajar en [esta hoja de cálculo](https://docs.google.com/spreadsheets/d/1sTocfWE69kxpIp9fF75qtljCAeOUN7Cxsti2uakW3s4/edit#gid=246977890) donde hemos recopilado los tres indicadores en diferentes pestañas

### 2. Tanteos estadísticos: va de números

Primeros tanteos: media, mediana, rangos.
Colorear celdas

### 3. Análisis visual

Gráficos iniciales: (Jugar con “Explore”)
Barras: comparar valores de un año.
Histograma: distribución de los valores de un año.
Gráficos de líneas: Evolución en el tiempo. 
Relaciones entre variables: diagramas de dispersión

Pero antes de seguir ¿qué estamos preguntando a los datos? ¿qué intuiciones queremos corroborar (hipótesis en lenguaje más académico)? ¿existe relación entre variables diferentes (correlation is not causation)? ¿los valores de una año “predicen” los de otro? ¿Mejor trabajar con % en vez de con totales para poder mirar cambios relativos?
¿Dividir por población del municipio?

### 4. Publicar
Exportar imagen o insertar gráfico.

## B. Mapas (Carto)
Intro a mapas. Capas y elementos de los mapas digitales. (pdf)

Visualizando basura por habitante en un mapa.

1. Crea un usuario en [Carto.com](https://carto.com)
2. Añade bases de datos:
 + S.1.1.1 
 + Mapa de contornos de términos municipales https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/data/udalerriak_wgs84_cleaned-names.geojson ([el archivo también puedes descargarlo de aquí](https://numeroteca.carto.com/tables/udalerriak_wgs84/public). Este archivo es un modificado de http://euskalgeo.net/es/node/138 en el que se han dejado solamente los municipios y se han modificado sus nombres para que coincidan con los de las tablas de udalmap. 
3. Crea un mapa
4. Añade la capa de municipios.
5. Sitútate en la capa `udalerriak_wgs84_cleaned-names` y ve a "analysys.2 Selecciona "join columns from 2nd layer". Esto te permitirá hacer un "Join2 entre dos bases de datos seleccionando sus datos comunes, que son sus nombres. Selecciona las columnas `iz_oficial` y `name`. Añade a la base de datos de los contornos los valores las columnas con datos de residuos por municipio.
6. Da estilo a la capa municipio por alguna de las variables de residuos de un año (pestaña "style").
7. Añade widget por ese año para añadir histograma al mapa.
8. Publica el mapa