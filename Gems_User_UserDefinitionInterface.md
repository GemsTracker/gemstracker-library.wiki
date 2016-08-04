Gems_User_UserDefinitionInterface
===============






* Interface name: Gems_User_UserDefinitionInterface
* Namespace: 
* This is an **interface**






Methods
-------


### canResetPassword

    boolean Gems_User_UserDefinitionInterface::canResetPassword(\Gems_User_User $user)

Return true if a password reset key can be created.

Returns the setting for the definition whan no user is passed, otherwise
returns the answer for this specific user.

* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;Optional, the user whose password might change&lt;/p&gt;



### canSetPassword

    boolean Gems_User_UserDefinitionInterface::canSetPassword(\Gems_User_User $user)

Return true if the password can be set.

Returns the setting for the definition whan no user is passed, otherwise
returns the answer for this specific user.

* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;Optional, the user whose password might change&lt;/p&gt;



### getAuthAdapter

    \Zend_Auth_Adapter_Interface Gems_User_UserDefinitionInterface::getAuthAdapter(\Gems_User_User $user, $password)

Returns an initialized \Zend_Auth_Adapter_Interface



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**
* $password **mixed**



### getPasswordResetKey

    string Gems_User_UserDefinitionInterface::getPasswordResetKey(\Gems_User_User $user)

Return a password reset key



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to create a key for.&lt;/p&gt;



### getResetKeyDurationInHours

    integer Gems_User_UserDefinitionInterface::getResetKeyDurationInHours()

Returns the number of hours a reset key remains valud



* Visibility: **public**




### getUserData

    array Gems_User_UserDefinitionInterface::getUserData(string $login_name, integer $organization)

Returns the data for a user object. It may be empty if the user is unknown.



* Visibility: **public**


#### Arguments
* $login_name **string**
* $organization **integer**



### isStaff

    boolean Gems_User_UserDefinitionInterface::isStaff()

Returns true when users using this definition are staff members.

Used only when the definition does not return a user_staff field.

* Visibility: **public**




### hasPassword

    boolean Gems_User_UserDefinitionInterface::hasPassword(\Gems_User_User $user)

Return true if the user has a password.



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to check&lt;/p&gt;



### setPassword

    \Gems_User_UserDefinitionInterface Gems_User_UserDefinitionInterface::setPassword(\Gems_User_User $user, string $password)

Set the password, if allowed for this user type.



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user whose password to change&lt;/p&gt;
* $password **string**


