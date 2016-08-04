Gems_User_PasswordChecker
===============






* Class name: Gems_User_PasswordChecker
* Namespace: 
* Parent class: MUtil_Registry_TargetAbstract





Properties
----------


### $_errors

    protected array $_errors = array()





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $cache

    protected \Zend_Cache $cache





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $user

    protected \Gems_User_User $user





* Visibility: **protected**


Methods
-------


### _addError

    mixed Gems_User_PasswordChecker::_addError(\type $errorMsg)





* Visibility: **protected**


#### Arguments
* $errorMsg **type**



### capsCount

    mixed Gems_User_PasswordChecker::capsCount(mixed $parameter, string $password)

Test the password for minimum number of upper case characters.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### inPasswordList

    mixed Gems_User_PasswordChecker::inPasswordList(string $parameter, string $password)

Tests if the password appears on a (weak) password list. The list should
be a simpe newline separated list of (lowercase) passwords.



* Visibility: **protected**


#### Arguments
* $parameter **string** - &lt;p&gt;Filename of the password list, relative to APPLICATION_PATH&lt;/p&gt;
* $password **string** - &lt;p&gt;The password&lt;/p&gt;



### lowerCount

    mixed Gems_User_PasswordChecker::lowerCount(mixed $parameter, string $password)

Test the password for minimum number of lower case characters.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### maxAge

    mixed Gems_User_PasswordChecker::maxAge(mixed $parameter, string $password)

Test the password for maximum age (in days).



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### minLength

    mixed Gems_User_PasswordChecker::minLength(mixed $parameter, string $password)

Test the password for minimum length.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### notAlphaCount

    mixed Gems_User_PasswordChecker::notAlphaCount(mixed $parameter, string $password)

Test the password for minimum number non letter characters.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### notAlphaNumCount

    mixed Gems_User_PasswordChecker::notAlphaNumCount(mixed $parameter, string $password)

Test the password for minimum number not alphanumeric characters.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### notTheName

    mixed Gems_User_PasswordChecker::notTheName(mixed $parameter, string $password)

The password should not contain the name of the user or the login name.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### numCount

    mixed Gems_User_PasswordChecker::numCount(mixed $parameter, string $password)

Test the password for minimum number of numeric characters.



* Visibility: **protected**


#### Arguments
* $parameter **mixed**
* $password **string**



### reportPasswordWeakness

    mixed Gems_User_PasswordChecker::reportPasswordWeakness(\Gems_User_User $user, string $password, array $codes)

Check for password weakness.



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**
* $password **string** - &lt;p&gt;Or null when you want a report on all the rules for this password.&lt;/p&gt;
* $codes **array** - &lt;p&gt;An array of code names that identify rules that should be used only for those codes.&lt;/p&gt;


