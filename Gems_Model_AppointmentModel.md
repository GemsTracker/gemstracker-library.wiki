Gems_Model_AppointmentModel
===============

Extension of MUtil model with auto update changed and create fields.




* Class name: Gems_Model_AppointmentModel
* Namespace: 
* Parent class: [Gems_Model_JoinModel](Gems_Model_JoinModel.md)





Properties
----------


### $_changedTokenCount

    protected integer $_changedTokenCount

The number of tokens changed by the last save



* Visibility: **protected**


### $autoTrackUpdate

    protected boolean $autoTrackUpdate = true





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


Methods
-------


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



### _addJoinTables

    mixed Gems_Model_AppointmentModel::_addJoinTables()

Add the join tables instead of lookup tables.



* Visibility: **protected**




### afterRegistry

    void Gems_Model_JoinModel::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.

This function is no needed if the classes are setup correctly

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




### applyBrowseSettings

    \Gems_Model_AppointmentModel Gems_Model_AppointmentModel::applyBrowseSettings()

Set those settings needed for the browse display



* Visibility: **public**




### applyDetailSettings

    \Gems_Model_AppointmentModel Gems_Model_AppointmentModel::applyDetailSettings(mixed $locale, boolean $setMulti)

Set those settings needed for the detailed display



* Visibility: **public**


#### Arguments
* $locale **mixed** - &lt;p&gt;The locale for the settings&lt;/p&gt;
* $setMulti **boolean** - &lt;p&gt;When false organization dependent multi options are nor filled.&lt;/p&gt;



### applyEditSettings

    \Gems_Model_AppointmentModel Gems_Model_AppointmentModel::applyEditSettings(integer $orgId, mixed $locale)

Set those values needed for editing



* Visibility: **public**


#### Arguments
* $orgId **integer** - &lt;p&gt;The id of the current organization&lt;/p&gt;
* $locale **mixed** - &lt;p&gt;The locale for the settings&lt;/p&gt;



### getChangedTokenCount

    integer Gems_Model_AppointmentModel::getChangedTokenCount()

The number of tokens changed by the last change



* Visibility: **public**




### isAutoTrackUpdate

    boolean Gems_Model_AppointmentModel::isAutoTrackUpdate()

Are linked tracks automatically updated?



* Visibility: **public**




### save

    array Gems_Model_AppointmentModel::save(array $newValues, array $filter)

Save a single model item.



* Visibility: **public**


#### Arguments
* $newValues **array** - &lt;p&gt;The values to store for a single model item.&lt;/p&gt;
* $filter **array** - &lt;p&gt;If the filter contains old key values these are used
to decide on update versus insert.&lt;/p&gt;



### setAutoTrackUpdate

    \Gems_Model_AppointmentModel Gems_Model_AppointmentModel::setAutoTrackUpdate(boolean $value)

Automatically update linked tracks



* Visibility: **public**


#### Arguments
* $value **boolean**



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


