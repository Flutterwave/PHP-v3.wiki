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

### Get bulk virtual account details.
Get bulk virtual accounts using the batch ID. This is the batch ID returned in the bulk virtual account numbers creation.
```php
$batch_id= 'RND_2641579516055928';
$service = new VirtualAccount();
$response = $service->getBulk($batch_id);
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

### Update BVN
update the BVN of previously created virtual accounts.

```php
use Flutterwave\Service\VirtualAccount;

$payload = [
  "order_ref" => "RND_2641579516055928",
  "bvn" => "1234567890"
];

$service = new VirtualAccount();
$response = $service->update($payload);
print_r($response);
```

### Delete a Virtual account.
Permanently delete a virtual card.

```php
use Flutterwave\Service\VirtualAccount;

$order_ref = 'RND_2641579516055928';
$service = new VirtualAccount();
$response = $service->delete($order_ref);
print_r($response);
```
