This documents how to use the Generators API.

To start using the library and call the plugin endpoints first you need an instance of the main class.

If you need help installing the library, check this [document](https://github.com/gdarko/dlm-php/wiki/Installation).

## Initializing

To get started, you need to create an instance of `IdeoLogix\DigitalLicenseManagerClient\Service` and authenticate.

The authentication documentation can be found [here](https://docs.codeverve.com/digital-license-manager/rest-api/authentication/).

```php
use IdeoLogix\DigitalLicenseManagerClient\Service;
$api = new Service( 'http://dlm.test', 'ck_XXXX', 'cs_XXXX' );

```

## Generators API

### 1. Retrieving Generators

To retrieve list of licenses from the REST API you can do:

```php
$response = $api->generators()->get(['per_page' => 10]);
print_r($response->get_data());
```

##### Output

```php
Array
(
    [0] => Array
        (
            [id] => 1
            [name] => Games
            [charset] => ABCDWZ123590
            [chunks] => 4
            [chunk_length] => 4
            [activations_limit] => 5
            [separator] => -
            [prefix] => NULL
            [suffix] => NULL
            [expires_in] => 365
            [created_at] => 2021-06-07 00:30:42
            [updated_at] => 2021-07-07 18:43:01
        )

    [1] => Array
        (
            [id] => 4
            [name] => test
            [charset] => ABCD1234567
            [chunks] => 2
            [chunk_length] => 4
            [activations_limit] => 2
            [separator] => -
            [prefix] => DG
            [suffix] => EK
            [expires_in] => 365
            [created_at] => 2021-07-09 16:56:11
            [updated_at] => 2021-07-09 16:59:34
        )

)
```

### 2. Retrieving Single Generator

To retrieve single generator from the REST API you can do:

```php
$response = $api->generators()->find(1);
print_r($response->get_data());
```

##### Output

```php
Array
(
    [id] => 1
    [name] => Games
    [charset] => ABCDWZ123590
    [chunks] => 4
    [chunk_length] => 4
    [activations_limit] => 5
    [separator] => -
    [prefix] => NULL
    [suffix] => NULL
    [expires_in] => 365
    [created_at] => 2021-06-07 00:30:42
    [updated_at] => 2021-07-07 18:43:01
)
```

### 3. Creating Generators

To create a Generator through the REST API you can do:

```php
$response = $api->generators()->create( [
	'name'              => 'Mobile Apps',
	'charset'           => 'ABCD1234',
	'chunks'            => 4,
	'chunk_length'      => 4,
	'activations_limit' => 1,
	'separator'         => '-',
	'prefix'            => '',
	'suffix'            => '',
	'expires_in'        => 365 // days.
] );
print_r($response->get_data());
```

##### Output

```php
Array
(
    [id] => 5
    [name] => Mobile Apps
    [charset] => ABCD1234
    [chunks] => 4
    [chunk_length] => 4
    [activations_limit] => 1
    [separator] => -
    [prefix] => NULL
    [suffix] => NULL
    [expires_in] => 365
    [created_at] => 2021-08-28 12:06:43
    [updated_at] => 
)
```

### 4. Updating Generators

To update a Generator through the REST API you can do:

```php
$response = $api->generators()->update( 5, [
    'name' => 'Android Apps',
]);
```

##### Output

```php
Array
(
    [id] => 5
    [name] => Android Apps
    [charset] => ABCD1234
    [chunks] => 4
    [chunk_length] => 4
    [activations_limit] => 1
    [separator] => -
    [prefix] => NULL
    [suffix] => NULL
    [expires_in] => 365
    [created_at] => 2021-08-28 12:06:43
    [updated_at] => 2021-08-28 12:42:31
)
```

### 5. Deleting Generators

To delete Generator through the REST API you can do:

```php
$response = $api->generators()->delete(5);
```

##### Output

```php
Array
(
    [id] => 5
    [name] => Android Apps
    [charset] => ABCD1234
    [chunks] => 4
    [chunk_length] => 4
    [activations_limit] => 1
    [separator] => -
    [prefix] => NULL
    [suffix] => NULL
    [expires_in] => 365
    [created_at] => 2021-08-28 12:06:43
    [updated_at] => 2021-08-28 13:31:01
)
```

### 6. Generating Licenses

To generate specific amount of Licenses through the REST API you can do:

```php
$response = $api->generators()->generate( 2, ['amount' => 5, 'status' => 1, 'save' => 1 ] );
print_r($response->get_data());
```

##### Output

```php
Array
(
    [id] => 16
    [token] => 94face23474767399c106d7598685764853b49b5
    [license_id] => 33
    [label] => 'My Device'
    [source] => 2
    [ip_address] => 127.0.0.1
    [user_agent] => DLM cURL Client v10
    [meta_data] => Array ()
    [created_at] => 2021-08-23 10:55:18
    [updated_at] => NULL
    [deactivated_at] => NULL
    [license] => Array
        (
            [id] => 33
            [order_id] => 56
            [product_id] => 12
            [user_id] => 1
            [license_key] => DWA9-AAZZ-3199-Z312
            [expires_at] => 2022-07-25 09:38:12
            [valid_for] => 365
            [source] => 1
            [status] => 2
            [times_activated] => 2
            [activations_limit] => 5
            [is_expired] => false
            [created_at] => 2021-07-25 09:38:12
            [updated_at] => 2021-07-25 09:38:12
        )
)
```


### 7. Deactivating Activation

To deactivate existing Activation through the REST API you need to supply an activation token:

**Note**: The `deactivate($token)` method accepts the activation token that you previously obtained when activating the license.
```php
$response = $api->licenses()->deactivate('94face23474767399c106d7598685764853b49b5');
print_r($response->get_data());
```

##### Output

```php
Array
(
    [id] => 20
    [token] => 94face23474767399c106d7598685764853b49b5
    [license_id] => 33
    [label] => 'My Device'
    [source] => 2
    [ip_address] => 127.0.0.1
    [user_agent] => DLM cURL Client v10
    [meta_data] => Array()
    [created_at] => 2021-08-28 06:32:40
    [updated_at] => 2021-08-28 10:59:53
    [deactivated_at] => 2021-08-28 10:59:53
    [license] => Array
        (
            [id] => 33
            [order_id] => 56
            [product_id] => 12
            [user_id] => 1
            [license_key] => DWA9-AAZZ-3199-Z312
            [expires_at] => 2022-07-25 09:38:12
            [valid_for] => 365
            [source] => 1
            [status] => 2
            [times_activated] => 2
            [activations_limit] => 5
            [is_expired] => false
            [created_at] => 2021-07-25 09:38:12
            [updated_at] => 2021-07-25 09:38:12
        )

)
```

### 8. Validating Activation

To validate existing activation through the REST API you need to supply an activation token:

**Note**: The `validate($token)` method accepts the activation token that you previously obtained when activating the license.
```php
$response = $api->licenses()->validate('94face23474767399c106d7598685764853b49b5');
print_r($response->get_data());
```

##### Output

```php
Array
(
    [id] => 20
    [token] => 94face23474767399c106d7598685764853b49b5
    [license_id] => 33
    [label] => My Device
    [source] => 2
    [ip_address] => 127.0.0.1
    [user_agent] => DLM cURL Client v10
    [meta_data] => Array()
    [created_at] => 2021-08-28 06:32:40
    [updated_at] => NULL
    [deactivated_at] => NULL
)
```

## Responses

For more information check this [document](https://github.com/gdarko/dlm-php/wiki/Responses).