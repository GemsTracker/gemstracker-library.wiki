Gems\Tracker\Field\DateTimeField
===============






* Class name: DateTimeField
* Namespace: Gems\Tracker\Field
* Parent class: [Gems\Tracker\Field\DateField](Gems-Tracker-Field-DateField.md)



Constants
----------


### FIELD_SEP

    const FIELD_SEP = '|'





Properties
----------


### $phpDateTimeFormat

    protected string $phpDateTimeFormat = 'j M Y'

The format string for outputting dates



* Visibility: **protected**


### $zendDateTimeFormat

    protected string $zendDateTimeFormat = 'dd MMM yyyy'

The format string for outputting dates



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $_dependsOn

    protected array $_dependsOn

Respondent track fields that this field's settings are dependent on.



* Visibility: **protected**


### $_effecteds

    protected array $_effecteds

Model settings for this field that may change depending on the dependsOn fields.



* Visibility: **protected**


### $_fieldDefinition

    protected array $_fieldDefinition





* Visibility: **protected**


### $_fieldKey

    protected string $_fieldKey





* Visibility: **protected**


### $_trackId

    protected integer $_trackId





* Visibility: **protected**


Methods
-------


### getDateFormat

    string Gems\Tracker\Field\DateField::getDateFormat()

Get the date display format (zend style)



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Field\DateField](Gems-Tracker-Field-DateField.md)




### getStorageFormat

    string Gems\Tracker\Field\DateField::getStorageFormat()

Get the date display format (zend style)



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Field\DateField](Gems-Tracker-Field-DateField.md)




### addModelSettings

    mixed Gems\Tracker\Field\FieldAbstract::addModelSettings(array $settings)

Add the model settings like the elementClass for this field.

elementClass is overwritten when this field is read only, unless you override it again in getDataModelSettings()

* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems\Tracker\Field\FieldAbstract](Gems-Tracker-Field-FieldAbstract.md)


#### Arguments
* $settings **array** - &lt;p&gt;The settings set so far&lt;/p&gt;



### calculateFieldInfo

    mixed Gems\Tracker\Field\FieldInterface::calculateFieldInfo(array $currentValue, array $fieldData)

Calculation the field info display for this type



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### calculateFieldValue

    mixed Gems\Tracker\Field\FieldInterface::calculateFieldValue(array $currentValue, array $fieldData, array $trackData)

Calculate the field value using the current values



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other known field values&lt;/p&gt;
* $trackData **array** - &lt;p&gt;The currently available track data (track id may be empty)&lt;/p&gt;



### onFieldDataLoad

    mixed Gems\Tracker\Field\FieldInterface::onFieldDataLoad(array $currentValue, array $fieldData)

Calculate the field value using the current values



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### onFieldDataSave

    mixed Gems\Tracker\Field\FieldInterface::onFieldDataSave(array $currentValue, array $fieldData)

Converting the field value when saving to a respondent track



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $currentValue **array** - &lt;p&gt;The current value&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The other values loaded so far&lt;/p&gt;



### __construct

    mixed Gems\Tracker\Field\FieldInterface::__construct(integer $trackId, string $key, array $fieldData)





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $trackId **integer** - &lt;p&gt;gems__tracks id for this field&lt;/p&gt;
* $key **string** - &lt;p&gt;The field key&lt;/p&gt;
* $fieldData **array**



### calculationStart

    \Gems\Tracker\Field\FieldAbstract Gems\Tracker\Field\FieldInterface::calculationStart(array $trackData)

Signal the start of a new calculation round (for all fields)



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $trackData **array** - &lt;p&gt;The currently available track data (track id may be empty)&lt;/p&gt;



### getCalculationFields

    array Gems\Tracker\Field\FieldAbstract::getCalculationFields(array $fieldData)

Get the fields that should be used for calculation,
first field to use first.

I.e. the last selected field in field maintenance
is the first field in the output array.

* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldAbstract](Gems-Tracker-Field-FieldAbstract.md)


#### Arguments
* $fieldData **array** - &lt;p&gt;The fields being saved&lt;/p&gt;



### getCode

    mixed Gems\Tracker\Field\FieldInterface::getCode()

On save calculation function



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getDataModelDependsOn

    array Gems\Tracker\Field\FieldInterface::getDataModelDependsOn()

Respondent track fields that this field's settings are dependent on.



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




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
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)


#### Arguments
* $context **array** - &lt;p&gt;The current data this object is dependent on&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when the item is a new record not yet saved&lt;/p&gt;



### getDataModelEffecteds

    array Gems\Tracker\Field\FieldInterface::getDataModelEffecteds()

Model settings for this field that may change depending on the dependsOn fields.



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getDataModelSettings

    array Gems\Tracker\Field\FieldInterface::getDataModelSettings()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getFieldId

    integer Gems\Tracker\Field\FieldInterface::getFieldId()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getFieldKey

    string Gems\Tracker\Field\FieldInterface::getFieldKey()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getFieldType

    string Gems\Tracker\Field\FieldInterface::getFieldType()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getOrder

    integer Gems\Tracker\Field\FieldInterface::getOrder()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getFieldSub

    string Gems\Tracker\Field\FieldInterface::getFieldSub()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### getLabel

    string Gems\Tracker\Field\FieldInterface::getLabel()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### hasDataModelDependencies

    boolean Gems\Tracker\Field\FieldInterface::hasDataModelDependencies()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### isLabelInTrackInfo

    boolean Gems\Tracker\Field\FieldInterface::isLabelInTrackInfo()

Should the label be included in the track information?



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)




### isReadOnly

    boolean Gems\Tracker\Field\FieldAbstract::isReadOnly()





* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldAbstract](Gems-Tracker-Field-FieldAbstract.md)




### toTrackInfo

    boolean Gems\Tracker\Field\FieldInterface::toTrackInfo()

Should this field be added to the track info



* Visibility: **public**
* This method is defined by [Gems\Tracker\Field\FieldInterface](Gems-Tracker-Field-FieldInterface.md)



