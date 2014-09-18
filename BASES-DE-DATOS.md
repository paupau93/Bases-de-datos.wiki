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


 
 
 
 