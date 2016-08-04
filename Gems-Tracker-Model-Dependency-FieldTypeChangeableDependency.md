Gems\Tracker\Model\Dependency\FieldTypeChangeableDependency
===============

Class that checks whether changing the field type is allowed.




* Class name: FieldTypeChangeableDependency
* Namespace: Gems\Tracker\Model\Dependency
* Parent class: MUtil\Model\Dependency\DependencyAbstract





Properties
----------


### $_effecteds

    protected array $_effecteds = array('gtf_field_type' => array('elementClass', 'onchange'))

Array of name => array(setting => setting) of fields with settings changed by this dependency

Can be overriden in sub class

* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Model\Dependency\FieldTypeChangeableDependency::__construct(string $dependsOn)





* Visibility: **public**


#### Arguments
* $dependsOn **string** - &lt;p&gt;the model field to depend on&lt;/p&gt;



### afterRegistry

    void Gems\Tracker\Model\Dependency\FieldTypeChangeableDependency::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getChanges

    array Gems\Tracker\Model\Dependency\FieldTypeChangeableDependency::getChanges(array $context, boolean $new)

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



### getSql

    string|boolean Gems\Tracker\Model\Dependency\FieldTypeChangeableDependency::getSql(string $subId)

Adapt/extend this function if you need different queries
for other types



* Visibility: **protected**


#### Arguments
* $subId **string** - &lt;p&gt;The current sub type of field&lt;/p&gt;


