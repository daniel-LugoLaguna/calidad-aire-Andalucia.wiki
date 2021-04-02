# # Web Scraping - Informes Calidad del aire en Andalucía

## 1. Contexto

De acuerdo a la Organización Mundial de la Salud, la contaminación del aire es un importante factor de riesgo para la salud. La salud cardiovascular y respiratoria de la población, tanto a corto como a largo plazo, mejora con niveles más bajos de contaminación del aire. **[1]**

Además de lo problemas de salud anteriormente mencionados, la contaminación atmosférica también está estrechamente relacionada con el cambio climático, ya que parte de un mismo problema inicial: el modelo energético actual y el incremento en las emisiones de CO2. A esto se suma la emisión de otras partículas contaminantes como óxidos de nitrógeno (NO y NO₂), los óxidos de azufre (SO₂ y SO₃) o las partículas en suspensión. **[2]** Desde diferentes organismos internacionales así como los gobiernos nacionales se está trabajando en el control y reducción de estas emisiones por graves afectos que acarrean. 

Un paso fundamental en este aspecto, es disponer de información amplia y veraz sobre los valores de contaminantes en distintos lugares y momentos del tiempo. Esto permite establecer líneas de actuación dentro de una estrategia unificada para la toma de acciones preventivas y correctivas. Así mismo permite la construcción de modelos de predicción, técnicas de data mining y otros análisis más profundos sobre el dato. Los gobiernos cada vez son más conscientes de ésto y ponen a disposición del ciudadano estos datos a través de recursos web. Sin embargo, en muchas ocasiones esta información no se presenta de forma amigable para el análisis, sino que se presentan como datos embebidos en web, dificultando su extracción, como es el caso de los informes diarios de calidad del aire, proporcionados por la Junta de Andalucía. **[3]**

## 2. Título del Dataset

Como nombre provisional del dataset se ha seleccionado: _**Evolución histórica de la calidad del aire en Andalucía (2010 - 2020)**_

## 3. Descripción del Dataset

El objetivo de este proyecto es, mediante técnicas de Web Scraping, obtener la información requerida de calidad del aire para un período determinado de tiempo y para todas las provincias de Andalucía. De forma que pueda ser utilizado en análisis posteriores sobre la evolución temporal y geográfica de la calidad atmosférica. Cada registro del dataset muestra por tanto la medición de una estación meteorológica situada en una ubicación específica y en un momento del tiempo (fecha y hora). Las mediciones consisten en la concentración de diversos contaminantes en el aire (CO, NO2, O3, PART, SO2, SH2), expresados en microgramos/metrocubico(ug/m3).

Con el código desarrollado, es posible obtener información de calidad del aire desde que existen registros en los informes publicados por la Junta de Andalucía. Sin embargo, dado que esto produciría un fichero muy extenso, de forma provisional se ha optado por proporcionar un dataset con los registros existentes para los años 2010 - 2020 y todas las provincias andaluzas.

## 5. Contenido del Dataset

Como se ha comentado anteriormente, el dataset contiene los datos de evolución histórica de contaminación atmosférica para los años 2010-2020 en las distintas provincias Andaluzas. La estructura de campos del dataset se describe a continuación:

1. **index**: índice del registro medido para una ubicación, estación y día.

2. **Provincia**: Provincia donde se ha realizado la medición.

3. **Municipio**: Municipio donde se ha realizado la medición.

4. **Dirección**: Localización donde se sitúa la estación meteorológica de medición.

5. **Estación**: Designación/nombre de la estación meteorológica de medición.

6. **FECHA-HORA**: fecha y hora a la que se realizó la medición de calidad atmosférica.

7. **CO**: Concentración de CO en el aire medida en microgramos/metrocubico(ug/m3).

8. **NO2**: Concentración de NO2 en el aire medida en microgramos/metrocubico(ug/m3).

9. **O3**: Concentración de O3 en el aire medida en microgramos/metrocubico(ug/m3).

10. **PART**: Concentración de partículas en suspensión presentes en el aire, medida en microgramos/metrocubico(ug/m3).

11. **SO2**: Concentración de SO2 en el aire medida en microgramos/metrocubico(ug/m3).

12. **SH2**: Concentración de SH2 en el aire medida en microgramos/metrocubico(ug/m3).

## 9. Código

El código desarrollado en python para obtener el dataset presentado en este proyecto se encuentra en el presente repositorio github, en el siguiente [enlace](https://github.com/daniel-LugoLaguna/calidad-aire-Andalucia/blob/main/PRAC1_dlugol_pmoraga.ipynb)

## 10. Dataset

Se ha subido al presente repositorio una muestra provisional del dataset final, con datos para el día 15/03/2021 y la provincia de Sevilla.

## Fuentes:

1. Calidad del aire ambiente (exterior) y salud https://www.who.int/es/news-room/fact-sheets/detail/ambient-(outdoor)-air-quality-and-health (último acceso: 1 de Abril, 2021).

2. Relación entre el cambio climático y la contaminación del aire https://www.sostenibilidad.com/cambio-climatico/relacion-cambio-climatico-contaminacion-del-aire/ (último acceso: 1 de Abril, 2021).

3. Informes diarios de calidad del aire :: Consejería de Medio Ambiente y Ordenación del Territorio :: Junta de Andalucía http://www.juntadeandalucia.es/medioambiente/site/portalweb/menuitem.7e1cf46ddf59bb227a9ebe205510e1ca/?vgnextoid=7e612e07c3dc4010VgnVCM1000000624e50aRCRD&vgnextchannel=910f230af77e4310VgnVCM1000001325e50aRCRD (último acceso: 1 de Abril, 2021).