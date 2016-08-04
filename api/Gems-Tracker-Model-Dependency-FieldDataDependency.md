Gems\Tracker\Model\Dependency\FieldDataDependency
===============






* Class name: FieldDataDependency
* Namespace: Gems\Tracker\Model\Dependency
* Parent class: MUtil\Model\Dependency\DependencyAbstract





Properties
----------


### $_fields

    protected array $_fields





* Visibility: **protected**


Methods
-------


### addField

    \Gems\Tracker\Model\FieldDataDependency Gems\Tracker\Model\Dependency\FieldDataDependency::addField(\Gems\Tracker\Field\FieldInterface $field)

Add a field to this dependency



* Visibility: **public**


#### Arguments
* $field **[Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)**



### getChanges

    array Gems\Tracker\Model\Dependency\FieldDataDependency::getChanges(array $context, boolean $new)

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



### getFieldCount

    \Gems\Tracker\Model\FieldDataDependency Gems\Tracker\Model\Dependency\FieldDataDependency::getFieldCount()

Add a field to this dependency



* Visibility: **public**



