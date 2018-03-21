## Tour por piratepad y por github ¿para qué los usamos?

* Piratepad (http://piratepad.net/) es una herramienta para compartir texto en directo y documentar.
* Github (https://github.com) es una herramienta para documentar y hacer seguimiento del código de un proyecto.

## Datos: indicadores de Udalmap. 
Puedes acceder a ellos en https://github.com/BilbaoDataLab/udalmap-r-maps/tree/master/data

Usaremos los siguientes datos:

+ M.1.1.1 Generación de residuos urbanos por habitante y año (kg./hab./año). CSV: https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-M.1.1.1.csv 
+ E.4.1.1 PIB municipal per cápita (€). CSV: https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-E.4.1.1.csv
+ S.1.1.1 Población total (habitantes). CSV:  https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-S.1.1.1.csv

## A. Gráficos con hoja de cálculo

Para este taller vamos a usar Google Spreadsheets por comodidad y ya que no requiere instalación, pero las mismas o parecidas funcionalidades están disponibles en software libre como Libre Office.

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

+ Gráficos iniciales: (Jugar con “Explore”)
+ Barras: comparar valores de un año.
+ Histograma: distribución de los valores de un año.
+ Gráficos de líneas: Evolución en el tiempo. 
+ Relaciones entre variables: diagramas de dispersión

Pero antes de seguir ¿qué estamos preguntando a los datos? ¿qué intuiciones queremos corroborar (hipótesis en lenguaje más académico)? ¿existe relación entre variables diferentes (correlation is not causation)? ¿los valores de una año “predicen” los de otro? ¿Mejor trabajar con % en vez de con totales para poder mirar cambios relativos?
¿Dividir por población del municipio?

**Visualizar la cantidad de basura por habitante y año en los municipios de más de 10.000 habitantes**
¿Generan más o menos basura los municipio más gandes?

1. Añadir en la pestaña donde está los datos de los residuos (M.1.1.1) una columna con los datos de población del año 2009. Basta con copiar y pegar.
2. Añadir una columna para hacer la variable "mayor de 10.000". El código de cada celda debe ser `=if(I2>10000,TRUE,FALSE)`. Esto nos crea unas celdas que indican si el municipio tiene  más que 10.000 habitantes  `TRUE` o menos `FALSE`. Nos permitirá filtrar por ese valor.
3. Desde la pestaña con los datos ir a "Data - Pivot table"
4. Se genera una tabla dinámica en otra pestaña. Meter en las filas la variable "name" (el nombre de los municipios) y en el valor (value) la variable que se desee. Elegimos "año 2009".
5. Lo que consiguemos con esto es tener en una columna los nombres de los municipos y en la otra el valor de los residuos del año 2009. Pero ¿es esto lo mismo que teníamos antes? Sí, pero ahora llega lo interesante.
6. Añadimos en el filtro (filter) que queremos filtrar los datos por la columna "mayor de 10.000" y seleccionamos `TRUE`. Ahora la tabla de la base de datos solo incluye los pueblos con más de 10.000 habitantes.
7. Hacer histograma para comparar con histograma de pueblos de menos de 10.000 habitantes.

### 4. Publicar
Exportar imagen o insertar gráfico.

## B. Mapas (Carto)
Intro a mapas. Capas y elementos de los mapas digitales. (pdf)

Visualizando basura por habitante en un mapa.

1. Crea un usuario en [Carto.com](https://carto.com)
2. Añade bases de datos:
 + M.1.1.1 
 + Mapa de contornos de términos municipales https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/data/udalerriak_wgs84_cleaned-names.geojson ([el archivo también puedes descargarlo de aquí](https://numeroteca.carto.com/tables/udalerriak_wgs84/public). Este archivo es un modificado de http://euskalgeo.net/es/node/138 en el que se han dejado solamente los municipios y se han modificado sus nombres para que coincidan con los de las tablas de udalmap. 
3. Crea un mapa
4. Añade la capa de municipios.
5. Sitútate en la capa `udalerriak_wgs84_cleaned-names` y ve a "analysys". Selecciona "join columns from 2nd layer". Esto te permitirá hacer un "Join2 entre dos bases de datos seleccionando sus datos comunes, que son sus nombres. Selecciona las columnas `iz_oficial` y `name`. Añade a la base de datos de los contornos los valores las columnas con datos de residuos por municipio y también una variable con el nombre.
6. Da estilo a la capa municipio por alguna de las variables de residuos de un año (pestaña "style"). Ojo, esto no te funcionará porque al importar M.1.1.1 no ha reconocido las variables como "number" sino como "string". Tienes que ir al modo bases de datos de Carto y editar la tabla para poder cambiar su tipo de dato en cada columna, de `string` a `number` (no te permite hacerlo desde dentro del mapa). Una vez modificado dale a aplicar de nuevo el "analysis" puldsando "play".
7. Añade widget por ese año para añadir histograma de los valores de residuos al mapa.
8. Publica el mapa par poder compartirlo.