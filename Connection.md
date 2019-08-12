After installing the API you can connect on MagnusBilling.

First of all, you need to create the API credentials on MagnusBilling. Menu Configuration, sub-menu API.

You can create an API key to admin or to any other user. The API uses the user group permissions, and you'll only access the modules and actions that the user have permission.

![magnusbilling API](https://magnusbilling.org/images/api_access.png)

Is very recommendation restrict API access by IP. 

```php
<?php
require_once "vendor/autoload.php";

use magnusbilling\api\magnusBilling;

$magnusBilling             = new MagnusBilling('API KEY', 'SECRET KEY');

// Your MagnusBilling URL
$magnusBilling->public_url = "http://1.1.1.1/mbilling/"; 


```