Gems_User_Validate_PasswordValidatorAbstract
===============

Performs replacement of standard login failure texts




* Class name: Gems_User_Validate_PasswordValidatorAbstract
* Namespace: 
* This is an **abstract** class
* This class implements: Zend_Validate_Interface




Properties
----------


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


#### Arguments
* $message **string** - &lt;p&gt;Default message for standard login fail.&lt;/p&gt;



### getMessages

    array Gems_User_Validate_PasswordValidatorAbstract::getMessages()

Returns an array of messages that explain why the most recent isValid()
call returned false. The array keys are validation failure message identifiers,
and the array values are the corresponding human-readable message strings.

If isValid() was never called or if the most recent isValid() call
returned true, then this method returns an empty array.

* Visibility: **public**




### setAuthResult

    boolean Gems_User_Validate_PasswordValidatorAbstract::setAuthResult(\Zend_Auth_Result $result)

Set the result for this validator



* Visibility: **protected**


#### Arguments
* $result **Zend_Auth_Result**


