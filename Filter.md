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


Filter Type:
1. string
Comparison available:
* st = Start with
* ed = End with
* ct = Contain
* eq = Equal

2. numeric
Comparison available:
* eq = Equal
* lt = Less than
* gt = Great than

3. date
Comparison available:
* eq = eq
* lt = Less than
* gt = Great than

