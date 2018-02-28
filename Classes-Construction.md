In class_db.php file you have two classes, db and query.
* **Class db** controls the database connection.
* **Class query** _extends db_ and controls the querys execution.

You can work with both, instancing class db to establish the connection and passing the object to class query:
```php
$db = new db(array(
	'host'     => 'localhost'      , 
	'user'     => 'username'       , 
	'password' => 'mysecretpass'   , 
	'database' => 'myapplication'  , 
	'db_type'  => 'mysql'          , 
));

$sql = new query($db);
```
Or use just class query, passing the connections parameters directly:
```php
$sql = new query(array(
	'host'     => 'localhost'      ,
	'user'     => 'username'       ,  
	'password' => 'mysecretpass'   ,  
	'database' => 'myapplication'  ,  
	'db_type'  => 'mysql'          , 
));
```