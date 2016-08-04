Gems_Util_RequestCache
===============

Keeps and reuse earlier request parameters in session cache




* Class name: Gems_Util_RequestCache
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)
* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.



Constants
----------


### RESET_PARAM

    const RESET_PARAM = 'reset'



* **Warning:** this constant is **deprecated**. This means that this constant will likely be removed in a future version.


Properties
----------


### $_baseUrl

    protected array $_baseUrl





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $_programParams

    protected array $_programParams = array()





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $_readonly

    protected boolean $_readonly = false

True if the cache should not be written to.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $_requestKey

    protected array $_requestKey

The module / controller /action of the request in an array.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $_storageKey

    protected string $_storageKey

String identifying the current module / controller /action of the request.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $session

    protected \Zend_Session_Namespace $session





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $sourceAction

    protected string $sourceAction





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


Methods
-------


### __construct

    mixed Gems_Util_RequestCache::__construct(string $sourceAction, boolean $readonly)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $sourceAction **string** - &lt;p&gt;The action to get the cache from if not the current one.&lt;/p&gt;
* $readonly **boolean** - &lt;p&gt;Optional, tell the cache not to store any new values&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Util_RequestCache::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getBaseUrl

    array Gems_Util_RequestCache::getBaseUrl()





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getCachedRequest

    array Gems_Util_RequestCache::getCachedRequest()





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getMenu

    \Gems_Menu Gems_Util_RequestCache::getMenu()





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getProgramParams

    array Gems_Util_RequestCache::getProgramParams()





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getRequest

    \Zend_Controller_Request_Abstract Gems_Util_RequestCache::getRequest()





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getRequestKey

    array Gems_Util_RequestCache::getRequestKey()

The module / controller /action of the request in an array.



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### getStorageKey

    string Gems_Util_RequestCache::getStorageKey()





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### removeParams

    \Gems_Util_RequestCache Gems_Util_RequestCache::removeParams(string $key_arg1)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $key_arg1 **string** - &lt;p&gt;First of optionally many arguments&lt;/p&gt;



### setMenu

    \Gems_Util_RequestCache Gems_Util_RequestCache::setMenu(\Gems_Menu $menu)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $menu **[Gems_Menu](Gems_Menu.md)**



### setProgramParams

    \Gems_Util_RequestCache Gems_Util_RequestCache::setProgramParams(array $programParams)

Set the keys stored fot this cache



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $programParams **array**



### setReadonly

    \Gems_Util_RequestCache Gems_Util_RequestCache::setReadonly(\boolen $value)

Makes sure any new values in the request are not written to the cache.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $value **boolen**



### setRequest

    \Gems_Util_RequestCache Gems_Util_RequestCache::setRequest(\Zend_Controller_Request_Abstract $request)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### setSourceAction

    \Gems_Util_RequestCache Gems_Util_RequestCache::setSourceAction(string $action)

Set the actiuon to use instead of the current one.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $action **string**



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


