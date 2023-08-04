### Overview
Flutterwave's split payments feature allows you to split an incoming payment between one or more bank accounts and a commission fee. This can be useful in many ways.

To use split payments, you'll need to first set up one or more subaccounts (the bank accounts you want to split to). Then when collecting payment, you can specify how you would like to split the money. Any funds you direct to them will be settled into their account based on your settlement cycle.

### Create a Collection Subaccount

This document shows you how to create a subaccount on Flutterwave.

```php
use Flutterwave\Service\CollectionSubaccount;

$payload = new Payload();
$payload->set("account_bank", "044");
$payload->set("account_number", "06900000" . mt_rand(25, 60));
$payload->set("business_name", "Mean Ventures");
$payload->set("split_type", "percentage");
$payload->set("split_value", "0.5"); // 50%
$payload->set("business_mobile", "09087930450");
$payload->set("business_email", "developers@flutterwavego.com");
$payload->set("country", "NG");
$service = new CollectionSubaccount();
$request = $service->create($payload);

```

### Fetch all SubAccounts
List all collection SubAccounts on Flutterwave.

```php
<?php
use Flutterwave\Service\CollectionSubaccount;

$service = new CollectionSubaccount();
$request = $service->list();
print_r($request);

```

### Fetch a SubAccount.
Fetch a collection SubAccount on Flutterwave.

```php
use Flutterwave\Service\CollectionSubaccount;

$service = new CollectionSubaccount();
$request = $service->get($id);
```

### Update a SubAccount.
Update a collection SubAccount on Flutterwave.

```php
use Flutterwave\Service\CollectionSubaccount;
use Flutterwave\Payload;

$payload = new Payload();
$payload->set("split_value", "0.2");
$service = new CollectionSubaccount();
$request = $service->update($id, $payload);
print_r($request);
```

### Delete a SubAccount.
Delete a collection SubAccount on Flutterwave.

```php
use Flutterwave\Service\CollectionSubaccount;

$service = new CollectionSubaccount();
$request = $service->delete($id);
print_r($request);
```

