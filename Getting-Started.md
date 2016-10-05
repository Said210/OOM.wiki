# Getting Started
## Installation
1. Download OOM, Connection & Logger from the repository and just drop 'em somewhere accesible for your PHP
   ```
   git clone https://github.com/said210/oom.git
   ```
**-- REMEMBER OOM, CONNECTION AND LOGGER MUST BE AT THE SAME FOLDER --**

***

## Basic Setup

### EASY WAY
1. Include OOM
 ```
   require_once "path/to/OOM.php";
```
2. Use OOM's factory_f method to create a new object that will return a object of the class OOM referring to the parameter.
```
   $sales = OOM::factory_f("sales");
```
3. You're done, now "$sales" can use all OOM methods.

### RECOMENDED WAY
1. Create a new PHP class for your model, it'll should look like
```
<?php
	require_once 'OOM.php';
	class Model extends OOM{
		function __construct(){
			$this->model_name = "model";
		}

	}
	$m = new Model(); // Optional, but cool.
?>
```
_where "$this->model_name" it's the name of your table._
2. Requiere the class, and you'll be ready to go.
```
requiere 'Model.php'
```
***
