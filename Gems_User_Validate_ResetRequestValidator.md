Gems_User_Validate_ResetRequestValidator
===============






* Class name: Gems_User_Validate_ResetRequestValidator
* Namespace: 
* This class implements: Zend_Validate_Interface




Properties
----------


### $_message

    private string $_message

The error message



* Visibility: **private**


### $_userSource

    private \Gems_User_Validate_GetUserInterface $_userSource





* Visibility: **private**


### $translate

    private \Zend_Translate $translate





* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_User_Validate_ResetRequestValidator::__construct(\Gems_User_Validate_GetUserInterface $userSource, \Zend_Translate $translate)





* Visibility: **public**


#### Arguments
* $userSource **[Gems_User_Validate_GetUserInterface](Gems_User_Validate_GetUserInterface.md)** - &lt;p&gt;The source for the user&lt;/p&gt;
* $translate **Zend_Translate**



### getMessages

    mixed Gems_User_Validate_ResetRequestValidator::getMessages()





* Visibility: **public**




### isValid

    boolean Gems_User_Validate_ResetRequestValidator::isValid(mixed $value, $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**


