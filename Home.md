#  Capa d'abstracció de BBDD del framework

***

*  function query<br>
mandamos la sentencia (SQL) a la base de datos

***

* function bind<br>
Esta función es más compleja ya que controlamos lo que nos entra para que no nos pete el framework, hacemos un swich con los tipos y si no nos entrara en ningún tipo se quedaría el default que es String.
<br>
--> tanto bindValue como bindParam sirven para asociar valores

***

* function execute<br>
Ejecuta la sentencia y hace un return del resultado

***

* function resultSet<br>
Devuelve un array que contiene todas las filas del resultado

***

* function single<br>
Devuelve la fila del conjunto de resultado

***

* function rowCount<br>
Cuenta las filas del resultado

***

* function lastInsertId<br>
Devuelve el ultimo id insertado

***

* function beginTransaction<br>
Desactiva el modo 'autocommit'. Mientras el modo 'autocommit' esté desactivado, no se consignarán los cambios realizados en la base de datos a través de una instancia de PDO hasta que se finalice la transacción con una llamada a PDO::commit(). Una llamada a PDO::rollBack() revertirá todos los cambios de la base de datos y devolverá la conexión al modo 'autocommit'

***

* function endTransaction<br>
Para finalizar la transacción

***

* function cancelTransaction<br>
Para cancelar la transacción

***

* function debugDumpParams<br>
Para depurar

***

