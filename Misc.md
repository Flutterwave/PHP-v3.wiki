<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

### Overview


### BVN verification

```php
use Flutterwave\Service\Misc;

$service = new Misc();
$response = $service->resolveBvn("203004042344532");
print_r($response);
```