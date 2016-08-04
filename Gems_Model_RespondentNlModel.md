Gems_Model_RespondentNlModel
===============

Class containing the Netherlands specific model extensions.

Extend your project specific RespondentModel from this model to make it go Dutch.


* Class name: Gems_Model_RespondentNlModel
* Namespace: 
* Parent class: [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)



Constants
----------


### SSN_HASH

    const SSN_HASH = 1





### SSN_HIDE

    const SSN_HIDE = 2





### SSN_OPEN

    const SSN_OPEN = 4





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $hashAlgorithm

    public integer $hashAlgorithm = 'sha512'

Determines the algorithm used to hash the social security number

Can be changed is derived classes, set to null to use old md5() method

* Visibility: **public**


### $hashSsn

    public integer $hashSsn = self::SSN_HASH

Determines how the social security number is stored.

Can be changed is derived classes.

* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $loginCheck

    protected boolean $loginCheck = false

Should the logincheck be added automatically



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $view

    public \Zend_View $view





* Visibility: **public**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


Methods
-------


### applyDetailSettings

    \Gems_Model_RespondentModel Gems_Model_RespondentModel::applyDetailSettings()

Set those settings needed for the detailed display



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### applyEditSettings

    \Gems_Model_RespondentModel Gems_Model_RespondentModel::applyEditSettings(boolean $create)

Set those values needed for editing



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $create **boolean** - &lt;p&gt;True when creating&lt;/p&gt;



### setDutchSsn

    mixed Gems_Model_RespondentNlModel::setDutchSsn(\MUtil_Model_ModelAbstract $model, \Zend_Translate_Adapter $translator, string $fieldName)

Set the field values for a dutch social security number



* Visibility: **public**
* This method is **static**.


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $translator **Zend_Translate_Adapter**
* $fieldName **string**



### setDutchZipcode

    mixed Gems_Model_RespondentNlModel::setDutchZipcode(\MUtil_Model_ModelAbstract $model, \Zend_Translate_Adapter $translator, string $fieldName)

Set the field values for a dutch zipcode



* Visibility: **public**
* This method is **static**.


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $translator **Zend_Translate_Adapter**
* $fieldName **string**



### __construct

    mixed Gems_Model_JoinModel::__construct(string $name, string $startTable, string $fieldPrefix, mixed $saveable)

Create a model that joins two or more tables



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $name **string** - &lt;p&gt;A name for the model&lt;/p&gt;
* $startTable **string** - &lt;p&gt;The base table for the model&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### _checkFilterUsed

    array Gems_Model_RespondentModel::_checkFilterUsed(mixed $filter)

Add an organization filter if it wasn't specified in the filter.

Checks the filter on sematic correctness and replaces the text seacrh filter
with the real filter.

* Visibility: **protected**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $filter **mixed** - &lt;p&gt;True for the filter stored in this model or a filter array&lt;/p&gt;



### addLoginCheck

    \Gems_Model_RespondentModel Gems_Model_RespondentModel::addLoginCheck()

Add the table and field to check for respondent login checks



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### addNameToModel

    mixed Gems_Model_RespondentModel::addNameToModel(\Gems_Model_JoinModel $model, string $label)

Add the respondent name as a caclulated field to the model



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $model **[Gems_Model_JoinModel](Gems_Model_JoinModel.md)**
* $label **string**



### afterRegistry

    void Gems_Model_JoinModel::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.

This function is no needed if the classes are setup correctly

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




### applyBrowseSettings

    \Gems_Model_RespondentModel Gems_Model_RespondentModel::applyBrowseSettings()

Set those settings needed for the browse display



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### applyHash

    mixed Gems_Model_RespondentModel::applyHash(string $filterValue, string $filterKey)

Apply hash function for array_walk_recursive in _checkFilterUsed()



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $filterValue **string**
* $filterKey **string**



### copyKeys

    mixed Gems_Model_RespondentModel::copyKeys($reset)





* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $reset **mixed**



### countTracks

    boolean Gems_Model_RespondentModel::countTracks(string $patientId, integer $organizationId, integer $respondentId, boolean $active)

Count the number of tracks the respondent has for this organization



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $patientId **string** - &lt;p&gt;Can be empty if $respondentId is passed&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;When null looks at all organizations&lt;/p&gt;
* $respondentId **integer** - &lt;p&gt;Pass when at hand, is looked up otherwise&lt;/p&gt;
* $active **boolean** - &lt;p&gt;When true only tracks with a success code are returned&lt;/p&gt;



### getChangersList

    array Gems_Model_RespondentModel::getChangersList()

Return a list of those who could be on the created_by, changed_by or opened_by fields



* Visibility: **protected**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### getReceptionCode

    string Gems_Model_RespondentModel::getReceptionCode(string $patientId, integer $organizationId, integer $respondentId)

Get the current reception code for a respondent



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $patientId **string** - &lt;p&gt;Can be empty if $respondentId is passed&lt;/p&gt;
* $organizationId **integer**
* $respondentId **integer** - &lt;p&gt;Pass when at hand, is looked up otherwise&lt;/p&gt;



