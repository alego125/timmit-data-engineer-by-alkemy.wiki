# Uso sentencia EXISTS en WHERE vs no usarla

Cuando se necesita filtrar un conjunto de datos en SQL, la cláusula WHERE EXISTS es una excelente herramienta. Esta cláusula permite filtrar rápidamente datos mediante el uso de expresiones booleanas.

Esta cláusula se usa junto con una subconsulta , que es una consulta SQL que se ejecuta dentro de otra consulta SQL. La subconsulta se evalúa primero y, si la subconsulta devuelve algún resultado, se ejecutará la consulta SQL principal. Si la subconsulta no devuelve ningún resultado, la cláusula WHERE EXISTS no se ejecutará y no se mostrarán los resultados de la consulta SQL principal.

**WHERE EXISTS (subconsulta)**

La ventaja de usar los operadores SQL EXISTS y NOT EXISTS dentro de la clausula where es que la ejecución interna de la subconsulta se puede detener siempre que se encuentre un registro coincidente.

Si la subconsulta requiere examinar un gran volumen de registros, detener la ejecución de la subconsulta tan pronto como se haga coincidir un solo registro puede acelerar considerablemente el tiempo de respuesta general de la consulta.

Fuentes

[SQL Exists con ejemplos prácticos (thedevelopmentstages.com)](https://thedevelopmentstages.com/sql-exists-con-ejemplos/)

# Uso de tablas temporales(Ventajas, Consejos y Ejemplos)

Una tabla temporal como su nombre lo indica, es una tabla que se crea y que tiene un tiempo de vida limitado. Estas tablas son creadas en la base de datos tempdb, en una carpeta llamada Temporary Tables. Tienen vida mientras tenemos la conexión a nuestra Base de Datos abierta o cuando terminamos la ejecucion dependiendo del tipo de tabla que estemos usando ya sea en memoria o fisica, luego de esto la tabla temporal es borrada. Como su nombre lo indica, son tablas en toda la extensión de la palabra con sus respectivas propiedades. Existen dos tipos de tablas temporales:

Tablas temporales una en memoria y tablas temporales física.

#### Tabla temporal en memoria
---
Una tabla temporal en memoria es aquella que existe mientras el script se esté ejecutando, cuando este se termina de ejecutar la tabla automáticamente se va a destruir.

~~~
DECLARE @mitabla TABLE (id int IDENTITY(1,1), pais varchar(50))

INSERT INTO @mitabla VALUES('MEXICO')
INSERT INTO @mitabla VALUES('PERU')
INSERT INTO @mitabla VALUES('ARGENTINA')
INSERT INTO @mitabla VALUES('COLOMBIA')
INSERT INTO @mitabla VALUES('ECUADOR')

SELECT * FROM @mitabla
~~~

En el ejemplo de arriba podemos ver como se ejecuta una tabla temporal, la misma se crea mediante la sentencia DECLATE @nombreDeTabla TABLE (campo1 tipoValor, campo2 tipoValor). Esta sentencia al ejecutarla se crea la tabla y se destruye, por lo que seguidamente se pude hacer la inserción de registros a la tabla por ejemplo países como se muestra en la imagen de arriba, por último, mostrar estos elementos. Con esto lo que estamos haciendo es creando la tabla, insertando registros y mostrándolos como los podemos ver en la imagen de abajo.

![image](https://user-images.githubusercontent.com/76167482/201798461-b42f4cd3-ccc1-458f-a5cb-d84bc162ad01.png)

#### Tabla temporal física
----
Este tipo de tablas a diferencia de la tabla temporal en memoria va a existir en la base de datos hasta que reiniciemos el servicio, allí es cuando esta tabla se elimina.
Entonces podemos decir que mientras el motor de sqlserver este corriendo la tabla existe, por lo cual podremos consultarla como una tabla normal de nuestra base de datos.

~~~
CREATE TABLE #mitabla (id int IDENTITY(1,1), nombre varchar(50), apellido varchar(50))

INSERT INTO #mitabla VALUES('Alejandro','Lopez')
INSERT INTO #mitabla VALUES('Rafael','Castillo')
INSERT INTO #mitabla VALUES('Fernando','Gonzalez')

SELECT * FROM #mitabla
DROP TABLE #mitabla
~~~

Como vemos la manera de escribir la sentencia de creación es diferente a la forma en memoria, acá lo que sucede es que la creación se hace de la misma manera que una tabla convencional, la diferencia está en que a la hora de nombrar la tabla lo hacemos anteponiendo el signo numeral # al nombre de la tabla quedando CREATE TABLE #nombreTabla (campo1 tipoDato, campo2 tipoDato). Después podemos hacer las inserciones en la tabla de manera normal y por ejemplo un select para ver lo que se agregó, algo que se suele hacer al terminar de hacer pruebas o ejecuciones en estas tablas es hacer un DROP de la tabla para liberar espacio en memoria.

![image](https://user-images.githubusercontent.com/76167482/201798539-41040185-31da-4b71-9e5e-c0d4b4419f26.png)

#### Implementación de una tabla temporal dentro de un script especifico

En este script de ejemplo veremos la creación de una tabla que va a almacenar los turnos de todos los pacientes de una clínica, una vez que tengamos la tabla se va a recorrer para sacar los turnos de un paciente en específico, y una vez que hayamos obtenido estos datos filtrados vamos a conectarlos con una tabla real llamada pacientes que pertenece a la base de datos, esto lo hacemos porque en ocasiones los select principales que tienen las consultas utilizan muchos inner joins y estos generan una demora excesiva en el store procedure, por lo cual esta es una manera de optimizar todo esto, de alivianar un poco a la consulta principal.

~~~
DECLARE @turnos TABLE (id int IDENTITY(1,1), idTurno turno, idPaciente paciente)
DECLARE @idPaciente paciente
SET @idPaciente = 8

INSERT INTO @turnos (idTurno,idPaciente)
SELECT TP.idTurno, P.idPaciente
FROM Paciente P
INNER JOIN TurnoPaciente TP
ON TP.idPaciente = P.idPaciente

DECLARE @i int, @total int
SET @i = 1
SET @total = (SELECT COUNT(*) FROM @turnos)

WHILE @i <= @total
BEGIN
    IF (SELECT idPaciente FROM @turnos WHERE id = @i) <> 8
        DELETE FROM @turnos WHERE id = @i
    SET @i = @i + 1
END

SELECT * FROM Paciente P
    INNER JOIN @turnos T
    ON T.idPaciente = P.idPaciente
~~~

En el ejemplo vemos que primero hacemos la declaración de la tabla temporal llamada turnos (le colocamos un id a esta para realizar un par de operaciones posteriores), seguidamente se declara una variable la cual se le setea el 8 que es el id del paciente a filtrar, este lo utilizaremos más tarde para realizar esta tarea. Podemos observar que en los tipos de datos hemos colocado turno y paciente esto es debido a que hemos seteado tipos de datos personalizados, los cuales en este caso se utilizan como tipo entero, y los mismos se setean dentro de la carpeta Types > User-Defined data types, click derecho sobre esta y seleccionamos new.

Posterior a esto se hace un INSERT dentro de la tabla mediante un SELECT a la tabla turnoPaciente que contiene la información de los turnos dados a los pacientes en la base de datos, con esta información llenamos nuestra tabla temporal.

Luego de realizar la carga de la tabla temporal lo que hacemos es mediante un bucle while obtener de esta solo los registros que coinciden con el id 8, para esto declaramos dos variable una i y otra total, i será un acumulador y total será hasta donde tiene que llegar la iteración, este total contendrá un count de todos los registros de la tabla turnos, es decir que el while recorre hasta el total de registro de la tabla turnos temporal que hemos creado en busca de las coincidencias con el paciente de id = 8.

Para dejar los registros que coincidan con el paciente usamos un IF en el cual vemos los pacientes que no coinciden con el id = 8 y estos los eliminamos de la tabla temporal. Al finalizar el bucle hacemos un SELECT con un INNER JOIN de los pacientes que quedaron filtrado es decir mostramos toda la información completa de los pacientes que coinciden con el id = 8.

De esta manera podemos aumentar la performance de las consultas que puedan tener gran cantidad de joins en sus queries. Aunque este ejemplo pueda ser pequeño si llevamos esto a consultas de millones de registros la diferencia se hace notar.

Resultado

![image](https://user-images.githubusercontent.com/76167482/201798654-7379d9e1-a484-497c-b475-2edd346b3b1b.png)

### Consejos para optimizar el uso de tablas temporales en SQL Server

En ocasiones no es viable obtener un resultado de una tabla o un conjunto de tablas a través de una sentencia select porque los datos tienen que ser procesados a fin de mostrar la información de acuerdo a nuestra necesidad, por lo cual es inevitable el uso de tablas temporales dentro de los procedimientos almacenados.

Pero la solución en base a tablas temporales resulta perjudicial para el desempeño del servidor de base de datos por eso se recomienda no usarlas. ¿Y porque no usar tablas temporales? Las razones las menciono a continuación:

1. Las tablas temporales se crean en el tempdb y al crearlas se producen bloqueos sobre esta base de datos como por ejemplo en las tablas sysobjects y sysindexes. Los bloqueos sobre el la tempdb afectan a todo el servidor.
2. Al insertar y consultar se produce operaciones de I/O sobre el disco (Los accesos al disco suelen ser los cuellos de botella del sistema).
3. Al borrar la tabla de nuevo hay que adquirir bloqueos sobre la base de datos tempdb y realizar operaciones en disco.
4. Si la consulta dentro de un procedimiento almacenado tiene una tabla temporal difícilmente se reutilizará el plan de ejecución.

Siempre la mejor solución es obtener los datos a través de una sola consulta, por esta razón, debemos saber en que momento usar tablas temporales siendo conscientes de su funcionamiento y limitaciones. También es bueno conocer las posibles alternativas y revisar el plan de ejecución a fin de obtener la consulta mas óptima.
Desde SQL Server 2000 Microsoft introdujo el concepto de variable de tablas, la cual tienen una serie de ventajas frente a tablas temporales. Estas son:

1. Solo existe en el ámbito en que fue definido.
2. Producen menos recompilación de procedimientos almacenados.
3. No necesitan de bloqueos ni de tantos recursos.
4. Se crean en memoria lo cual produce menos overhead que la tabla temporal

Pero también tiene una serie de inconvenientes:

Una vez declarado una variable de tabla no se puede modificar la estructura. Por ejemplo, si dentro de procedimiento almacenado hemos definido una variable de tabla con los campos código y nombre y luego de declararla queremos alterar la tabla para agregar la columna importe no nos va a permitir. Tampoco se pueden usar en una sola sentencia Insert into o select into, primero se debe declarar para luego insertar.

No se puede usar funciones en las restricciones.

En conclusión, revisando las ventajas y desventajas, podríamos pensar que es mejor usar una variable de tabla frente a una tabla temporal, pero en los casos donde se procesan grandes cantidades de datos y se necesita la creación de indices es mejor una tabla temporal. Por esta razón, se debe evaluar que opción es la mas recomendable para nuestro escenario.

Fuentes

https://robertomiguelz.blogspot.com/2018/08/tablas-temporables-vs-variables-tipo.html
http://perunetdev.org/2017/05/23/consejos-para-optimizar-el-uso-de-tablas-temporales-en-sql-server/
https://learn.microsoft.com/es-es/sql/relational-databases/tables/temporal-table-considerations-and-limitations?view=sql-server-ver16