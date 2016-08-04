Gems_Exception
===============

Gems Base \Exception class




* Class name: Gems_Exception
* Namespace: 
* Parent class: Zend_Exception





Properties
----------


### $info

    private string $info

Optional extra information on the exception



* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Exception::__construct(String $msg, integer $code, \Exception $previous, string $info)





* Visibility: **public**


#### Arguments
* $msg **String** - &lt;p&gt;The message&lt;/p&gt;
* $code **integer** - &lt;p&gt;the HttpResponseCode for this exception&lt;/p&gt;
* $previous **Exception**
* $info **string** - &lt;p&gt;Optional extra information on the exception&lt;/p&gt;



### getInfo

    String Gems_Exception::getInfo()

Returns optional extra information in the exception



* Visibility: **public**




### setInfo

    mixed Gems_Exception::setInfo(string $info)

Optional extra information on the exception



* Visibility: **public**


#### Arguments
* $info **string**


