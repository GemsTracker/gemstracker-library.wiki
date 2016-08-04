Gems_User_Validate_NewPasswordValidator
===============






* Class name: Gems_User_Validate_NewPasswordValidator
* Namespace: 
* This class implements: Zend_Validate_Interface




Properties
----------


### $_report

    private array $_report

The reported problems with the password.



* Visibility: **private**


### $_user

    private \Gems_User_User $_user





* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_User_Validate_NewPasswordValidator::__construct(\Gems_User_User $user)





* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to check&lt;/p&gt;



### isValid

    boolean Gems_User_Validate_NewPasswordValidator::isValid(mixed $value, $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**



### getMessages

    array Gems_User_Validate_NewPasswordValidator::getMessages()

Returns an array of messages that explain why the most recent isValid()
call returned false. The array keys are validation failure message identifiers,
and the array values are the corresponding human-readable message strings.

If isValid() was never called or if the most recent isValid() call
returned true, then this method returns an empty array.

* Visibility: **public**



