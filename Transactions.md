<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview



### Legacy SDK (1.0)
```php
<?php

// Install with: composer require flutterwavedev/flutterwave-v3:1.0
require __DIR__."/../vendor/flutterwavedev/flutterwave-v3/library/Transactions.php";

use Flutterwave\Transactions;

$transactions = new Transactions();

$verifyTransaction = $transactions->verifyTransaction('12345'); // pass the id of the transaction.

print_r($verifyTransaction);

```