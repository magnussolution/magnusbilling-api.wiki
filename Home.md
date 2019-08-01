Welcome to the magnusbilling-api-php wiki!


How use setFilter method.

```php
<?php
require_once "vendor/autoload.php";

use magnusbilling\api\magnusBilling;

$magnusBilling             = new MagnusBilling('API KEY', 'SECRET KEY');

$magnusBilling->public_url = "http://1.1.1.1/mbilling/"; // Your MagnusBilling URL

$magnusBilling->setFilter('credit', '10', 'gt', 'numeric');
```

This method has 4 variables.

1. Field (required). 
2. Value (required)
3. Comparison (optional)
4. Filter Type (optional)

Examples:

Find details from user 24785.
1. Field = username. 
2. Value = 24785
3. Comparison = eq
4. Filter Type = string


Get calls from user 24785
The modulo call, need id_user, if you not know the 24785 id you can find the id with this method

```php
<?php
$id_user = $magnusBilling->getId('user', 'root', 'username', '24785');
```

Now you know the 24785 Id, so, set the filter
```php
<?php
$magnusBilling->setFilter('id_user', $id_user, 'eq');
```
and execute the read method
```php
<?php
$calls = $magnusBilling->read('call', 'root', 1);
```

On $calls variable you receive the calls from user 24785 page 1.