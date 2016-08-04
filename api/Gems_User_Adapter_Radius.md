Gems_User_Adapter_Radius
===============

Implements Radius authentication using Pure PHP radius class as downloaded
from http://www.phpkode.com/scripts/item/pure-php-radius-class/

This class is a wrapper around the Pure PHP radius class by
         SysCo systemes de communication sa
see library folder for specific copyright and license information

Check the constructor for required config parameters.


* Class name: Gems_User_Adapter_Radius
* Namespace: 
* This class implements: Zend_Auth_Adapter_Interface




Properties
----------


### $_identity

    protected string $_identity = null

$_identity - Identity value



* Visibility: **protected**


### $_credential

    protected string $_credential = null

$_credential - Credential values



* Visibility: **protected**


### $_authenticateResultInfo

    protected array $_authenticateResultInfo = null

$_authenticateResultInfo



* Visibility: **protected**


### $_ip

    protected string $_ip = null

IP addres of the Radius server



* Visibility: **protected**


### $_sharedSecret

    protected string $_sharedSecret = null

Shared secret for the Radius server



* Visibility: **protected**


### $_suffix

    protected string $_suffix = null

Suffix for Radius server



* Visibility: **protected**


### $_timeout

    protected integer $_timeout = 5

Timeout for Radius server in seconds



* Visibility: **protected**


### $_authenticationPort

    protected integer $_authenticationPort = 1812

Authentication port for Radius server



* Visibility: **protected**


### $_accountingPort

    protected integer $_accountingPort = 1813

Accounting port for Radius server



* Visibility: **protected**


### $_radius

    protected \Radius $_radius = null

The actual Radius object



* Visibility: **protected**


Methods
-------


### __construct

    void Gems_User_Adapter_Radius::__construct(array $config)

Constructor

Supported params for $config are:
- ip                 = Ip address of the Radius server.
- sharedsecret       = The shared secret.
- suffix             = Suffix for the Radius server.
- timeout            = Timeout in seconds, default = 5.
- authenticationport = Authentication port, default = 1812.
- accountingport     = Accounting port, default = 1813.

The minimal options are ip and shared secret, all others are optional

* Visibility: **public**


#### Arguments
* $config **array** - &lt;p&gt;Array of user-specified config options.&lt;/p&gt;



### setIdentity

    \Gems_User_Adapter_Radius Gems_User_Adapter_Radius::setIdentity(string $value)

setIdentity() - set the value to be used as the identity



* Visibility: **public**


#### Arguments
* $value **string**



### setCredential

    \Gems_User_Adapter_Radius Gems_User_Adapter_Radius::setCredential(string $credential)

setCredential() - set the credential value to be used



* Visibility: **public**


#### Arguments
* $credential **string**



### authenticate

    \Zend_Auth_Result Gems_User_Adapter_Radius::authenticate()

authenticate() - defined by \Zend_Auth_Adapter_Interface.  This method is called to
attempt an authenication.  Previous to this call, this adapter would have already
been configured with all necessary information to successfully connect to a Radius
server and attempt to find a record matching the provided identity.



* Visibility: **public**




### _authenticateSetup

    true Gems_User_Adapter_Radius::_authenticateSetup()

_authenticateSetup() - This method abstracts the steps involved with making sure
that this adapter was indeed setup properly with all required peices of information.



* Visibility: **protected**




### _authenticateCreateAuthResult

    \Zend_Auth_Result Gems_User_Adapter_Radius::_authenticateCreateAuthResult()

_authenticateCreateAuthResult() - This method creates a \Zend_Auth_Result object
from the information that has been collected during the authenticate() attempt.



* Visibility: **protected**



