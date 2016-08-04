Gems_User_Validate_GetUserPasswordValidator
===============

Performs replacement of standard login failure texts




* Class name: Gems_User_Validate_GetUserPasswordValidator
* Namespace: 
* Parent class: [Gems_User_Validate_PasswordValidatorAbstract](Gems_User_Validate_PasswordValidatorAbstract.md)





Properties
----------


### $_userSource

    private \Gems_User_Validate_GetUserInterface $_userSource





* Visibility: **private**


### $_authResult

    private \Zend_Auth_Result $_authResult = null





* Visibility: **private**


### $_message

    private string $_message

Default message for standard login fail.



* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_User_Validate_PasswordValidatorAbstract::__construct(string $message)





* Visibility: **public**
* This method is defined by [Gems_User_Validate_PasswordValidatorAbstract](Gems_User_Validate_PasswordValidatorAbstract.md)


#### Arguments
* $message **string** - &lt;p&gt;Default message for standard login fail.&lt;/p&gt;



### isValid

    boolean Gems_User_Validate_GetUserPasswordValidator::isValid(mixed $value, $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**



### getMessages

    array Gems_User_Validate_PasswordValidatorAbstract::getMessages()

Returns an array of messages that explain why the most recent isValid()
call returned false. The array keys are validation failure message identifiers,
and the array values are the corresponding human-readable message strings.

If isValid() was never called or if the most recent isValid() call
returned true, then this method returns an empty array.

* Visibility: **public**
* This method is defined by [Gems_User_Validate_PasswordValidatorAbstract](Gems_User_Validate_PasswordValidatorAbstract.md)




### setAuthResult

    boolean Gems_User_Validate_PasswordValidatorAbstract::setAuthResult(\Zend_Auth_Result $result)

Set the result for this validator



* Visibility: **protected**
* This method is defined by [Gems_User_Validate_PasswordValidatorAbstract](Gems_User_Validate_PasswordValidatorAbstract.md)


#### Arguments
* $result **Zend_Auth_Result**


