Gems_Menu_ParameterSourceInterface
===============

The ParameterSourceInterface marks a class as being
able to return data to set a named parameter for a
SubMenuItem.




* Interface name: Gems_Menu_ParameterSourceInterface
* Namespace: 
* This is an **interface**






Methods
-------


### getMenuParameter

    mixed Gems_Menu_ParameterSourceInterface::getMenuParameter(string $name, mixed $default)

Returns a value to use as parameter for $name or
$default if this object does not contain the value.



* Visibility: **public**


#### Arguments
* $name **string**
* $default **mixed**


