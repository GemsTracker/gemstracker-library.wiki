Gems\Tracker\Model\Dependency\AppointmentMaintenanceDependency
===============






* Class name: AppointmentMaintenanceDependency
* Namespace: Gems\Tracker\Model\Dependency
* Parent class: MUtil\Model\Dependency\DependencyAbstract





Properties
----------


### $_defaultEffects

    protected array $_defaultEffects = array('description', 'elementClass', 'label', 'multiOptions', 'onchange', 'onclick', 'filters', 'validators')

Array of setting => setting of setting changed by this dependency

The settings array for those effecteds that don't have an effects array

* Visibility: **protected**


### $_dependentOn

    protected array $_dependentOn = array('gtf_filter_id', 'gtf_max_diff_exists', 'gtf_min_diff_length', 'gtf_create_track')

Array of name => name of items dependency depends on.

Can be overriden in sub class

* Visibility: **protected**


### $_effecteds

    protected array $_effecteds = array('gtf_id_order', 'htmlCalc', 'gtf_filter_id', 'gtf_min_diff_unit', 'gtf_min_diff_length', 'gtf_max_diff_exists', 'gtf_max_diff_unit', 'gtf_max_diff_length', 'gtf_uniqueness', 'gtf_create_track', 'gtf_create_wait_days')

Array of name => array(setting => setting) of fields with settings changed by this dependency

Can be overriden in sub class

* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### getChanges

    array Gems\Tracker\Model\Dependency\AppointmentMaintenanceDependency::getChanges(array $context, boolean $new)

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


