Cuando se necesita filtrar un conjunto de datos en SQL, la cláusula WHERE EXISTS es una excelente herramienta. Esta cláusula permite filtrar rápidamente datos mediante el uso de expresiones booleanas.

Esta cláusula se usa junto con una subconsulta , que es una consulta SQL que se ejecuta dentro de otra consulta SQL. La subconsulta se evalúa primero y, si la subconsulta devuelve algún resultado, se ejecutará la consulta SQL principal. Si la subconsulta no devuelve ningún resultado, la cláusula WHERE EXISTS no se ejecutará y no se mostrarán los resultados de la consulta SQL principal.

**WHERE EXISTS (subconsulta)**

La ventaja de usar los operadores SQL EXISTS y NOT EXISTS dentro de la clausula where es que la ejecución interna de la subconsulta se puede detener siempre que se encuentre un registro coincidente.

Si la subconsulta requiere examinar un gran volumen de registros, detener la ejecución de la subconsulta tan pronto como se haga coincidir un solo registro puede acelerar considerablemente el tiempo de respuesta general de la consulta.

_Fuentes_

[SQL Exists con ejemplos prácticos (thedevelopmentstages.com)](https://thedevelopmentstages.com/sql-exists-con-ejemplos/)