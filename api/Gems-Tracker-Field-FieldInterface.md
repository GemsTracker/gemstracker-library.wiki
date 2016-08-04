Gems\Tracker\Field\FieldInterface
===============






* Interface name: FieldInterface
* Namespace: Gems\Tracker\Field
* This is an **interface**






Methods
-------


### __construct

    mixed Gems\Tracker\Field\FieldInterface::__construct(integer $trackId, string $key, array $fieldData)





* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;gems__tracks id for this field&lt;/p&gt;
* $key **string** - &lt;p&gt;The field key&lt;/p&gt;
* $fieldData **array**



### calculateFieldInfo

    mixed Gems\Tracker\Field\FieldInterface::calculateFieldInfo(array $currentValue, array $fieldData)

Calculation the field info display for this type



* Visibility: **public**


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### calculateFieldValue

    mixed Gems\Tracker\Field\FieldInterface::calculateFieldValue(array $currentValue, array $fieldData, array $trackData)

Calculate the field value using the current values



* Visibility: **public**


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other known field values&lt;/p&gt;
* $trackData **array** - &lt;p&gt;The currently available track data (track id may be empty)&lt;/p&gt;



### calculationStart

    \Gems\Tracker\Field\FieldAbstract Gems\Tracker\Field\FieldInterface::calculationStart(array $trackData)

Signal the start of a new calculation round (for all fields)



* Visibility: **public**


#### Arguments
* $trackData **array** - &lt;p&gt;The currently available track data (track id may be empty)&lt;/p&gt;



### getCode

    mixed Gems\Tracker\Field\FieldInterface::getCode()

On save calculation function



* Visibility: **public**




### getDataModelDependsOn

    array Gems\Tracker\Field\FieldInterface::getDataModelDependsOn()

Respondent track fields that this field's settings are dependent on.



* Visibility: **public**




### getDataModelDependyChanges

    array Gems\Tracker\Field\FieldInterface::getDataModelDependyChanges(array $context, boolean $new)

Returns the changes to the model for this field that must be made in an array consisting of

<code>
 array(setting1 => $value1, setting2 => $value2, ...),
</code>

By using [] array notation in the setting array key you can append to existing
values.

Use the setting 'value' to change a value in the original data.

When a 'model' setting is set, the workings cascade.

* Visibility: **public**


#### Arguments
* $context **array** - &lt;p&gt;The current data this object is dependent on&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when the item is a new record not yet saved&lt;/p&gt;



### getDataModelEffecteds

    array Gems\Tracker\Field\FieldInterface::getDataModelEffecteds()

Model settings for this field that may change depending on the dependsOn fields.



* Visibility: **public**




### getDataModelSettings

    array Gems\Tracker\Field\FieldInterface::getDataModelSettings()





* Visibility: **public**




### getFieldId

    integer Gems\Tracker\Field\FieldInterface::getFieldId()





* Visibility: **public**




### getFieldKey

    string Gems\Tracker\Field\FieldInterface::getFieldKey()





* Visibility: **public**




### getOrder

    integer Gems\Tracker\Field\FieldInterface::getOrder()





* Visibility: **public**




### getFieldSub

    string Gems\Tracker\Field\FieldInterface::getFieldSub()





* Visibility: **public**




### getFieldType

    string Gems\Tracker\Field\FieldInterface::getFieldType()





* Visibility: **public**




### getLabel

    string Gems\Tracker\Field\FieldInterface::getLabel()





* Visibility: **public**




### isLabelInTrackInfo

    boolean Gems\Tracker\Field\FieldInterface::isLabelInTrackInfo()

Should the label be included in the track information?



* Visibility: **public**




### hasDataModelDependencies

    boolean Gems\Tracker\Field\FieldInterface::hasDataModelDependencies()





* Visibility: **public**




### onFieldDataLoad

    mixed Gems\Tracker\Field\FieldInterface::onFieldDataLoad(array $currentValue, array $fieldData)

Calculate the field value using the current values



* Visibility: **public**


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### onFieldDataSave

    mixed Gems\Tracker\Field\FieldInterface::onFieldDataSave(array $currentValue, array $fieldData)

Converting the field value when saving to a respondent track



* Visibility: **public**


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### toTrackInfo

    boolean Gems\Tracker\Field\FieldInterface::toTrackInfo()

Should this field be added to the track info



* Visibility: **public**



