Gems_User_Organization
===============

Contains information on the organization of the current User




* Class name: Gems_User_Organization
* Namespace: 
* Parent class: [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)





Properties
----------


### $_cacheTags

    protected array $_cacheTags = array()

Variable to add tags to the cache for cleanup.



* Visibility: **protected**


### $_noOrganization

    protected array $_noOrganization = array('gor_id_organization' => 1, 'gor_name' => 'NO ORGANIZATION', 'gor_iso_lang' => 'en', 'gor_has_respondents' => 0, 'gor_add_respondents' => 0, 'gor_active' => 0, 'can_access' => array())

The default organization data for 'no organization'.



* Visibility: **protected**


### $basepath

    protected \Gems_Util_BasePath $basepath

Required



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $_data

    protected array $_data

The current data.



* Visibility: **protected**


### $_id

    protected mixed $_id

The id for this data



* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $exists

    public boolean $exists = false

Does this data item exist?



* Visibility: **public**


### $requireArray

    protected boolean $requireArray = true

Return false on checkRegistryRequestsAnswers when the anser is not an array



* Visibility: **protected**


Methods
-------


### allowsRespondentLogin

    boolean Gems_User_Organization::allowsRespondentLogin()

When true respondents of this organization may login



* Visibility: **public**




### applyToMenuSource

    \Gems_Tracker_Token Gems_User_Organization::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from the organization



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### canCreateRespondents

    boolean Gems_User_Organization::canCreateRespondents()

Returns true when this organization has or can have respondents



* Visibility: **public**




### canHaveRespondents

    boolean Gems_User_Organization::canHaveRespondents()

Returns true when this organization has or can have respondents



* Visibility: **public**




### containsCode

    boolean Gems_User_Organization::containsCode(string $checkCode)

Does the code attribute contain this code (with multiple codes seperated by a space)



* Visibility: **public**


#### Arguments
* $checkCode **string**



### exists

    boolean Gems_User_Organization::exists()

Returns true if this is an existing organization



* Visibility: **public**




### get

    mixed Gems_User_Organization::get(string $key, mixed $default)

Returns the $key in organizationData when set otherwise the default value



* Visibility: **public**


#### Arguments
* $key **string**
* $default **mixed**



### getAllowedIpRanges

    string Gems_User_Organization::getAllowedIpRanges()

Get the allowed_ip_ranges attribute.



* Visibility: **public**




### getAllowedOrganizations

    array Gems_User_Organization::getAllowedOrganizations()

Get the organizations this organizations can access.



* Visibility: **public**




### getCreateAccountTemplate

    mixed Gems_User_Organization::getCreateAccountTemplate()





* Visibility: **public**




### getCode

    string Gems_User_Organization::getCode()

Get the code attribute.



* Visibility: **public**




### getContactName

    string Gems_User_Organization::getContactName()

Get the contact name attribute.



* Visibility: **public**




### getEmail

    string Gems_User_Organization::getEmail()

Get the email attribute.



* Visibility: **public**




### getFrom

    string Gems_User_Organization::getFrom()

Returns the from address



* Visibility: **public**




### getId

    integer Gems_User_Organization::getId()

Get the organization id.



* Visibility: **public**




### getLoginUrl

    string Gems_User_Organization::getLoginUrl()

Return org dependent login url



* Visibility: **public**




### getMailFields

    array Gems_User_Organization::getMailFields()

Array of field name => values for sending E-Mail



* Visibility: **public**




### getName

    string Gems_User_Organization::getName()

Get the name of the organization.



* Visibility: **public**




### getResetPasswordTemplate

    integer Gems_User_Organization::getResetPasswordTemplate()

Get the template id for the reset password mail



* Visibility: **public**




### getSignature

    string Gems_User_Organization::getSignature()

Get the signature of the organization.



* Visibility: **public**




### getStyle

    string Gems_User_Organization::getStyle()

Get the style attribute.



* Visibility: **public**




### hasEmail

    boolean Gems_User_Organization::hasEmail()

Has org an email attribute?



* Visibility: **public**




### hasRespondentGroup

    boolean Gems_User_Organization::hasRespondentGroup()

Does this organization have a user group?



* Visibility: **public**




### loadData

    array Gems_Registry_CachedArrayTargetAbstract::loadData(mixed $id)

Load the data when the cache is empty.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $id **mixed**



### getWelcome

    string Gems_User_Organization::getWelcome()

Get the welcome message for the organization.



* Visibility: **public**




### setAsCurrentOrganization

    \Gems_User_Organization Gems_User_Organization::setAsCurrentOrganization()

Set this organization as teh one currently active



* Visibility: **public**




### setHasRespondents

    \Gems_User_Organization Gems_User_Organization::setHasRespondents(integer $userId)

Tell the organization there is at least one respondent attached to it.

Does nothing if this is already known.

* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### __construct

    mixed Gems_Registry_CachedArrayTargetAbstract::__construct(mixed $id)

Creates the object.



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $id **mixed** - &lt;p&gt;Whatever identifies this object.&lt;/p&gt;



### _get

    mixed Gems_Registry_CachedArrayTargetAbstract::_get(string $name)

isset() safe array access helper function.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**



### _getCacheId

    string Gems_Registry_CachedArrayTargetAbstract::_getCacheId()

Get the cacheId for the organization



* Visibility: **private**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### _has

    boolean Gems_Registry_CachedArrayTargetAbstract::_has(string $name)

array access test helper function.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**



### _set

    \Gems_Registry_CachedArrayTargetAbstract Gems_Registry_CachedArrayTargetAbstract::_set(string $name, mixed $value)

Changes a value and signals the cache.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**
* $value **mixed**



### checkRegistryRequestsAnswers

    boolean Gems_Registry_CachedArrayTargetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### invalidateCache

    \Gems_User_Organization Gems_Registry_CachedArrayTargetAbstract::invalidateCache()

Empty the cache of the organization



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


