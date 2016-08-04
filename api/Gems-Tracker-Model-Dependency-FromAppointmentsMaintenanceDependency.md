Gems\Tracker\Model\Dependency\FromAppointmentsMaintenanceDependency
===============






* Class name: FromAppointmentsMaintenanceDependency
* Namespace: Gems\Tracker\Model\Dependency
* Parent class: MUtil\Model\Dependency\DependencyAbstract





Properties
----------


### $_dependentOn

    protected array $_dependentOn = array('gtf_id_track')

Array of name => name of items dependency depends on.

Can be overriden in sub class

* Visibility: **protected**


### $_effecteds

    protected array $_effecteds = array('htmlCalc' => array('elementClass', 'label'), 'gtf_calculate_using' => array('description', 'elementClass', 'formatFunction', 'label', 'multiOptions'))

Array of name => array(setting => setting) of fields with settings changed by this dependency

Can be overriden in sub class

* Visibility: **protected**


### $_trackId

    protected integer $_trackId

The current trackId



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Model\Dependency\FromAppointmentsMaintenanceDependency::__construct(integer $trackId)





* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;The trackId for this dependency&lt;/p&gt;



### formatValues

    string Gems\Tracker\Model\Dependency\FromAppointmentsMaintenanceDependency::formatValues(string $value)

This formatFunction is needed because the options are not set before the concatenated row



* Visibility: **public**


#### Arguments
* $value **string**



### getChanges

    array Gems\Tracker\Model\Dependency\FromAppointmentsMaintenanceDependency::getChanges(array $context, boolean $new)

Returns the changes that must be made in an array consisting of

<code>
array(
 field1 => array(setting1 => $value1, setting2 => $value2, ...),
 field2 => array(setting3 => $value3, setting4 => $value4, ...),
</code>

By using [] array notation in the setting name you can append to existing
values.

Use the setting 'value' to change a value in the original data.

When a 'model' setting is set, the workings cascade.

* Visibility: **public**


#### Arguments
* $context **array** - &lt;p&gt;The current data this object is dependent on&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when the item is a new record not yet saved&lt;/p&gt;



### getOptions

    array Gems\Tracker\Model\Dependency\FromAppointmentsMaintenanceDependency::getOptions(integer $trackId)

Get the calculate from options



* Visibility: **protected**


#### Arguments
* $trackId **integer**


