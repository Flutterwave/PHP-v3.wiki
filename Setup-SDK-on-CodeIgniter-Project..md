<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

<h1 align="center" >Steps to PHP SDK Integration with CodeIgniter 4</h2>


## Configuration

Create a `.env` file as  the package does not acknowledge the `env` file that ships with CodeIgniter 4. Ensure the following keys/value pairs are present in the .env file.

```env
SECRET_KEY=FLWSECK_TEST-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX-X
PUBLIC_KEY=FLWPUBK_TEST-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX-X
ENCRYPTION_KEY=FLWSECK_TESTXXXXXXXXXX
ENV=staging
```

## Installation via Composer.

Install the Software Development Kit via the command.

```shell
composer require flutterwavedev/flutterwave-v3
```

## Initialization

Create a Controller to initiate a Payment in your `App\Controllers` directory. If you do not wish to store your keys in a .env file. you can review the wiki on how to setup custom configurations [here](http://flutterwave.com).

```php
<?php

namespace App\Controllers;

use Flutterwave\Flutterwave;
use Flutterwave\Util\Currency;
use App\ThirdParty\Flutterwave\Config; # use if you do not wish to use the .env file.
use App\ThirdParty\Flutterwave\EventHandler;

class PaymentController extends BaseController
{
  ...
}
```





