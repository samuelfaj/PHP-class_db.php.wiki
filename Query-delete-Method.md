```php
public function delete($safemode = true, $result_comparison_signal = '>'){
```
This method is responsible for executes a new DELETE FROM query.

### Parameters
* **$safemode** - If true it will not execute the query if there aren't where conditions.
* **$result_comparison_signal** - Comparison signal to verify if query was successfully executed. - _[See More](https://github.com/samuelfaj/class_db/wiki/)_

### Usage
```php
<?php 
    require_once('class_db.php');

    $sql = new query(array(
    	'host'     => 'localhost' ,
    	'user'     => 'root'      ,  
    	'password' => ''          ,  
    	'database' => 'test'  	  ,  
    	'db_type'  => 'mysqli'    , 
    ));
    $sql->table('users');
    $sql->where('name','Samuel Fajreldines');
    $query = $sql->delete();

    var_dump('Query result: ' . var_export($query->result,true));
    var_dump($query);
```
Returns
```
string(18) "Query result: true"
object(stdClass)#3 (8) {
  ["sql"]=>
  string(51) "DELETE FROM users WHERE name = 'Samuel Fajreldines'"
  ["fetch"]=>
  array(0) {
  }
  ["result"]=>
  bool(true)
  ["object"]=>
  bool(true)
  ["num_rows"]=>
  int(0)
  ["have_rows"]=>
  bool(false)
  ["affected_rows"]=>
  int(2)
  ["elapsed_time"]=>
  int(0)
}
```