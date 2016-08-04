Gems_Cookies
===============

Static Gems cookie utilities




* Class name: Gems_Cookies
* Namespace: 



Constants
----------


### LOCALE_COOKIE

    const LOCALE_COOKIE = 'gems_locale'





### ORGANIZATION_COOKIE

    const ORGANIZATION_COOKIE = 'gems_organization'







Methods
-------


### get

    mixed Gems_Cookies::get(\Zend_Controller_Request_Abstract $request, string $name, mixed $default)

Get a specific cookie from the request.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $name **string**
* $default **mixed**



### getLocale

    string Gems_Cookies::getLocale(\Zend_Controller_Request_Abstract $request)

Get the current locale from the cookie.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### getOrganization

    integer Gems_Cookies::getOrganization(\Zend_Controller_Request_Abstract $request)

Get the current organization from the cookie.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### set

    boolean Gems_Cookies::set(string $name, mixed $value, integer $days, string $basepath)

Store this cookie in a generic save method that works for both sub-directory
installations and own url installations.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string** - &lt;p&gt;Name of the cookie&lt;/p&gt;
* $value **mixed** - &lt;p&gt;Value to set&lt;/p&gt;
* $days **integer** - &lt;p&gt;Number of days to keep this cookie&lt;/p&gt;
* $basepath **string** - &lt;p&gt;The folder of the domain, if any.&lt;/p&gt;



### setLocale

    boolean Gems_Cookies::setLocale(string $locale, string $basepath)

Store the locale in a cookie.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $locale **string** - &lt;p&gt;Locale to store&lt;/p&gt;
* $basepath **string** - &lt;p&gt;The folder of the domain, if any.&lt;/p&gt;



### setOrganization

    boolean Gems_Cookies::setOrganization(integer $organization, string $basepath)

Store the organization in a cookie.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $organization **integer** - &lt;p&gt;Organization to store&lt;/p&gt;
* $basepath **string** - &lt;p&gt;The folder of the domain, if any.&lt;/p&gt;


