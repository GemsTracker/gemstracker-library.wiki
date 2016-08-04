Gems_Util_DbLookup
===============

Lookup global information from the database, allowing for project specific overrides




* Class name: Gems_Util_DbLookup
* Namespace: 
* Parent class: [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)





Properties
----------


### $acl

    protected \Zend_Acl $acl





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $source

    protected \MUtil_Registry_Source $source





* Visibility: **protected**


Methods
-------


### getActiveOrganizations

    array Gems_Util_DbLookup::getActiveOrganizations()

Retrieve a list of orgid/name pairs



* Visibility: **public**




### getActiveStaff

    array Gems_Util_DbLookup::getActiveStaff()

Return key/value pairs of all active staff members



* Visibility: **public**




### getActiveStaffGroups

    array Gems_Util_DbLookup::getActiveStaffGroups()

Return key/value pairs of all active staff groups



* Visibility: **public**




### getActiveStaffRoles

    array Gems_Util_DbLookup::getActiveStaffRoles()

Return key/value pairs of all active staff groups



* Visibility: **public**




### getAllowedRespondentGroups

    array Gems_Util_DbLookup::getAllowedRespondentGroups()

Retrieve an array of groups the user is allowed to assign: his own group and all groups
he inherits rights from



* Visibility: **public**




### getAllowedStaffGroups

    array Gems_Util_DbLookup::getAllowedStaffGroups()

Retrieve an array of groups the user is allowed to assign: his own group and all groups
he inherits rights from



* Visibility: **public**




### getCommTemplates

    array Gems_Util_DbLookup::getCommTemplates($mailTarget)

Return the available Comm templates.



* Visibility: **public**


#### Arguments
* $mailTarget **mixed**



### getDefaultGroup

    mixed Gems_Util_DbLookup::getDefaultGroup()





* Visibility: **public**




### getFilterForMailJob

    array Gems_Util_DbLookup::getFilterForMailJob(array $job)

Get the filter to use on the tokenmodel when working with a mailjob.



* Visibility: **public**


#### Arguments
* $job **array**



### getGroups

    array Gems_Util_DbLookup::getGroups()

The active groups



* Visibility: **public**




### getOrganizations

    array Gems_Util_DbLookup::getOrganizations()

Get all active organizations



* Visibility: **public**




### getOrganizationsByCode

    array Gems_Util_DbLookup::getOrganizationsByCode(string $code)

Get all organizations that share a given code

On empty this will return all organizations

* Visibility: **public**


#### Arguments
* $code **string**



### getOrganizationsForLogin

    array Gems_Util_DbLookup::getOrganizationsForLogin()

Returns a list of the organizations where users can login.



* Visibility: **public**




### getOrganizationsWithRespondents

    array Gems_Util_DbLookup::getOrganizationsWithRespondents()

Returns a list of the organizations that have respondents.



* Visibility: **public**




### getPatientNr

    string Gems_Util_DbLookup::getPatientNr(integer $respondentId, integer $organizationId)

Find the patient nr corresponding to this respondentId / Orgid combo



* Visibility: **public**


#### Arguments
* $respondentId **integer**
* $organizationId **integer**



### getRespondentId

    integer Gems_Util_DbLookup::getRespondentId(string $patientId, integer $organizationId)

Find the respondent id corresponding to this patientNr / Orgid combo



* Visibility: **public**


#### Arguments
* $patientId **string**
* $organizationId **integer**



### getRespondentIdAndName

    array Gems_Util_DbLookup::getRespondentIdAndName(string $patientId, integer $organizationId)

Find the respondent id name corresponding to this patientNr / Orgid combo



* Visibility: **public**


#### Arguments
* $patientId **string**
* $organizationId **integer**



### getRoles

    array Gems_Util_DbLookup::getRoles()

Returns the roles in the acl



* Visibility: **public**




### getRolesByPrivilege

    array Gems_Util_DbLookup::getRolesByPrivilege($privilege)

Returns the roles in the acl with the privilege



* Visibility: **public**


#### Arguments
* $privilege **mixed**



### getRoundsForExport

    array Gems_Util_DbLookup::getRoundsForExport(integer $trackId, integer $surveyId)

Get all round descriptions for exported



* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;Optional track id&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Optional survey id&lt;/p&gt;



### getStaff

    array Gems_Util_DbLookup::getStaff()

Return key/value pairs of all staff members, currently active or not



* Visibility: **public**




### getStaffGroups

    array Gems_Util_DbLookup::getStaffGroups()

Return key/value pairs of all staff groups, including not active



* Visibility: **public**




### getSurveysForExport

    array Gems_Util_DbLookup::getSurveysForExport(integer $trackId, $roundDescription, $flat)

Get all surveys that can be exported

For export not only active surveys should be returned, but all surveys that can be exported.
As this depends on the kind of source used it is in this method so projects can change to
adapt to their own sources.

* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;Optional track id&lt;/p&gt;
* $roundDescription **mixed**
* $flat **mixed**



### getUserConsents

    array Gems_Util_DbLookup::getUserConsents()





* Visibility: **public**




### __get

    \MUtil_Lazy_Call Gems\Util\UtilAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $name **string**



### _getObjectsAllCached

    array Gems\Util\UtilAbstract::_getObjectsAllCached(string $cacheId, object $object, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache into objects



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $object **object** - &lt;p&gt;The object to put the data in&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectAllCached

    array Gems\Util\UtilAbstract::_getSelectAllCached(string $cacheId, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectPairsCached

    array Gems\Util\UtilAbstract::_getSelectPairsCached(string $cacheId, mixed $sql, array $binds, mixed $tags, string $sort)

Utility function for loading a query paired from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectPairsProcessedCached

    array Gems\Util\UtilAbstract::_getSelectPairsProcessedCached(string $cacheId, mixed $sql, callable $function, array $binds, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectProcessedCached

    array Gems\Util\UtilAbstract::_getSelectProcessedCached(string $cacheId, mixed $sql, callable $function, string $keyField, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $keyField **string** - &lt;p&gt;The field containing the key for each row&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _sortResult

    mixed Gems\Util\UtilAbstract::_sortResult(array $result, \Gems\Util\strng $sort)

Sort the array using the specified sort function



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $result **array**
* $sort **Gems\Util\strng**



### cleanupForCacheId

    string Gems\Util\UtilAbstract::cleanupForCacheId(string $cacheId)

Cleans up everything to a save cacheId



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string**


