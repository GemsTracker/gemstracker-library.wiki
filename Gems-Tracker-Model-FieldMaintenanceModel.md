Gems\Tracker\Model\FieldMaintenanceModel
===============






* Class name: FieldMaintenanceModel
* Namespace: Gems\Tracker\Model
* Parent class: MUtil_Model_UnionModel



Constants
----------


### APPOINTMENTS_NAME

    const APPOINTMENTS_NAME = 'a'





### FIELDS_NAME

    const FIELDS_NAME = 'f'





### FIELD_SEP

    const FIELD_SEP = '|'





Properties
----------


### $_addLoadDependency

    protected boolean $_addLoadDependency = false

Should a type dependency be added uin _processRowAfterLoad?



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $dependencies

    protected array $dependencies = array('activity' => 'FromAppointmentsMaintenanceDependency', 'appointment' => 'AppointmentMaintenanceDependency', 'caretaker' => 'FromAppointmentsMaintenanceDependency', 'date' => 'FromAppointmentsMaintenanceDependency', 'datetime' => 'FromAppointmentsMaintenanceDependency', 'location' => 'FromAppointmentsMaintenanceDependency', 'multiselect' => 'ValuesMaintenanceDependency', 'select' => 'ValuesMaintenanceDependency', 'procedure' => 'FromAppointmentsMaintenanceDependency')

The field types that have a dependency



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Model\FieldMaintenanceModel::__construct(string $modelName, string $modelField)





* Visibility: **public**


#### Arguments
* $modelName **string** - &lt;p&gt;Hopefully unique model name&lt;/p&gt;
* $modelField **string** - &lt;p&gt;The name of the field used to store the sub model&lt;/p&gt;



### _

    string Gems\Tracker\Model\FieldMaintenanceModel::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _processRowAfterLoad

    array Gems\Tracker\Model\FieldMaintenanceModel::_processRowAfterLoad(array $row, boolean $new, boolean $isPost, array $transformColumns)

Process on load functions and dependencies



* Visibility: **public**


#### Arguments
* $row **array** - &lt;p&gt;The row values to load&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when it is a new item not saved in the model&lt;/p&gt;
* $isPost **boolean** - &lt;p&gt;True when passing on post data&lt;/p&gt;
* $transformColumns **array**



### afterRegistry

    void Gems\Tracker\Model\FieldMaintenanceModel::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.

This function is no needed if the classes are setup correctly

* Visibility: **public**




### applyBrowseSettings

    \Gems\Tracker\Model\FieldMaintenanceModel Gems\Tracker\Model\FieldMaintenanceModel::applyBrowseSettings(boolean $detailed)

Set those settings needed for the browse display



* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;For detailed settings&lt;/p&gt;



### applyDetailSettings

    \Gems\Tracker\Model\FieldMaintenanceModel Gems\Tracker\Model\FieldMaintenanceModel::applyDetailSettings()

Set those settings needed for the detailed display



* Visibility: **public**




### applyEditSettings

    \Gems\Tracker\Model\FieldMaintenanceModel Gems\Tracker\Model\FieldMaintenanceModel::applyEditSettings()

Set those values needed for editing



* Visibility: **public**




### delete

    integer Gems\Tracker\Model\FieldMaintenanceModel::delete(mixed $filter)

Delete items from the model



* Visibility: **public**


#### Arguments
* $filter **mixed** - &lt;p&gt;True to use the stored filter, array to specify a different filter&lt;/p&gt;



### getFieldType

    string Gems\Tracker\Model\FieldMaintenanceModel::getFieldType(array $row)

Get the type from the row in case it was not set



* Visibility: **protected**


#### Arguments
* $row **array** - &lt;p&gt;Loaded row&lt;/p&gt;



### getFieldTypes

    array Gems\Tracker\Model\FieldMaintenanceModel::getFieldTypes()

The list of field types



* Visibility: **public**




### getModelNameForRow

    string Gems\Tracker\Model\FieldMaintenanceModel::getModelNameForRow(array $row)

Get the name of the union model that should be used for this row.



* Visibility: **public**


#### Arguments
* $row **array**



### getTypeDependencyClass

    string Gems\Tracker\Model\FieldMaintenanceModel::getTypeDependencyClass(string $fieldType)

Get the dependency class name (if any)



* Visibility: **public**


#### Arguments
* $fieldType **string**



### hasDependencies

    boolean Gems\Tracker\Model\FieldMaintenanceModel::hasDependencies()

Does the model have a dependencies?



* Visibility: **public**




### initTranslateable

    mixed Gems\Tracker\Model\FieldMaintenanceModel::initTranslateable()

Function that checks the setup of this class/traight

This function is not needed if the variables have been defined correctly in the
source for this object and theose variables have been applied.

return @void

* Visibility: **protected**




### loadCalculationSources

    string Gems\Tracker\Model\FieldMaintenanceModel::loadCalculationSources(mixed $value, boolean $isNew, string $name, array $context, boolean $isPost)

A ModelAbstract->setOnLoad() function that concatenates the
value if it is an array.



* Visibility: **protected**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;
* $isPost **boolean** - &lt;p&gt;True when passing on post data&lt;/p&gt;



### loadFirst

    array Gems\Tracker\Model\FieldMaintenanceModel::loadFirst(mixed $filter, mixed $sort, boolean $loadDependencies)

Returns an array containing the first requested item.



* Visibility: **public**


#### Arguments
* $filter **mixed** - &lt;p&gt;True to use the stored filter, array to specify a different filteloa&lt;/p&gt;
* $sort **mixed** - &lt;p&gt;True to use the stored sort, array to specify a different sort&lt;/p&gt;
* $loadDependencies **boolean** - &lt;p&gt;When true the row dependencies are loaded&lt;/p&gt;



### plural

    string Gems\Tracker\Model\FieldMaintenanceModel::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;


