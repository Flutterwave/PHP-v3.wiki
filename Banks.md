### Overview

This resource describes how to get bank details for all Banks in the specified Country.

### Get all Banks
This returns all the Banks information in a country.

```php
use Flutterwave\Service\Banks;

$service = new Banks();
$response = $service->getByCountry("NG");
print_r($response);
```

### Get Bank Branches
This describes how to get bank branch details for the specified Bank.

```php
use Flutterwave\Service\Banks;

$service = new Banks();
$response = $service->getBranches("280");
print_r($response);
```