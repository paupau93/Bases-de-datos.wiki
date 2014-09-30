### **1. Los sistemas de almacenamiento de información**

####1.1. Ficheros

####1.2. Bases de datos

#### 1.2.1 Conceptos

* **Datos**: Información concreta sobre algún concepto o suceso.
   *  **Tipo de Dato**: Naturaleza del campo. Texto, fecha, númerico, etc.
* **Campo o columna**: Identificador para toda una familia de datos. Por ejemplo, el campo "Mail" representa los correos de las personas que hay en la tabla.
* **Registros o filas**: Conjunto de datos referentes al mismo concepto. Nombre, NIF, teléfono, etc de un concepto.

|![](http://www.ite.educacion.es/formacion/materiales/23/cd/modulo_7/imagenes/base2.gif)|
|---------------------------------------------------------------------------------------|

* **Campo clave**: Campo especial que identifica de forma única cada registro.
* **Tabla**: Conjuntos de registros bajo un mismo nombre que representa el conjuntos de todos ellos. 

|![](http://www.aulafacil.com/Access/Imagen/tablaAp.jpg)|
|-------------------------------------------------------|

* **Consulta**: Instrucción para hacer peticiones a una base de datos. Solicitudes para seleccionar todos los registros que satisfagan un conjunto de criterios.

* **Índice**: Almacena los campos clave de una tabla, organizando estos para hacer mas fácil encontrar y ordenar los registros de esa tabla.

|![](http://www.cid.uc.edu.ve/fponte/base73.jpg)|
|-----------------------------------------------|

* **Vista**: Transformación que se hace a una o mas tablas para obtener una nueva tabla.
* **Informe**: Listado ordenado de los campos y registros seleccionados en un formato mas fácil de leer.

|![](http://ca-bi.com/blackbox/wp-content/uploads/2012/05/visionbasedatos.jpg)|
|-----------------------------------------------------------------------------|

* **Guiones o scripts**: Conjuntos de instrucciones que al ser ejecutadas realizan operaciones avanzadas de mantenimiento de los datos almacenados en la base.

|![](http://s26.a-img.com/images/shots/technote17_2.gif)|
|-------------------------------------------------------|

[Script base de datos](https://www.youtube.com/watch?v=1kLi0fDHEts)

* **Procedimientos**: Tipo especial de script que está almacenado en la base de datos y forma parte de su esquema.

[Procedimientos almacenados en base de datos](https://www.youtube.com/watch?v=4hRwJt8BACQ)


#### 1.2.3. Usos de las bases de datos 

* Almacenamiento de bases de datos históricos que posteriormente se pueden utilizar para estudiar el comportamiento de un conjunto de datos a través del tiempo, realizar proyecciones y tomar decisiones. 
* Operaciones como actualización, borrado y adición de datos, además de las operaciones fundamentales de consulta
* Base de datos bibliográfica contiene información sobre el autor, fecha de publicación, editorial, título, edición, de una determinada publicación, etc. Puede contener un resumen o extracto de la publicación original.
* Hacer deducciones a través de inferencias. Reglas y hechos que son almacenados en la base de datos.
* Envío y recepción de datos a grandes velocidades, estas bases son muy poco comunes y están dirigidas por lo general al entorno de análisis de calidad, datos de producción e industrial.
* Modelar problemas reales y administrar datos dinámicamente. 
* Base de datos orientada a objetos es una base de datos que incorpora todos los conceptos importantes del paradigma de objeto.

#### 1.2.4 Evolución y tipos de base de datos.

**Evolución**

Las bases de datos han mejorado cambiando la forma de representar y extraer información.

_Evolución de las bases de datos desde comienzo hasta la actualidad_

| Década 1950 | Cintas magnéticas: leídas de forma secuencial y ordenadamente. |
|-------------|-------------|
| **Década 1960** | Discos magnéticos: se podía acceder de forma directa a cualquier para de los ficheros. Con la aparición de Internet, nacen las bases de datos distribuidas, haciendo que distintos nodos puedan controlar la base de datos |
| **Década de 1970** | Nace la segunda generación de bases de datos, basadas en la lógica del predicado y la teoría de conjuntos.|
| **Década 1980** | IBM crea el SQL, lenguaje de consultas para las bases de datos relacionales. |
| **Década de 1990** | Bases de datos orientadas a objetos, basadas en la existencia de objetos persistentes. |

| Evolución | ![](http://e-ducativa.catedu.es/44700165/aula/archivos/repositorio/1000/1080/html/historia.png) |
|-----------|-------------------------------------------------------------------------------------------------|

**Tipos de base de datos**

| Base de datos | Datos almacenados | Ubicación |
|---------------|-------------------|-----------|
|Sistemas de ficheros Jerarquías En red | Datos en ficheros Estructuras de datos: listas y árboles, árboles y grafos | Varios ficheros |
| Relacionales - Orientadas a objetos - Geográficas - Deductivas - Documentales | Teoría de conjuntos y relaciones - Objetos complejos con comportamiento - Puntos, lineas y polígonos - Hechos y reglas - Documentos | Una o varias BBD |
| Distribuidas - Multidimensionales | Multiples - Cubos| Varias BBDD en varios nodos |
  
#### 1.3.3 El lenguaje SQL

 Es el lenguaje estándar ANSI/ISO de definición, manipulación y control
de bases de datos relacionales. Es un lenguaje declarativo: sólo hay que indicar
qué se quiere hacer. En cambio, en los lenguajes procedimentales es necesario
especificar cómo hay que hacer cualquier acción sobre la base de datos. El SQL
es un lenguaje muy parecido al lenguaje natural; concretamente, se parece al
inglés, y es muy expresivo. Por estas razones, y como lenguaje estándar, el SQL
es un lenguaje con el que se puede acceder a todos los sistemas relacionales
comerciales.

* **Lenguaje DML**: Las sentencias de lenguaje de manipulación de datos (DML) son utilizadas para gestionar datos dentro de los schemas.
* **Lenguaje DDL**: Las sentencias DDL se utilizan para crear y modificar la estructura de las tablas así como otros objetos de la base de datos.
* **Lenguaje DCL**: Es el lenguaje de control de datos, que incluye una serie de comandos que permiten al administrador controlar el acceso a los datos contenidos en la base de datos

|![](http://photos1.blogger.com/blogger/942/3048/320/SQL.jpg)|
|------------------------------------------------------------|

* **Lenguaje TCL**: Es el lenguaje de control de transiciones. Permite ejecutar los comandos de forma simultanea como un comando atómico o indivisible

#### ACTIVIDADES

#### 1. Las 10 bases de datos mas grandes del mundo:

| **NOMBRE** | **TAMAÑO** |
|------------|------------|
| World Data Centre for Climate | 220 terabytes de datos web - 6 petabytes de datos adicionales |
| National Energy Research Scientific Computing Center | 2.8 petabytes de datos |
| AT&T | 323 terabytes de información |
| Sprint | 2.85 trillones de filas en la base de datos |
| ChoicePoint | 250 terabytes de datos personales |
| YouTube | 45 terabytes de videos |
| Amazon | 42 terabytes de datos |
| CIA (Central Intelligence Agency) | Estadísticas y datos detallados de más de 250 países |
| Biblioteca congreso USA | 5 millones de documentos digitaleS |

**Diferencia entre campo y registro en bases de datos** 

Un **campo** es una unidad sencilla de datos que es única dentro de la entrada o fila, pero la categoría de datos general es común a todas las entradas. Dicho de forma coloquial las columnas que encontramos en una base de datos.

El  **registro** es una fila de una base de datos, una agrupación horizontal de datos. El contenido de estos campos es único para esa fila. Por ejemplo todos los datos de una persona que se encuentre en la tabla alumnos.

El **modelo relacional** se emplea en las bases de datos para relacionar tablas. Este modelo considera la base de datos como una colección de relaciones. De manera simple, una relación representa una tabla que no es más que un conjunto de filas, cada fila es un conjunto de campos y cada campo representa un valor que interpretado describe el mundo real.
 
bases de datos - relaciones y listas

Hemos hecho una base de datos y ahora vamos a relacionar dos tablas. Paises y formadores el resultado será este:

 