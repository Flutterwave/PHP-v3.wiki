<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview 
These endpoints allows you to manage Transfer Beneficiaries.

### Create a Beneficiary.
This section describes how to create beneficiaries for Transfers.

```php
use Flutterwave\Payload;
use Flutterwave\Service\Beneficiaries;

$payload = new Payload();
$payload->set("account_bank", "044");
$payload->set("account_number", "0690000034");
$payload->set("beneficiary_name", "Abraham Smith Olaolu");
$service = new Beneficiaries();
$request = $service->create($payload);
print_r($request);
```

### List all Beneficiaries.

This section describes how to get all beneficiaries saves for Transfers.

```php
use Flutterwave\Service\Beneficiaries;

$service = new Beneficiaries();
$request = $service->list();
print_r($request);
```

### Fetch a Transfer Beneficiary.

This section describes how to get all details for a particular beneficiary.

```php
use Flutterwave\Service\Beneficiaries;

$id = "2923";
$service = new Beneficiaries();
$request = $service->get($id);
print_r($request);
```

### Delete a Transfer Beneficiary.

This section how to remove a beneficiary from your beneficiary list.

```php
use Flutterwave\Service\Beneficiaries;

$id = "2923";
$service = new Beneficiaries();
$request = $service->delete($id);
print_r($request);
```
