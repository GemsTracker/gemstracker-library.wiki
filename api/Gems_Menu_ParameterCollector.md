Gems_Menu_ParameterCollector
===============






* Class name: Gems_Menu_ParameterCollector
* Namespace: 





Properties
----------


### $sources

    protected mixed $sources = array()





* Visibility: **protected**


### $values

    protected mixed $values = array()





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Menu_ParameterCollector::__construct()





* Visibility: **public**




### addSource

    mixed Gems_Menu_ParameterCollector::addSource($source)





* Visibility: **public**


#### Arguments
* $source **mixed**



### getMenuParameter

    mixed Gems_Menu_ParameterCollector::getMenuParameter(string $name, $altname)

Returns a value to use as parameter for $name or
$default if this object does not contain the value.



* Visibility: **public**


#### Arguments
* $name **string**
* $altname **mixed**


