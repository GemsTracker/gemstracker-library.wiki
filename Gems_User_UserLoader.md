Gems_User_UserLoader
===============

Loads users.

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_User_UserLoader
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)



Constants
----------


### SYSTEM_NO_ORG

    const SYSTEM_NO_ORG = -1





### SYSTEM_USER_ID

    const SYSTEM_USER_ID = 1





### USER_CONSOLE

    const USER_CONSOLE = 'ConsoleUser'





### USER_NOLOGIN

    const USER_NOLOGIN = 'NoLogin'





### USER_OLD_STAFF

    const USER_OLD_STAFF = 'OldStaffUser'





### USER_PROJECT

    const USER_PROJECT = 'ProjectUser'





### USER_RESPONDENT

    const USER_RESPONDENT = 'RespondentUser'





### USER_STAFF

    const USER_STAFF = 'StaffUser'





Properties
----------


### $allowLoginOnOtherOrganization

    public boolean $allowLoginOnOtherOrganization = false

When true a user is allowed to login to a different organization than the
one that provides an account. See GetUserClassSelect for the possible options
but be aware that duplicate accounts could lead to problems. To avoid
problems you can always use the organization switch AFTER login.



* Visibility: **public**


### $allowLoginOnWithoutOrganization

    public boolean $allowLoginOnWithoutOrganization = false

When true a user is allowed to login without specifying an organization
See GetUserClassSelect for the possible options
but be aware that duplicate accounts could lead to problems. To avoid
problems you can always use the organization switch AFTER login.



* Visibility: **public**


### $allowRespondentEmailLogin

    public boolean $allowRespondentEmailLogin = false

When true Respondent members can use their e-mail address as login name



* Visibility: **public**


### $allowStaffEmailLogin

    public boolean $allowStaffEmailLogin = false

When true Staff members can use their e-mail address as login name



* Visibility: **public**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $session

    protected \Zend_Session_Namespace $session





* Visibility: **protected**


### $translate

    protected \Zend_Translate_Adapter $translate





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser

There can be only one, current user that is.



* Visibility: **protected**
* This property is **static**.


### $_dirs

    protected array $_dirs

The prefix/path location to look for classes.

The standard value is
- <Project_name> => application/classes
- Gems => library/Gems/classes

But an alternative could be:
- Demopulse => application/classes
- Pulse => application/classes
- Gems => library/Gems/classes

* Visibility: **protected**


### $_loader

    protected \MUtil_Loader_PluginLoader $_loader





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Loader_TargetLoaderAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### createUser

    \Gems_User_User Gems_User_UserLoader::createUser(string $login_name, integer $organization, string $userClassName, integer $userId)

Returns a user object, that may be empty if no user exist.



* Visibility: **public**


#### Arguments
* $login_name **string**
* $organization **integer**
* $userClassName **string**
* $userId **integer** - &lt;p&gt;The person creating the user.&lt;/p&gt;



### ensureDefaultUserValues

    array Gems_User_UserLoader::ensureDefaultUserValues(array $values, \Gems_User_UserDefinitionInterface $definition, string $defName)

Makes sure default values are set for a user



* Visibility: **public**


#### Arguments
* $values **array**
* $definition **[Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)**
* $defName **string** - &lt;p&gt;Optional&lt;/p&gt;



### getAvailableRespondentDefinitions

    array Gems_User_UserLoader::getAvailableRespondentDefinitions()

Get userclass / description array of available UserDefinitions for respondents



* Visibility: **public**




### getAvailableStaffDefinitions

    array Gems_User_UserLoader::getAvailableStaffDefinitions()

Get userclass / description array of available UserDefinitions for staff



* Visibility: **public**




### getChangePasswordForm

    \Gems_User_Form_ChangePasswordForm Gems_User_UserLoader::getChangePasswordForm(\Gems_user_User $user, mixed $args_array)

Returns a change password form for this user



* Visibility: **public**


#### Arguments
* $user **Gems_user_User**
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for LoginForm initiation.&lt;/p&gt;



### getCurrentUser

    \Gems_User_User Gems_User_UserLoader::getCurrentUser()

Get the currently loggin in user



* Visibility: **public**




### getLayeredLoginForm

    \Gems_User_Form_LayeredLoginForm Gems_User_UserLoader::getLayeredLoginForm(mixed $args_array)

Returns a layered login form where user first selects a top organization and then a
child organization



* Visibility: **public**


#### Arguments
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for LoginForm initiation.&lt;/p&gt;



### getLoginForm

    \Gems_User_Form_LoginForm Gems_User_UserLoader::getLoginForm(mixed $args_array)

Returns a login form



* Visibility: **public**


#### Arguments
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for LoginForm initiation.&lt;/p&gt;



### getOrganization

    \Gems_User_Organization Gems_User_UserLoader::getOrganization(integer $organizationId)

Returns an organization object, initiated from the database or from
self::$_noOrganization when the database does not yet exist.



* Visibility: **public**


#### Arguments
* $organizationId **integer** - &lt;p&gt;Optional, uses current user or url when empty&lt;/p&gt;



### getOrganizationIdByUrl

    integer Gems_User_UserLoader::getOrganizationIdByUrl()

Returns the current organization according to the current site url.



* Visibility: **public**




### getPasswordChecker

    \Gems_User_PasswordChecker Gems_User_UserLoader::getPasswordChecker()

Get password weakness checker.



* Visibility: **public**




