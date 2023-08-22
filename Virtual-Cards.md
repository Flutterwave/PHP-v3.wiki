<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview

A virtual card is a payment method that is virtual rather than physical. Virtual cards offer enhanced security compared to physical cards. Since the virtual card details are unique and different from the user's physical card, the risk of fraud or identity theft is reduced. Virtual cards can also be disabled or deleted if they are lost or stolen.

### Create A Virtual Card.
How to create a virtual card on Flutterwave.

```php
<?php

use Flutterwave\Payload;
use Flutterwave\Service\VirtualCard;
use Flutterwave\Util\Currency;

$payload = new Payload();
$service = new new VirtualCard();
$payload->set("first_name","PHP");
$payload->set("last_name","SDK");
$payload->set("date_of_birth","1994-03-01");
$payload->set("title","Mr");
$payload->set("gender","M"); //M or F
$payload->set("email","developers@flutterwavego.com");
$payload->set("currency", Currency::NGN);
$payload->set("amount", "5000");
$payload->set("debit_currency", Currency::NGN);
$payload->set("phone", "+234505394568");
$payload->set("billing_name", "Abraham Ola");
$payload->set("firstname", "Abraham");
$response = $service->create($payload);
print_r($response);
```
### Get All Virtual Cards.
Fetches all virtual cards you have created. 

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->list();
print_r($request);
```

### Get A Virtual Card.
This call gets a specific virtual card by ID.

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->get($id);
print_r($request);
```

### Fund A Virtual Card.
This funds a specific virtual card.

```php
<?php
use Flutterwave\Service\VirtualCard;
use Flutterwave\Util\Currency;

$data = [
      "amount"=>"3500",
      "debit_currency" => Currency::NGN
];

$service = new VirtualCard();
$request = $service->fund($id, $data);
```

### Withdraw From A Virtual Card.
This withdraws existing funds from a virtual card.

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$amount = "3500";
$request = $service->withdraw($card_id,$amount);
print_r($request);
```

### Block Virtual Card.
This call terminates a virtual card created.

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->block($id);
print_r($request);

```

### Unblock Virtual Card.
This call terminates a virtual card created

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->unblock($id);
print_r($request);

```
### Terminate A Virtual Card.
This call terminates a virtual card created.

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->terminate($id);
print_r($request);

```

### Get A Virtual Card's Transactions.

```php
<?php
use Flutterwave\Service\VirtualCard;

$service = new VirtualCard();
$request = $service->getTransactions($id);
print_r($request);

```



