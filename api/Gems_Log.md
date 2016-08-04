Gems_Log
===============






* Class name: Gems_Log
* Namespace: 
* Parent class: Zend_Log





Properties
----------


### $_instance

    private \Gems_Log $_instance = null

Static instance



* Visibility: **private**
* This property is **static**.


Methods
-------


### getLogger

    \Gems_Log Gems_Log::getLogger()

Returns static instance



* Visibility: **public**
* This method is **static**.




### stripHtml

    string Gems_Log::stripHtml(string $text)

Strips HTML tags from text



* Visibility: **protected**


#### Arguments
* $text **string**



### logError

    mixed Gems_Log::logError(\Exception $exception, \Zend_Controller_Request_Abstract $request)

Helper method to log exception and (optional) request information



* Visibility: **public**


#### Arguments
* $exception **Exception**
* $request **Zend_Controller_Request_Abstract**



### shutdown

    mixed Gems_Log::shutdown()

Closes all writers.



* Visibility: **public**