### getResetRequestForm

    \Gems_User_Form_ResetRequestForm Gems_User_UserLoader::getResetRequestForm(mixed $args_array)

Returns a reset form for handling both the incoming request and the outgoing reset request



* Visibility: **public**


#### Arguments
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for LoginForm initiation.&lt;/p&gt;



### getUser

    \Gems_User_User Gems_User_UserLoader::getUser(string $login_name, integer $currentOrganization)

Returns a user object, that may be empty if no user exist.



* Visibility: **public**


#### Arguments
* $login_name **string**
* $currentOrganization **integer**



### getUserByResetKey

    \Gems_User_User Gems_User_UserLoader::getUserByResetKey(string $resetKey)

Get the user having the reset key specified



* Visibility: **public**


#### Arguments
* $resetKey **string**



### getUserByStaffId

    \Gems_User_User Gems_User_UserLoader::getUserByStaffId(integer $staff_id)

Get a staff user using the $staff_id



* Visibility: **public**


#### Arguments
* $staff_id **integer**



### getUserClass

    \Gems_User_User Gems_User_UserLoader::getUserClass(string $login_name, integer $organization)

Returns the name of the user definition class of this user.



* Visibility: **protected**


#### Arguments
* $login_name **string**
* $organization **integer**



### getUserClassSelect

    \Zend_Db_Select Gems_User_UserLoader::getUserClassSelect(string $login_name, integer $organization)

Returns a select statement to find a corresponding user.



* Visibility: **protected**


#### Arguments
* $login_name **string**
* $organization **integer**



### getUserDefinition

    \Gems_User_UserDefinitionInterface Gems_User_UserLoader::getUserDefinition(string $userClassName)

Retrieve a userdefinition, so we can check it's capabilities without
instantiating a user.



* Visibility: **public**


#### Arguments
* $userClassName **string**



### isProjectUser

    boolean Gems_User_UserLoader::isProjectUser(string $login_name)

Check: is this user the super user defined
in project.ini?



* Visibility: **protected**


#### Arguments
* $login_name **string**



### loadUser

    \Gems_User_User Gems_User_UserLoader::loadUser(string $defName, integer $userOrganization, string $userName)

Returns a loaded user object



* Visibility: **protected**


#### Arguments
* $defName **string**
* $userOrganization **integer**
* $userName **string**



### reportPasswordWeakness

    mixed Gems_User_UserLoader::reportPasswordWeakness(\Gems_User_User $user, string $password)

Check for password weakness.



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)** - &lt;p&gt;The user for e.g. name checks&lt;/p&gt;
* $password **string** - &lt;p&gt;Or null when you want a report on all the rules for this password.&lt;/p&gt;



### setCurrentUser

    \Gems_User_UserLoader Gems_User_UserLoader::setCurrentUser(\Gems_User_User $user)

Sets a new user as the current user.



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**



### unsetCurrentUser

    \Gems_User_UserLoader Gems_User_UserLoader::unsetCurrentUser()

Removes the current user



* Visibility: **public**




### afterRegistry

    void Gems_Loader_TargetLoaderAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### answerRegistryRequest

    boolean Gems_Loader_TargetLoaderAbstract::answerRegistryRequest(string $name, mixed $resource)

Allows the loader to set resources.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of resource to set&lt;/p&gt;
* $resource **mixed** - &lt;p&gt;The resource.&lt;/p&gt;



### filterRequestNames

    boolean Gems_Loader_TargetLoaderAbstract::filterRequestNames(string $name)

Filters the names that should not be requested.

Can be overriden.

* Visibility: **protected**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string**



### getRegistryRequests

    array Gems_Loader_TargetLoaderAbstract::getRegistryRequests()

Allows the loader to know the resources to set.

Returns those object variables defined by the subclass but not at the level of this definition.

Can be overruled.

* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



### __get

    mixed Gems_Loader_LoaderAbstract::__get($name)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **mixed**



### _cascadedDirs

    array Gems_Loader_LoaderAbstract::_cascadedDirs(array $dirs, string $cascade, boolean $fullClassnameFallback)

Add a subdirectory / sub name to a list of class load paths



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $dirs **array** - &lt;p&gt;prefix =&gt; path&lt;/p&gt;
* $cascade **string** - &lt;p&gt;The sub directories to cascade to&lt;/p&gt;
* $fullClassnameFallback **boolean** - &lt;p&gt;Allows full class name specification instead of just plugin name part&lt;/p&gt;



### _getClass

    mixed Gems_Loader_LoaderAbstract::_getClass(string $name, string $className, array $arguments)

Returns $this->$name, creating the item if it does not yet exist.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The $name of the variable to store this object in.&lt;/p&gt;
* $className **string** - &lt;p&gt;Class name or null if the same as $name, prepending $this-&gt;_dirs.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### _loadClass

    mixed Gems_Loader_LoaderAbstract::_loadClass(string $name, boolean $create, array $arguments)

Create or loads the class. When only loading, this function returns a StaticCall object that
can be invoked lazely.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The class name, minus the part in $this-&gt;_dirs.&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create the object, or only when an \MUtil_Registry_TargetInterface instance.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### addPrefixPath

    \Gems_Loader_LoaderAbstract Gems_Loader_LoaderAbstract::addPrefixPath(string $prefix, $path, boolean $prepend)

Add prefixed paths to the registry of paths



* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $prefix **string**
* $path **mixed**
* $prepend **boolean** - &lt;p&gt;Put path at the beginning of the stack (has no effect when prefix / dir already set)&lt;/p&gt;


