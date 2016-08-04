Gems_Roles
===============

This is the generic Roles class

It loads the ACL in two stages when there is no db present, otherwise it just loads from the db:

1. $this->loadDefaultRoles()
2. $this->loadDefaultPrivileges()
Normally you should not touch this to make upgrading easier


* Class name: Gems_Roles
* Namespace: 





Properties
----------


### $_cache

    protected \Zend_Cache_Core $_cache = null





* Visibility: **protected**


### $_cacheid

    protected string $_cacheid = 'gems_acl'

The id used in the cache



* Visibility: **protected**


### $_acl

    protected \MUtil_Acl $_acl





* Visibility: **protected**


### $_instanceOfSelf

    private \Gems_Roles $_instanceOfSelf





* Visibility: **private**
* This property is **static**.


### $_roleTranslations

    private array $_roleTranslations = array()

Needed for being able to store role id's instead of role names in the db



* Visibility: **private**


Methods
-------


### __call

    mixed Gems_Roles::__call(\stringethod $method, mixed $args)

Pass any strange call to \MUtil_Acl



* Visibility: **public**


#### Arguments
* $method **stringethod**
* $args **mixed**



### __construct

    mixed Gems_Roles::__construct(mixed $cache)





* Visibility: **public**


#### Arguments
* $cache **mixed** - &lt;p&gt;\Zend_Cache_Core or \GemsEscort&lt;/p&gt;



### _deleteCache

    mixed Gems_Roles::_deleteCache()

Empty this cache instance



* Visibility: **private**




### _expandRole

    mixed Gems_Roles::_expandRole(array $roleList, string $roleName, $depth)

Recursively expands roles into \Zend_Acl_Role objects



* Visibility: **private**


#### Arguments
* $roleList **array**
* $roleName **string**
* $depth **mixed**



### _initAcl

    mixed Gems_Roles::_initAcl()

Reset de ACL en bouw opnieuw op



* Visibility: **private**




### _save

    mixed Gems_Roles::_save()

Save to cache



* Visibility: **private**




### build

    void Gems_Roles::build()

Maak een nieuwe ACL aan, omdat de cache verlopen is, of omdat de acl gewijzigd is.



* Visibility: **public**




### getAcl

    \MUtil_Acl Gems_Roles::getAcl()





* Visibility: **public**




### getInstance

    \Gems_Roles Gems_Roles::getInstance()

Static acces function



* Visibility: **public**
* This method is **static**.




### load

    mixed Gems_Roles::load()

Load the ACL values either from the cache or from build()



* Visibility: **public**




### loadDbAcl

    mixed Gems_Roles::loadDbAcl()

Load access control list from db



* Visibility: **public**




### loadDefaultPrivileges

    mixed Gems_Roles::loadDefaultPrivileges()





* Visibility: **public**




### loadDefaultRoles

    mixed Gems_Roles::loadDefaultRoles()





* Visibility: **public**




### setCache

    mixed Gems_Roles::setCache(mixed $cache)





* Visibility: **public**


#### Arguments
* $cache **mixed**



### translateToRoleIds

    array Gems_Roles::translateToRoleIds(mixed $roles)

Translate all string role id's to numeric role ids



* Visibility: **public**


#### Arguments
* $roles **mixed** - &lt;p&gt;string or array&lt;/p&gt;



### translateToRoleNames

    array Gems_Roles::translateToRoleNames(mixed $roles)

Translate all numeric role id's to string names



* Visibility: **public**


#### Arguments
* $roles **mixed** - &lt;p&gt;string or array&lt;/p&gt;


