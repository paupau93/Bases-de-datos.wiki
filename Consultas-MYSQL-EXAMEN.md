MYSQL.
/*************ENTRAR EN MYSQL************************/

- mysql -u root -p | Entra al mysql
- mysql -u root -p -t < employees.sql | Importa la base de datos, para ello se ha de abrir el directorio desde cmd.

/**************MOSTRAR-DATA_BASE**********************/

- SHOW DATABASE ; | Muestra todas las bases de datos.

/***************USAR_DATA_BASE**********************/

- USE "nombre base de datos" | Entra en la base de datos.

/********************MOSTRAR-TABLES********************/

- SHOW TABLES; | Mostrar todas las tablas de la base selecionada.

/*******************MOSTRAR_CAMPOS_TABLA***************/

- SHOW FIELDS FROM "tabla_de_base_de_datos"| Mostrar todos los campos | [FIELD = CAMPOS].

/********************MOSTRAR_TODO_TABLA*****************/

- SELECT * FROM "tabla_de_base_de_datos" | Seleccionar todo de la tabla.

/********************CONTAR_REGISTROS*******************/

-SELECT COUNT(*) FROM employees; | Cuenta el numero de registros.

/*****************MOSTRAR_LIMITE************************/

- SELECT * FROM employees LIMIT 10; | Mostrar 10 primeros registros de employees.

/**************OFFSET_NUMERODESDEELQEMPIEZA****************/

- SELECT * FROM employees LIMIT 10 OFFSET 0; | Selecciona los diez primeros desde el puesto 0.
- SELECT * FROM employees ORDER BY first_name ASC LIMIT 10; | Ordenar por nombre en orden ascendente los diez primeros.
- SELECT * FROM employees ORDER BY first_name DESC LIMIT 10; | Orden descendente.
- SELECT MAX(hire_date) FROM employees; | Fecha contrato ultimo empleado.
- SELECT MIN(hire_date) FROM employees; | Fecha de contratación del primer empleado.
- SELECT DISTINCT(gender) FROM employees; | Muestra los los diferentes valores de un campo en la tabla. 
- SELECT first_name, last_name, gender FROM employees LIMIT 10;| Nombre, apellidos y genero de los 10 primeros.
- SELECT SUM(salary) FROM salaries; | Devuelve la sumatoria de campos numéricos.
- SELECT * FROM employees WHERE gender = 'M' AND last_name = 'Facello' LIMIT 10; | La sentencia WHERE nos sirve para 		filtrar registros por una serie de condiciones 	definidas por nosotros. Las condiciones deben cumplirse y pueden 		ser anidadas por los operadores lógicos OR y AND.
- SELECT * FROM employees WHERE gender = 'M' AND (last_name = 'Facello' OR last_name = 'Simmel') LIMIT 10; | género debe 	ser M y el apellido puede ser Facello o Simmel

Existen otros operadores condicionales como por ejemplo:

- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> > <valor>; | Mayor que (>)
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> < <valor>; | Menor que (<)
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> >= <valor>; | Mayor o igual (>=)
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> <= <valor>; | Menor o igual (<=)
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> <> <valor>; | Diferente (<>)
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> != <valor>; | != no igual que
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> IS NULL; | IS NULL nulo
- SELECT * FROM <nombre_tabla> WHERE <nombre_campo> IS NOT NULL; | IS NOT NULL no nulo

································CONSULTAS-BD················································
 1) Obtener el código, el tipo, el color y el premio de todos los maillots que hay.

	- SELECT codigo, tipo, color, premio FROM maillot ;

2) Obtener el dorsal y el nombre de los ciclistas cuya edad sea menor o igual que 25 años.

	- SELECT dorsal, nombre FROM ciclistas WHERE edad <= 25;

3) Obtener el nombre y la altura de todos los puertos de categoría 'E' (Especial).

	- SELECT nompuerto, altura FROM puerto WHERE categoria='E';

4) Obtener el valor del atributo netapa de aquellas etapas con salida y llegada en la misma ciudad.
	
	- SELECT netapa FROM etapa WHERE llegada=salida;

5) ¿Cuántos ciclistas hay?

	- SELECT  dorsal COUNT FROM ciclista;

6) ¿Cuántos ciclistas hay con edad superior a 25 años?

	- SELECT  dorsal COUNT FROM ciclista WHERE edad > 25;

7) ¿Cuántos equipos hay?

	- SELECT nomeq COUNT FROM equipo;

8) Obtener la media de edad de los ciclistas.
	
     	- SELECT  AVG(edad) FROM ciclista;

9) Obtener la altura mínima y máxima de los puertos de montaña.

	- SELECT  MAX (altura) FROM puerto;
	- SELECT  MIN (altura) FROM puerto;

10) Obtener el nombre de cada ciclista junto con el nombre del equipo al que pertenece

	- SELECT nombre, nomeq FROM ciclista;

11) Obtener el nombre de los ciclistas que sean de Banesto.

	- SELECT nombre FROM ciclista WHERE nomeq='Banesto';

12) ¿Cuántos ciclistas pertenecen al equipo Amore Vita?

	- SELECT nombre COUNT  FROM ciclista WHERE nomeq='Amore Vita';

13) Edad media de los ciclistas del equipo TVM.

	- SELECT  AVG(edad) FROM ciclista WHERE nomeq='TVM';

18) Obtener el número de ciclistas de cada equipo.

	- SELECT nomeq , COUNT (*) FROM ciclista GROUP BY nomeq;

19) Obtener el nombre de los equipos que tengan más de 5 ciclistas.

	- SELECT nomeq  FROM ciclista GROUP BY nomeq WHERE HAVING COUNT(*)>5;

23) Nombre de los ciclistas que no pertenezcan a Kelme

	- SELECT nombre FROM ciclista WHERE nomeq!='Kelme';

28) De cada equipo obtener la edad media, la máxima edad y la mínima edad.
		
	- SELECT AVG(edad) FROM ciclista GROUP BY nomeq;
	- SELECT MAX(edad) FROM ciclista GROUP BY nomeq;
	- SELECT MIN(edad) FROM ciclista GROUP BY nomeq;

29) Nombre de aquellos ciclistas que tengan una edad entre 25 y 30 años y que no pertenezcan a los equipos Kelme y Banesto.

	- SELECT nombre FROM ciclista WHERE nomeq!='Kelme' AND nomeq!='Banesto' AND edad>20 AND edad<30;


****************************************************************************************************************** 