### getRespondentTracksModel

    \Gems_Model_JoinModel Gems_Model_RespondentModel::getRespondentTracksModel()

Create a database model for retrieving the respondent tracks



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### hasTracks

    boolean Gems_Model_RespondentModel::hasTracks(string $patientId, integer $organizationId, integer $respondentId, boolean $active)

Has the respondent tracks



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $patientId **string** - &lt;p&gt;Can be empty if $respondentId is passed&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;When null looks at all organizations&lt;/p&gt;
* $respondentId **integer** - &lt;p&gt;Pass when at hand, is looked up otherwise&lt;/p&gt;
* $active **boolean** - &lt;p&gt;When true we look only for tracks with a success code&lt;/p&gt;



### hideSSN

    string Gems_Model_RespondentModel::hideSSN(mixed $value, boolean $isNew, string $name, array $context, $isPost)

Return a hashed version of the input value.



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;
* $isPost **mixed**



### isMultiOrganization

    boolean Gems_Model_RespondentModel::isMultiOrganization()

True when the default filter can contain multiple organizations



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)




### save

    array Gems_Model_RespondentModel::save(array $newValues, array $filter, array $saveTables)

Save a single model item.



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $newValues **array** - &lt;p&gt;The values to store for a single model item.&lt;/p&gt;
* $filter **array** - &lt;p&gt;If the filter contains old key values these are used
to decide on update versus insert.&lt;/p&gt;
* $saveTables **array**



### saveSSN

    string Gems_Model_RespondentModel::saveSSN(mixed $value, boolean $isNew, string $name, array $context)

Return a hashed version of the input value.



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### setReceptionCode

    \Gems_Util_ReceptionCode Gems_Model_RespondentModel::setReceptionCode(string $patientId, integer $organizationId, string $newCode, integer $respondentId, string $oldCode)

Set the reception code for a respondent and cascade non-success codes to the
tracks / surveys.



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $patientId **string** - &lt;p&gt;Can be empty if $respondentId is passed&lt;/p&gt;
* $organizationId **integer**
* $newCode **string** - &lt;p&gt;String or \Gems_Util_ReceptionCode&lt;/p&gt;
* $respondentId **integer** - &lt;p&gt;Pass when at hand, is looked up otherwise&lt;/p&gt;
* $oldCode **string** - &lt;p&gt;Pass when at hand as tring or \Gems_Util_ReceptionCode, is looked up otherwise&lt;/p&gt;



### whenSSN

    boolean Gems_Model_RespondentModel::whenSSN(mixed $value, boolean $isNew, string $name, array $context)

Return a hashed version of the input value.



* Visibility: **public**
* This method is defined by [Gems_Model_RespondentModel](Gems_Model_RespondentModel.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### applyParameters

    array Gems_Model_HiddenOrganizationModel::applyParameters(array $parameters, boolean $includeNumericFilters)

Stores the fields that can be used for sorting or filtering in the
sort / filter objects attached to this model.



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)


#### Arguments
* $parameters **array**
* $includeNumericFilters **boolean** - &lt;p&gt;When true numeric filter keys (0, 1, 2...) are added to the filter as well&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Model_HiddenOrganizationModel::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### getCurrentOrganization

    integer Gems_Model_HiddenOrganizationModel::getCurrentOrganization()

The current organization id of the current user



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### getKeyRef

    array Gems_Model_HiddenOrganizationModel::getKeyRef(mixed $forData, array $href, $organizationInKey)

Return an identifier the item specified by $forData

basically transforms the fieldnames ointo oan IDn => value array

* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)


#### Arguments
* $forData **mixed** - &lt;p&gt;Array value to vilter on&lt;/p&gt;
* $href **array** - &lt;p&gt;Or \ArrayObject&lt;/p&gt;
* $organizationInKey **mixed**



### getTranslateAdapter

    \Zend_Translate_Adapter Gems_Model_HiddenOrganizationModel::getTranslateAdapter()

Returns a translate adaptor



* Visibility: **protected**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### _

    string Gems_Model_JoinModel::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _checkSaveable

    mixed Gems_Model_JoinModel::_checkSaveable(mixed $saveable, string $fieldPrefix)





* Visibility: **protected**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;



### addLeftTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addLeftTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with a left join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### addRightTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addRightTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with a right join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### addTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with an inner join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### initTranslateable

    mixed Gems_Model_JoinModel::initTranslateable()

Function that checks the setup of this class/traight

This function is not needed if the variables have been defined correctly in the
source for this object and theose variables have been applied.

return @void

* Visibility: **protected**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




### plural

    string Gems_Model_JoinModel::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### setTableSaveable

    \Gems_Model_JoinModel Gems_Model_JoinModel::setTableSaveable(string $table_name, string $fieldPrefix, mixed $saveable)





* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table_name **string** - &lt;p&gt;Does not test for existence&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;


