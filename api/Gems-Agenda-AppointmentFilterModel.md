Gems\Agenda\AppointmentFilterModel
===============

Extension of MUtil model with auto update changed and create fields.




* Class name: AppointmentFilterModel
* Namespace: Gems\Agenda
* Parent class: [Gems_Model_JoinModel](Gems_Model_JoinModel.md)





Properties
----------


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $filterDependencies

    protected array $filterDependencies = array('AndModelDependency', 'FieldLikeModelDependency', 'LocationModelDependency', 'OrModelDependency', 'SqlLikeModelDependency', 'SubjectModelDependency')

The filter dependency class names, the parts after *_Agenda_Filter_



* Visibility: **protected**


### $filterOptions

    protected array $filterOptions

The filter class names, loaded by loodFilterDependencies()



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



### applyBrowseSettings

    \Gems_Agenda_AppointmentFilterModelAbstract Gems\Agenda\AppointmentFilterModel::applyBrowseSettings()

Set those settings needed for the browse display



* Visibility: **public**




### applyDetailSettings

    \Gems_Agenda_AppointmentFilterModelAbstract Gems\Agenda\AppointmentFilterModel::applyDetailSettings()

Set those settings needed for the detailed display



* Visibility: **public**




### applyEditSettings

    \Gems_Agenda_AppointmentFilterModelAbstract Gems\Agenda\AppointmentFilterModel::applyEditSettings($create)

Set those values needed for editing



* Visibility: **public**


#### Arguments
* $create **mixed**



### loadFilterDependencies

    array Gems\Agenda\AppointmentFilterModel::loadFilterDependencies($activateDependencies)

Load filter dependencies into model and populate the filterOptions



* Visibility: **protected**


#### Arguments
* $activateDependencies **mixed**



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



### afterRegistry

    void Gems_Model_JoinModel::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.

This function is no needed if the classes are setup correctly

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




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


