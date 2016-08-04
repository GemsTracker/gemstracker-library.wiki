Gems_Auth_Adapter_Callback
===============

A wrapper to use any valid callback for authentication




* Class name: Gems_Auth_Adapter_Callback
* Namespace: 
* This class implements: Zend_Auth_Adapter_Interface




Properties
----------


### $_callback

    private callback $_callback

The callback to use



* Visibility: **private**


### $_identity

    private string $_identity

The identity to check



* Visibility: **private**


### $_params

    private array $_params

The optional parameters to pass to the callback



* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Auth_Adapter_Callback::__construct(callback $callback, string $identity, array $params)

Create an auth adapter from a callback

Ideally the callback should return a \Zend_Auth_Result, when not it should
return true or false and in that case this adapter will wrap the result
in a \Zend_Auth_Result

* Visibility: **public**


#### Arguments
* $callback **callback** - &lt;p&gt;A valid callback&lt;/p&gt;
* $identity **string** - &lt;p&gt;The identity to use&lt;/p&gt;
* $params **array** - &lt;p&gt;Array of parameters needed for the callback&lt;/p&gt;



### authenticate

    \Zend_Auth_Result Gems_Auth_Adapter_Callback::authenticate()

Perform the authenticate attempt



* Visibility: **public**



