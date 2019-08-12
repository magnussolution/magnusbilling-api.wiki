Delete SipAccount 555555 to user 24320.
```php
<?php
require_once "vendor/autoload.php";

use magnusbilling\api\magnusBilling;

$magnusBilling             = new MagnusBilling('API KEY', 'SECRET KEY');
$magnusBilling->public_url = "http://1.1.1.1/mbilling/"; // Your MagnusBilling URL

//get ID for username 24320 
$id_sip_account = $magnusBilling->getId('sip', 'name', '555555');

$result = $magnusBilling->destroy('sip',$id_sip_account);

print_r($result);
```