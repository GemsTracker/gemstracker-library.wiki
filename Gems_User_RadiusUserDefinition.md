Gems_User_RadiusUserDefinition
===============

Delegates authentication to the Radius server

Configuration should be done at organization level, and users should still be
added and created as usual. There is now way of changing the remote password.
It might be possible to show a custom message maybe with a link to the place
where people can change their password in the near future but that is not
planned for now.


* Class name: Gems_User_RadiusUserDefinition
* Namespace: 
* Parent class: [Gems_User_StaffUserDefinition](Gems_User_StaffUserDefinition.md)
* This class implements: [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)




Properties
----------


### $_configModel

    protected \Gems_Model_JoinModel $_configModel





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $translate

    protected \Zend_Translate_Adapter $translate





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $hoursResetKeyIsValid

    protected integer $hoursResetKeyIsValid

The time period in hours a reset key is valid for this definition.



* Visibility: **protected**


Methods
-------


### addConfigFields

    mixed Gems_User_UserDefinitionConfigurableInterface::addConfigFields(\MUtil_Model_ModelAbstract $orgModel)

Appends the needed fields for this config to the $bridge



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)


#### Arguments
* $orgModel **MUtil_Model_ModelAbstract**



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



### getConfigChanged

    mixed Gems_User_UserDefinitionConfigurableInterface::getConfigChanged()

Should return the number of changed records for the save performed



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)




### getConfigModel

    \Gems_Model_JoinModel Gems_User_RadiusUserDefinition::getConfigModel(boolean $valueMask)

Get a model to store the config



* Visibility: **protected**


#### Arguments
* $valueMask **boolean** - &lt;p&gt;MAsk the password or if false decrypt it&lt;/p&gt;



### getPasswordResetKey

    string Gems_User_UserDefinitionInterface::getPasswordResetKey(\Gems_User_User $user)

Return a password reset key



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to create a key for.&lt;/p&gt;



### getUserSelect

    \Zend_Db_Select Gems_User_DbUserDefinitionAbstract::getUserSelect(string $login_name, integer $organization)

A select used by subclasses to add fields to the select.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_User_DbUserDefinitionAbstract](Gems_User_DbUserDefinitionAbstract.md)


#### Arguments
* $login_name **string**
* $organization **integer**



### hasConfig

    boolean Gems_User_UserDefinitionConfigurableInterface::hasConfig()

Do we need to add custom config parameters to use this definition?



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)




### hasPassword

    boolean Gems_User_UserDefinitionInterface::hasPassword(\Gems_User_User $user)

Return true if the user has a password.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user to check&lt;/p&gt;



### loadConfig

    array Gems_User_UserDefinitionConfigurableInterface::loadConfig(array $data)

Handles loading the config for the given data



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)


#### Arguments
* $data **array**



### saveConfig

    array Gems_User_UserDefinitionConfigurableInterface::saveConfig(array $data, array $values)

Handles saving the configvalues in $values using the $data



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionConfigurableInterface](Gems_User_UserDefinitionConfigurableInterface.md)


#### Arguments
* $data **array**
* $values **array**



### setPassword

    \Gems_User_UserDefinitionInterface Gems_User_UserDefinitionInterface::setPassword(\Gems_User_User $user, string $password)

Set the password, if allowed for this user type.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user whose password to change&lt;/p&gt;
* $password **string**



### getUserData

    array Gems_User_UserDefinitionInterface::getUserData(string $login_name, integer $organization)

Returns the data for a user object. It may be empty if the user is unknown.



* Visibility: **public**
* This method is defined by [Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)


#### Arguments
* $login_name **string**
* $organization **integer**



### hashPassword

    string Gems_User_DbUserDefinitionAbstract::hashPassword(string $password)

Allow overruling of password hashing.



* Visibility: **protected**
* This method is defined by [Gems_User_DbUserDefinitionAbstract](Gems_User_DbUserDefinitionAbstract.md)


#### Arguments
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



