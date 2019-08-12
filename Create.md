Create new refill to user 24320.

```php
<?php
require_once "vendor/autoload.php";

use magnusbilling\api\magnusBilling;

$magnusBilling             = new MagnusBilling('API KEY', 'SECRET KEY');
$magnusBilling->public_url = "http://1.1.1.1/mbilling/"; // Your MagnusBilling URL

//get ID for username 24320 
$id_user = $magnusBilling->getId('user', 'username', '24320');

/*
The method create need 2 data, the modue and the fields, the fields need be an array().
*/
$result = $magnusBilling->create('refill', [
      'id_user' => $id_user, 
      'credit' => 10, 
      'payment' => 1, 
      'description' => 'Try insert 10 credit to user 24320 from API'
    ]);

print_r($result);
```