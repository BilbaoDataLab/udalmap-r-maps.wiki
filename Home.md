Esta página es la guía del taller de introducción al análisis y visualización de datos basado en los datos de Udalmap para el taller de la UPV en abril 2017.

Para saber más sobre el taller inicial sobre los datos de Udalmaps de diciembre 2016 consulta: http://bilbaodatalab.wikitoki.org/2016/12/05/puesta-en-marcha-en-r-y-mapas-con-datos-de-udalmap/

# Cronología del taller

A. Teoría
1. Introducción a la disciplina del Análisis de Datos (10 min) https://github.com/BilbaoDataLab/udalmap-r-maps/raw/master/presentaciones/170426_intro-analisis-visiualizacion-datos_UPV.pdf
2. Workflow de un proyecto de Analizar datos (10 min) https://rpubs.com/haxier/workflow-datos
3. Demo de un workflow completo utilizando R con los datos de Udalmap (10 min) http://rpubs.com/haxier/demo-udalmap-r 

B. Práctica

4.  Gráficos con hoja de cálculo (Google Spreadsheets)
5.  Mapas (Carto)

# Otros datos 

"Chuleta" de indicadores de Udalmap https://github.com/BilbaoDataLab/udalmap-r-maps/wiki/Indicadores-Udalmap

Información sobre datos udalmap http://www.eustat.eus/about/datos/acerca_udalmap_c.pdf 

# Sesión Práctica
Tour por piratepad y por github.
Datos: indicadores de Udalmap. https://github.com/BilbaoDataLab/udalmap-r-maps/tree/master/out/csv 

Usaremos los siguientes datos:

+ M.1.1.1 Generación de residuos urbanos por habitante y año (kg./hab./año) https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-M.1.1.1.csv
+ E.4.1.1 PIB municipal per cápita (€) https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-E.4.1.1.csv 
+ S.1.1.1 Población total (habitantes) https://github.com/BilbaoDataLab/udalmap-r-maps/blob/master/out/csv/es-S.1.1.1.csv [(hoja de cálculo)](https://docs.google.com/spreadsheets/d/1bUdiC_BxpB8QwXIBHe2MYUbWdcEqZSjIkZZqvEL6rvg/edit?usp=sharing)

## A Gráficos con hoja de cálculo
Para el taller usaremos Google Spreadsheets pero cualquier procesador de hojas de cálculo (Libre Office, Gnumeric, Excel) tendrá las mismas funciones.

### 1. Preparar los datos

Importar los datos.
Ojo: indicar el delimitador para tsv y csv.
Google spreadsheets lo hace solo, pero otros programas te preguntan qué quieres hacer.

Vamos a trabajar en esta hoja de cálculo https://docs.google.com/spreadsheets/d/1oFTS1yYL20BoyASmnf_R3oVw-x5FlKIRZwROGHVyR24/edit?usp=sharing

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

## B Mapas (Carto)
Intro a mapas. Capas y elementos de los mapas digitales. (pdf)

Visualizando basura por habitante en un mapa.

1. Crea un usuario en [Carto.com](https://carto.com)
2. Añade bases de datos:
 + S.1.1.1 
 + Mapa de contornos de términos municipales: https://numeroteca.carto.com/tables/udalerriak_wgs84/public Este archivo es un modificado de http://euskalgeo.net/es/node/138 en el que se han dejado solamente los municipios y se han modificado sus nombres para que coincidan con los de las tablas de udalmap. 
3. Crea un mapa
4. Añade la capa de municipios.
5. Join entre municipios y S.1.1.1 con las columnas `iz_oficial` y `name`. Añade las columnas con datos de residuos
6. Da estilo a la capa municipio por alguno de los años
7. Añade widget por ese año para añadir histograma al mapa


