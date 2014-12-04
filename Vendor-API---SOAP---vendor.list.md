### Resource: vendor

#### Method:
* vendor.items (SOAP V1)

Retrieve the list of products of a vendor using filters

#### Arguments:

| Type        | Name           | Description  |
| ------------- |:-------------:| -----:|
| string      | sessionId |  Session ID  |
| array      | filters       |    Array of filters by attributes (optional)  |

#### Returns:
| Type        | Name           | Description  |
| ------------- |:-------------:| -----:|
| array      | storeView |  Array of vendorEntity  |

#### The vendorEntity content is as follows:
| Type        | Name           | Description  |
| ------------- |:-------------:| -----:|
| string      | vendor_id |  Vendor ID  |
| string      | entity_id |             |

#### Examples
##### Request Example SOAP V1
```php
$client = new SoapClient('http://magentohost/api/soap/?wsdl');

// If somestuff requires api authentification,
// then get a session token
$session = $client->login('apiUser', 'apiKey');

$result = $client->call($session, 'vendor.list');
var_dump($result);

// If you don't need the session anymore
//$client->endSession($session);
```

##### Request Example SOAP V2 (List of All Vendors)
```php
$proxy = new SoapClient('http://magentohost/api/v2_soap/?wsdl'); // TODO : change url
$sessionId = $proxy->login('apiUser', 'apiKey'); // TODO : change login and pwd if necessary

$result = $proxy->vendorVendorList($sessionId);
var_dump($result);
```

##### Request Example SOAP V2 (Complex Filter)
```php
$client = new SoapClient('http://magentohost/api/v2_soap/?wsdl');

// If some stuff requires api authentification,
// then get a session token
$session = $client->login('apiUser', 'apiKey');
$complexFilter = array(
    'complex_filter' => array(
        array(
            'key' => 'type',
            'value' => array('key' => 'in', 'value' => 'simple,configurable')
        )
    )
);
$result = $client->catalogProductList($session, $complexFilter);

var_dump ($result);
```

##### Request Example SOAP V2 (WS-I Compliance Mode)
```php
$proxy = new SoapClient('http://magentohost/api/v2_soap/?wsdl');

$sessionId = $proxy->login((object)array('username' => 'apiUser', 'apiKey' => 'apiKey'));

$result = $proxy->catalogProductList((object)array('sessionId' => $sessionId->result, 'filters' => null));
var_dump($result->result);
```

##### Response Example SOAP V1
