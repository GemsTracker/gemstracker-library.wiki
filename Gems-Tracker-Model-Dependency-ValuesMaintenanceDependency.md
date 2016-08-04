Gems\Tracker\Model\Dependency\ValuesMaintenanceDependency
===============






* Class name: ValuesMaintenanceDependency
* Namespace: Gems\Tracker\Model\Dependency
* Parent class: MUtil\Model\Dependency\DependencyAbstract





Properties
----------


### $_dependentOn

    protected array $_dependentOn = array('gtf_field_type')

Array of name => name of items dependency depends on.

Can be overriden in sub class

* Visibility: **protected**


### $_effecteds

    protected array $_effecteds = array('gtf_field_values' => array('description', 'elementClass', 'formatFunction', 'label', 'minlength', 'rows', 'required'))

Array of name => array(setting => setting) of fields with settings changed by this dependency

Can be overriden in sub class

* Visibility: **protected**


Methods
-------


### formatValues

    \MUtil_Html_Sequence Gems\Tracker\Model\Dependency\ValuesMaintenanceDependency::formatValues(string $values)

Put each value on a separate line



* Visibility: **public**


#### Arguments
* $values **string**



### getChanges

    array Gems\Tracker\Model\Dependency\ValuesMaintenanceDependency::getChanges(array $context, boolean $new)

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


