<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview

### Create a Virtual Account Number.
Create Virtual Account Numbers for your Users

```php
use Flutterwave\Service\VirtualAccount;

$service = new VirtualAccount();

$payload = [
    "email" => "kennyio@gmail.com",
    "bvn" => "12345678901",
];

$response = $service->create($payload);
print_r($response);
```

### Create bulk virtual account numbers.
Fetch a virtual account number using order reference

```php
use Flutterwave\Service\VirtualAccount;

$service = new VirtualAccount();

$payload = [
    "email" => "kennyio@gmail.com",
    "bvn" => "12345678901",
    "tx_ref" => "kenny-".time()
];

$response = $service->createBulk(($payload);
print_r($response);
```

### Get a virtual account number.

```php
use Flutterwave\Service\VirtualAccount;

$order_ref = 'RND_2641579516055928';
$service = new VirtualAccount();
$response = $service->get($order_ref);
print_r($response);
```