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
* **Casual Cluster:** introducida por primera vez en la versión 3.1 de Neo4j, su principal objetivo es dotar de una mayor escalabilidad a la base de datos y una mayor eficiencia de las operaciones de lectura mediante la deslocalización de los nodos.

### High Available Cluster

En la arquitectura High Available Cluster, un clúster está compuesto de una instancia principal (máster) y cero o más instancias secundarias (slave).
* Todas las instancias, tanto la principal como las secundarias, tienen una copia completa de toda la base de datos creada con Neo4j.
* Todas las instancias se comunican constantemente con el resto para coordinarse y conocer su estado.
* Las instancias secundarias se comunican con la principal para obtener actualizaciones de los datos.
* Las lecturas se pueden hacer sobre cualquier instancia, garantizando la accesibilidad (disponibilidad).
<p align="center">
<img width="470" height="400" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/HAC.png">
</p>

### Casual Clúster

En la arquitectura Casual Clúster existen dos tipos de componentes:
*  Core Servers: su principal cometido es el de salvaguardar los datos, siguiendo el protocolo Raft. De esta forma, la escritura de datos recibida por parte de una aplicación cliente se propaga desde un Core Server al resto, y se considera exitosa si, al menos, la mitad más uno de los Core Servers la ha efectuado con éxito.
* Read replicas: el cometido de estas réplicas es el de escalar la carga de trabajo de las operaciones de lectura. Contienen réplicas de los datos almacenados en los Core Servers, y pueden recibir peticiones de lectura por parte de los clientes. Cada determinado tiempo (usualmente, milisegundos), lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos.
<p align="center">
<img width="470" height="400" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/CC.png">
</p>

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

## Operaciones

* **CREATE:** permite crear nuevos nodos. Además de relaciones entre nodos.
<p align="center">
<img width="800" height="225" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/CREATE.png">
</p>

* **MATCH:** permite hacer consultas con condiciones sobre los datos de los nodos y sus relaciones. Al igual que en el SELECT de SQL, la operación MATCH en Cypher tiene una cláusula WHERE para expresar condiciones.
<p align="center">
<img width="800" height="185" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/MATCH.png">
</p>

### Otros
* **IN:** similar a SQL, retorna aquellos nodos cuyo valor en la propiedad esté entre un conjunto de valores dados.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/IN.png">
</p>

* **STARTS/ENDS WITH:** comprueba si el string comienza o termina por una secuencia de caracteres.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/STARTS%20WITH.png">
</p>

* **CONTAINS:** comprueba si el string contiene una cadena concreta de caracteres.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/CONTAINS.png">
</p>

* **ORDER BY:** ordena de forma ascendente (ASC) o descendente (DESC) los resultados.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/ORDER%20BY.png">
</p>

* **LIMIT:** limita el número de nodos retornados.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/LIMIT.png">
</p>

* **DISTINCT:** si un resultado se repite, sólo lo devuelve una vez.
<p align="center">
<img width="800" height="50" src="https://raw.githubusercontent.com/PlataformasWeb-P-AA2021/consulta1bim-JoanMBQ/main/img/DISTINCT.png">
</p>

Y al igual que SLQ, Cypher también ofrece operaciones de agregación como count, max, sum, avg, etc.

### SET
El operador SET puede utilizarse para añadir nuevas propiedades a un nodo.

### REMOVE
El operador REMOVE puede usarse, al igual que el operador SET, para eliminar propiedades.
También puede usarse para eliminar etiquetas de un nodo.

### DELETE
El operador DELETE puede usarse para eliminar nodos. Para eliminar un nodo, es necesario eliminar antes sus relaciones.

### CONSTRAINTS

Cypher permite definir constraints:

* **De unicidad:** los valores de una propiedad o de un conjunto de ellas no pueden repetirse en nodos que compartan una etiqueta. En el ejemplo siguiente, la propiedad “nif” en personas sea única.
* **De existencia:** obliga a que la propiedad exista en todos los nodos con la misma etiqueta.
* **De clave (Node Key):** obliga a que una propiedad o un conjunto de estas existan y sean únicas.
Concepto similar al de Primary Key en el modelo relacional.

### Índices

Cypher puede ser utilizado para definir índices que agilicen las consultas:
* **Simples:** sólo una propiedad es parte del índice.
* **Compuesto:** varias propiedades forman parte del índice.

## Conclusiones
1. Neo4j me parece una herramienta muy interesante, útil y fácil de utilizar. Ya que muchos de los conceptos dados no son nada complejos como lo es SQL y las teorías de grafos.
2. Esta herramienta viene a ser muy útil para las empresas grandes. Ya que gracias a su fácil visualización de datos, pueden obtener información importantes de una base de datos para crear un análisis de impacto o recomendaciones a usuarios de una red social en tiempo real.