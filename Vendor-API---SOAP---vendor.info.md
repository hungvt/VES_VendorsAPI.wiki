### Resource: vendor

#### Method:
* vendor.info (SOAP V1)
* vendorVendorInfo (SOAP V2)

Retrieve all information about vendor

#### Arguments:

| Type        | Name           | Description  |
| ------------- |:-------------:| -----:|
| string      | sessionId |  Session ID  |
| string      | vendorApiKey       |    Vendor API Key (Secure key which is generated and assign for vendor when he register.   |
| array       | attributes         | Array of Vendor Attributes (optional) |

#### Returns:
| Type        | Name           | Description  |
| ------------- |:-------------:| -----:|
| array      | info |  Array of vendorVendorEntity  |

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

$result = $client->call($session, 'vendor.info', 'cd257f23a80d0665d82a164b5b40ccd7');
var_dump($result);

// If you don't need the session anymore
//$client->endSession($session);
```

##### Request Example SOAP V2
```php
$proxy = new SoapClient('http://magentohost/api/v2_soap/?wsdl'); // TODO : change url
$sessionId = $proxy->login('apiUser', 'apiKey'); // TODO : change login and pwd if necessary

$result = $proxy->catalogProductInfo($sessionId, '4');
var_dump($result);
```

##### Request Example SOAP V2 (WS-I Compliance Mode)
```php
$proxy = new SoapClient('http://magentohost/api/v2_soap/?wsdl');

$sessionId = $proxy->login((object)array('username' => 'apiUser', 'apiKey' => 'apiKey'));

$result = $proxy->catalogProductInfo((object)array('sessionId' => $sessionId->result, 'productId' => '4'));
var_dump($result->result);
```

##### Response Example SOAP V1
