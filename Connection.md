After install the API you can connect on MagnusBilling 
```php
<?php
require_once "vendor/autoload.php";

use magnusbilling\api\magnusBilling;

$magnusBilling             = new MagnusBilling('API KEY', 'SECRET KEY');

// Your MagnusBilling URL
$magnusBilling->public_url = "http://1.1.1.1/mbilling/"; 


```