Gems_User_OldStaffUserDefinition
===============

Stub function for 1.4 style users. Tries to upgrade the user to
StaffUser at every opportunity.

Mainly to implement TargetAbstract.


* Class name: Gems_User_OldStaffUserDefinition
* Namespace: 
* Parent class: [Gems_User_UserDefinitionAbstract](Gems_User_UserDefinitionAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $hoursResetKeyIsValid

    protected integer $hoursResetKeyIsValid

The time period in hours a reset key is valid for this definition.



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


Methods
-------


### canResetPassword

    boolean Gems_User_UserDefinitionInterface::canResetPassword(\Gems_User_User $user)

Return true if a password reset key can be created.

Returns the setting for the definition whan no user is passed, otherwise
returns the answer for this specific user.

* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;Optional, the user whose password might change&lt;/p&gt;



### canSetPassword

    boolean Gems_User_UserDefinitionInterface::canSetPassword(\Gems_User_User $user)

Return true if the password can be set.

Returns the setting for the definition whan no user is passed, otherwise
returns the answer for this specific user.

* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;Optional, the user whose password might change&lt;/p&gt;



### getAuthAdapter

    \Zend_Auth_Adapter_Interface Gems_User_UserDefinitionInterface::getAuthAdapter(\Gems_User_User $user, $password)

Returns an initialized \Zend_Auth_Adapter_Interface



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**
* $password **mixed**



### getPasswordResetKey

    string Gems_User_UserDefinitionInterface::getPasswordResetKey(\Gems_User_User $user)

Return a password reset key



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to create a key for.&lt;/p&gt;



### getUserData

    array Gems_User_UserDefinitionInterface::getUserData(string $login_name, integer $organization)

Returns the data for a user object. It may be empty if the user is unknown.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $login_name **string**
* $organization **integer**



### getUserSelect

    \Zend_Db_Select Gems_User_OldStaffUserDefinition::getUserSelect(string $login_name, integer $organization)

Stub to allow subclasses to add fields to the select.



* Visibility: **protected**


#### Arguments
* $login_name **string**
* $organization **integer**



### hashNewPassword

    string Gems_User_OldStaffUserDefinition::hashNewPassword(string $password)

Allow overruling of password hashing.



* Visibility: **protected**


#### Arguments
* $password **string**



### hashPassword

    string Gems_User_OldStaffUserDefinition::hashPassword(string $password)

Allow overruling of password hashing.



* Visibility: **protected**


#### Arguments
* $password **string**



### makeNewStaffUser

    mixed Gems_User_OldStaffUserDefinition::makeNewStaffUser(\Gems_User_User $user, string $password)

Sets the user up as a new staff user



* Visibility: **protected**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**
* $password **string**



### setPassword

    \Gems_User_UserDefinitionInterface Gems_User_UserDefinitionInterface::setPassword(\Gems_User_User $user, string $password)

Set the password, if allowed for this user type.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user whose password to change&lt;/p&gt;
* $password **string**



### getResetKeyDurationInHours

    integer Gems_User_UserDefinitionInterface::getResetKeyDurationInHours()

Returns the number of hours a reset key remains valud



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)




### isStaff

    boolean Gems_User_UserDefinitionInterface::isStaff()

Returns true when users using this definition are staff members.

Used only when the definition does not return a user_staff field.

* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)




### hasPassword

    boolean Gems_User_UserDefinitionInterface::hasPassword(\Gems_User_User $user)

Return true if the user has a password.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to check&lt;/p&gt;


