Gems_Validate_IPRanges
===============

Not used anymore, checked if we could use soap connection. As soap is no longer a reliable
interface in LimeSurvey it is deprecated for now.




* Class name: Gems_Validate_IPRanges
* Namespace: 
* Parent class: Zend_Validate_Abstract



Constants
----------


### ERROR_INVALID_IP

    const ERROR_INVALID_IP = 'invalidIPInRange'





Properties
----------


### $_messageTemplates

    protected array $_messageTemplates = array(self::ERROR_INVALID_IP => 'One or more IPs are illegal.')

Error messages



* Visibility: **protected**


Methods
-------


### isValid

    boolean Gems_Validate_IPRanges::isValid(mixed $value, $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**


