### **Ejemplo 1**

Vamos a crear una tabla consulta en un campo, el resultado final será este:

| ![](http://i.gyazo.com/f747a14b7b8e02cac655c98751db0003.png) |
|--------------------------------------------------------------|

**Pasos**

* Pondremos la tabla formadores en **vista diseño**. Seleccionamos el campo **formadores_pais_id** y en la pestaña _búsqueda_ pondremos lo siguiente:

**Vista diseño**

| ![](http://i.gyazo.com/0e2934bcbb966aed17c7c3cf2fcbe6f9.png) |
|--------------------------------------------------------------|

| ![](http://i.gyazo.com/94d97073949796a449cc04f753d5c5af.png) |
|--------------------------------------------------------------|

* En columna dependiente ponemos 1, ya que depende de una columna. En cambio, el número de columnas será dos, ya que son las que queremos que nos muestre al seleccionar. Número id del país y el nombre de este.

| ![](http://i.gyazo.com/25acee15c85afa997ef634dd3648c8d3.png) |
|--------------------------------------------------------------|

* Elegiremos como origen de fila país.

| ![](http://i.gyazo.com/132f533c5be41f49472d5cb3e5391c1b.png) |
|--------------------------------------------------------------|

* Vamos a **vista hoja de datos** y en la columna **clave país** al seleccionar veremos el resultado.

| ![](http://i.gyazo.com/a80770c13b4e75eac1b5e42eb440ca25.png) |
|--------------------------------------------------------------|


### **Ejemplo 2**

Vamos a relacionar las tablas país y formadores para obtener este resultado:

| ![](http://i.gyazo.com/f2fe691496e3c6b5dcad4e55fd69fac4.png) |
|--------------------------------------------------------------|

_Una vez realizado también podremos añadir formadores desde la tabla país_

**Pasos**

* En primer lugar debemos cerrar todas la tablas que tengamos abiertas, de forma que nos quede así:

| ![](http://i.gyazo.com/01149be165812dcf370fe787d52adad0.png) |
|--------------------------------------------------------------|

* Ahora, en la pestaña de Acces **Herramientas de base de datos** clic-aremos en **relaciones**

| ![](http://i.gyazo.com/334428de8c70516b38b1b8ac10f4b909.png) |
|--------------------------------------------------------------|

* Le daremos al icono mostrar tabla y seleccionamos **formadores** y **pais**

| ![](http://i.gyazo.com/3e1696d4d978f3debc2501980ad5c2e7.png) |
|--------------------------------------------------------------|

* Quedará tal que así:

| ![](http://i.gyazo.com/1e8bb8c31be88de57b9a8c8dc105bd70.png) |
|--------------------------------------------------------------|

* Unimos el nombre **formadores_id** con **pais_id** y hacemos la relacion

| ![](http://i.gyazo.com/58409d71cdb7f038c5e1fbf8c022a41f.png) |
|--------------------------------------------------------------|

* Una vez hecha la relación vamos a **Vista Hoja de Datos** y comprobamos que hemos obtenido el mismo resultado que la primera imagen de este ejemplo.

| ![](http://i.gyazo.com/0be9da1d5a53f23c8de6049449de9309.png) |
|--------------------------------------------------------------|