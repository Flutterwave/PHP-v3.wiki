<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview
Transfer funds from your Flutterwave Balances to Bank Accounts in an instant. 

### Initiating a Transfer
how to Initiate a transfer with Flutterwave.

```php
use Flutterwave\Util\Currency;

$data = [
  "amount" => 2000,
  "currency" => Currency::NGN,
  "tx_ref" => "TEST-".uniqid().time()."_PMCKDU_1",
  "redirectUrl" => "https://www.example.com",
  "additionalData" => [
       "account_details" => [
           "account_bank" => "044",
           "account_number" => "0690000032",
           "amount" => "2000",
           "callback" => null
       ],
       "narration" => "Good Times in the making",
  ],
 ];

 $customerObj = $this->service->customer->create([
    "full_name" => "Time Squad",
    "email" => "ol868gjdfjua@gmail.com",
    "phone" => "+234900000001"
 ]);
 $data['customer'] = $customerObj;
 $payload  = $this->service->payload->create($data);
 $response = $this->service->initiate($payload);
 print_r($response);
```

### Retry a Transfer
how to retry a previously failed transfer.

```php

```

