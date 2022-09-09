# Recomendación de secuencias de aprendizaje
Este repositorio permite la replicación de los procesos llevados, para la recomendación de secuencias de aprendizaje basado en recursos educativos abiertos.
## Transformación RDF y reconciliación
Para este proceso se trabajó con la herramienta **OpenRefine 2.6** y la extensión **RDF-Refine**, junto con el conjunto de datos **NewData** disponibles en este repositorio.
Dentro de OpenRefine:
1. Es necesario configurar el esqueleto RDF mediante el siguiente [Modelo de datos](https://drive.google.com/file/d/1AeU00rLsaoMoATmyyuOw_o1cBUDPWnA8/view?usp=sharing)
2. Agregar un servicio de Reconciliación basado en SPARQL con la ayuda de la extensión RDF-Refine.
3. Con el servicio creado, se crea una nueva columna basada en la columnada de palabras claves y se inicia la reconciliación.
4. Terminado el punto 3, se configura nuevamente el esqueleto RDF con los datos reconciliados.
5. Finalmente se exportan los datos como RDF/XML o Turtle.
## Enriquecimiento de datos
Este proceso consiste en identificar entidades dentro de los resúmenes de cada recurso y a partir de estas entidades extraer más información de la DBPedia y estos datos añadirlos al grafo generado con OpenRefine. Esto se realiza con el objetivo de contar con una data más robusta y mejorar la recomendación. Para implementar este proceso es necesario:
1. Contar una API_key de [TextRazor](https://www.textrazor.com/)
2. Mediante el [Script:Enrriquecimiento_de_los_datos](https://github.com/JonathanYaguana/Tesis/blob/main/Enriquecimiento%20de%20los%20datos%20TextRazor%20Consultas%20SPARQL.ipynb) analizar los datos **NewData** y obtener las entidades
3. Con la entidades identificadas, el mismo script permite extraer los **dct:subject** y **skos:broader** de la DBPedia, esto por cada entidad.
4. Y finalmente generar nuevos datos RDF que serán añadidos a los datos RDF generados anteriormente.
## Asignación de nivel de conocimiento
Como parte del enriquecimiento de los datos, otro proceso a llevar es añadir un nivel de conocimiento a cada recurso. Para lograr esto se utilizó la Taxonomía Bloom como propuesta base para la asignación de un nivel de comprensión. Este proceso se lo lleva a cabo usando el [Script:Asignación_de_nivel](https://github.com/JonathanYaguana/Tesis/blob/main/Asignaci%C3%B3n%20de%20Nivel%20de%20Conocimiento.ipynb).
Mismo que permite analizar los resúmenes de cada recurso para obtener los verbos que serán comparados con una lista de [Verbos_de_Bloom](https://github.com/JonathanYaguana/Tesis/blob/main/datos/VBloom.csv) y a partir de esto asignar un nivel a cada recurso.
Con los niveles asignados, el script también permite generar nuevos datos RDF, que deberán se añadidos al grafo principal
## Implementación del método de recomendación
Para esté proceso es necesario tener nuestros datos RDF almacenados en un triplestore, para lo cual [GraphDB Free](https://graphdb.ontotext.com/) es con el cual se trabajó. Esta herramienta además de permitir el almacenamiento de los datos RDF, proporciona la función **Simirarity** para la creación de índices de similitud basado en texto y basado en predicción.
El [Script: Índices de Recomendación](https://github.com/JonathanYaguana/Tesis/blob/main/GRAPHDB.ipynb) implementa estos dos tipos de índices que permiten realizar la recomendación de secuencias de aprendizaje(los datos RDF generados en los procesos anteriores).