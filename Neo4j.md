## Introducción a Neo4j

Neo4j es una base de datos NoSQL orientada a grafos. Se compone de dos elementos fundamentales:
* **Nodos:** representan entidades con un concepto de identidad único. Por ejemplo, pueden representar personas en la base de datos.
* **Relaciones:** representan conexiones o interacciones entre los diferentes nodos. Por ejemplo, una relación puede representar una conexión de amistad entre dos personas representadas como nodos.

<p align="center">
<img width="450" height="200" src="https://informatica.blogs.uoc.edu/wp-content/uploads/sites/153/2018/05/Captura-de-pantalla-2018-05-28-a-las-14.31.44.png">
</p>

### Uso habitual

* Logística de los servicios de entrega (planificación de
itinerarios).
* Portal interno para que los empleados de la empresa puedan
explorar los datos de clientes y reservas.
* Análisis de impacto o recomendaciones en tiempo real en base a
los datos.

## Arquitectura

Actualmente existen dos posibles arquitecturas para desplegar una base de datos basada en Neo4j:

* **High Available Cluster:** Es la arquitectura que ofrece desde sus inicios Neo4j, que trata de garantizar al máximo la accesibilidad a los datos aunque varios nodos caigan.
* **Casual Cluster:** introducida por primera vez en la versión 3.1 de Neo4j, su principal objetivo es dotar de una mayor escalabilidad a la base de datos y una mayor eficiencia de las operaciones de lectura mediante la deslocalización de los nodos,

### High Available Cluster

En la arquitectura High Available Cluster, un clúster está compuesto de una instancia principal (máster) y cero o más instancias secundarias (slave).
* Todas las instancias, tanto la principal como las secundarias, tienen una copia completa de toda la base de datos creada con Neo4j.
* Todas las instancias se comunican constantemente con el resto para coordinarse y conocer su estado.
* Las instancias secundarias se comunican con la principal para obtener actualizaciones de los datos.
* Las lecturas se pueden hacer sobre cualquier instancia, garantizando la accesibilidad (disponibilidad).

### Casual Clúster

En la arquitectura Casual Clúster existen dos tipos de componentes:
*  Core Servers: su principal cometido es el de salvaguardar los datos, siguiendo el protocolo Raft. De esta forma, la escritura de datos recibida por parte de una aplicación cliente se propaga desde un Core Server al resto, y se considera exitosa si, al menos, la mitad más uno de los Core Servers la ha efectuado con éxito.
* Read replicas: el cometido de estas réplicas es el de escalar la carga de trabajo de las operaciones de lectura. Contienen réplicas de los datos almacenados en los Core Servers, y pueden recibir peticiones de lectura por parte de los clientes. Cada determinado tiempo (usualmente, milisegundos), lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos.

## Lenguaje de consulta y manipulación de datos: Cypher

Cypher es un lenguaje declarativo, inspirado en SQL. Desarrollado por Neo4j para la creación de bases de datos así como para realizar operaciones de inserción, modificado, borrado y consulta de los datos, todo orientado a la descripción de patrones en grafos.

En Cypher, los tipos de datos se dividen en dos grupos:

### Básicos:

* Booleano: puede tomar como valores verdadero o falso.
* Integer: entero de 64 bits.
* Float: coma flotante de 64 bits.
* String: valor de tipo texto.
* List: lista de elementos ordenados.
* Map: mapa de pares clave/valor.

### De estructura:

* Node: almacena un nodo del grafo con sus propiedades.
* Relationship: almacena una relación del grafo con sus propiedades.
* Path: almacena una ruta en el grafo.

