Gems\Tracker\Engine\FieldsDefinition
===============






* Class name: FieldsDefinition
* Namespace: Gems\Tracker\Engine
* Parent class: MUtil_Translate_TranslateableAbstract



Constants
----------


### FIELD_KEY_SEPARATOR

    const FIELD_KEY_SEPARATOR = '__'





### TYPE_APPOINTMENT

    const TYPE_APPOINTMENT = 'appointment'





### TYPE_DATE

    const TYPE_DATE = 'date'





### TYPE_DATETIME

    const TYPE_DATETIME = 'datetime'





Properties
----------


### $_dataModel

    protected array $_dataModel = array()

The storage model for field data



* Visibility: **protected**


### $_fields

    protected array $_fields = false

Can be an empty array.



* Visibility: **protected**


### $_hasAppointmentFields

    private boolean $_hasAppointmentFields = null

Cache for appointment fields check



* Visibility: **private**


### $_maintenanceModels

    protected array $_maintenanceModels = array()

Stores the models for each action



* Visibility: **protected**


### $_trackFields

    protected array $_trackFields = false

Can be an empty array.



* Visibility: **protected**


### $_trackId

    protected integer $_trackId





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $changed

    public boolean $changed = false

True when the fields have changed during the last call to processBeforeSave



* Visibility: **public**


### $exists

    public boolean $exists = false

True when there exist fields



* Visibility: **public**


### $maxTrackInfoChars

    protected integer $maxTrackInfoChars = 250





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Engine\FieldsDefinition::__construct(integer $trackId)

Construct the defintion for this gems__tracks track id.



* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;The track id from gems__tracks&lt;/p&gt;



### _ensureTrackFields

    mixed Gems\Tracker\Engine\FieldsDefinition::_ensureTrackFields()

Loads the $this->_trackFields array, if not already there



* Visibility: **protected**




### afterRegistry

    void Gems\Tracker\Engine\FieldsDefinition::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### calculateFieldsInfo

    string Gems\Tracker\Engine\FieldsDefinition::calculateFieldsInfo(array $data)

Calculate the content for the track info field using the other fields



* Visibility: **public**


#### Arguments
* $data **array** - &lt;p&gt;The field values&lt;/p&gt;



### getDataModelDependency

    \MUtil\Model\Dependency\DependencyInterface Gems\Tracker\Engine\FieldsDefinition::getDataModelDependency()

Get model dependency that changes model settings for each row when loaded



* Visibility: **public**




### getDataModelSettings

    array Gems\Tracker\Engine\FieldsDefinition::getDataModelSettings()

Get a big array with model settings for fields in a track



* Visibility: **public**




### getDataStorageModel

    \Gems\Tracker\Model\FieldDataModel Gems\Tracker\Engine\FieldsDefinition::getDataStorageModel()

Get the storage model for field values



* Visibility: **public**




### getField

    \Gems\Tracker\Field\FieldInterface Gems\Tracker\Engine\FieldsDefinition::getField(string $key)

Get a specific field



* Visibility: **public**


#### Arguments
* $key **string**



### getFieldByOrder

    \Gems\Tracker\Field\FieldInterface Gems\Tracker\Engine\FieldsDefinition::getFieldByOrder(integer $order)

Get a specific field by field order



* Visibility: **public**


#### Arguments
* $order **integer**



### getFieldCodes

    array Gems\Tracker\Engine\FieldsDefinition::getFieldCodes()

Returns an array of the fields in this track
key / value are id / code



* Visibility: **public**




### getFieldNames

    array Gems\Tracker\Engine\FieldsDefinition::getFieldNames()

Returns an array of the fields in this track
key / value are id / field name



* Visibility: **public**




### getFieldCodesOfType

    array Gems\Tracker\Engine\FieldsDefinition::getFieldCodesOfType(string $fieldType)

Returns an array name => code of all the fields of the type specified



* Visibility: **public**


#### Arguments
* $fieldType **string**



### getFieldLabelsOfType

    array Gems\Tracker\Engine\FieldsDefinition::getFieldLabelsOfType(string|array $fieldType)

Returns an array name => label of all the fields of the type specified



* Visibility: **public**


#### Arguments
* $fieldType **string|array** - &lt;p&gt;One or more field types&lt;/p&gt;



### getFieldsDataFor

    array Gems\Tracker\Engine\FieldsDefinition::getFieldsDataFor(integer $respTrackId)

Returns the field data for the respondent track id.



* Visibility: **public**


#### Arguments
* $respTrackId **integer** - &lt;p&gt;Gems respondent track id or null when new&lt;/p&gt;



### getMaintenanceModel

    \Gems\Tracker\Model\FieldMaintenanceModel Gems\Tracker\Engine\FieldsDefinition::getMaintenanceModel(boolean $detailed, string $action)

Returns a model that can be used to retrieve or save the field definitions for the track editor.



* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;Create a model for the display of detailed item data or just a browse table&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action&lt;/p&gt;



### hasAppointmentFields

    boolean Gems\Tracker\Engine\FieldsDefinition::hasAppointmentFields()

True when this track contains appointment fields



* Visibility: **public**




### isAppointment

    boolean Gems\Tracker\Engine\FieldsDefinition::isAppointment(string $fieldName)

Is the field an appointment type



* Visibility: **public**


#### Arguments
* $fieldName **string**



### makeKey

    string Gems\Tracker\Engine\FieldsDefinition::makeKey(string $sub, integer $fieldId)

Make the external field key



* Visibility: **public**
* This method is **static**.


#### Arguments
* $sub **string**
* $fieldId **integer**



### processBeforeSave

    array Gems\Tracker\Engine\FieldsDefinition::processBeforeSave(array $fieldData, array $trackData)

Processes the values and and changes them as required



* Visibility: **public**


#### Arguments
* $fieldData **array** - &lt;p&gt;The field values&lt;/p&gt;
* $trackData **array** - &lt;p&gt;The currently available track data (track id may be empty)&lt;/p&gt;



### saveFields

    integer Gems\Tracker\Engine\FieldsDefinition::saveFields(integer $respTrackId, array $fieldData)

Saves the field data for the respondent track id.



* Visibility: **public**


#### Arguments
* $respTrackId **integer** - &lt;p&gt;Gems respondent track id&lt;/p&gt;
* $fieldData **array** - &lt;p&gt;The values to save&lt;/p&gt;



### splitKey

    array Gems\Tracker\Engine\FieldsDefinition::splitKey($key)

Split an external field key in component parts



* Visibility: **public**
* This method is **static**.


#### Arguments
* $key **mixed**


