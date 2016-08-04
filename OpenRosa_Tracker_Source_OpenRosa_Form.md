OpenRosa_Tracker_Source_OpenRosa_Form
===============

Helper for OpenRosa forms

It supports a subset of OpenRosa forms and provides a bridge between GemsTracker
models and the xml-formdefinition.


* Class name: OpenRosa_Tracker_Source_OpenRosa_Form
* Namespace: 





Properties
----------


### $model

    private \Gems_Model_JoinModel $model





* Visibility: **private**


### $bind

    private mixed $bind





* Visibility: **private**


### $instance

    private mixed $instance





* Visibility: **private**


### $body

    private mixed $body





* Visibility: **private**


### $deviceIdField

    private mixed $deviceIdField





* Visibility: **private**


### $formID

    private mixed $formID





* Visibility: **private**


### $formVersion

    private mixed $formVersion





* Visibility: **private**


### $title

    private mixed $title





* Visibility: **private**


### $_xml

    private \SimpleXmlElement $_xml





* Visibility: **private**


Methods
-------


### __construct

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::__construct(string $file)

Create an OpenRosaForm from an existing filename



* Visibility: **public**


#### Arguments
* $file **string** - &lt;p&gt;the sanitized filename (absolute path)&lt;/p&gt;



### _getBindName

    string OpenRosa_Tracker_Source_OpenRosa_Form::_getBindName(string $name)

Convert instance name to bindname

Replaces underscores with slashes and adds the data element

* Visibility: **protected**


#### Arguments
* $name **string**



### _getFinalSql

    string OpenRosa_Tracker_Source_OpenRosa_Form::_getFinalSql(string $tablePrefix)

Add the changed/created by fields and add primary key



* Visibility: **protected**


#### Arguments
* $tablePrefix **string**



### _processAnswer

    array OpenRosa_Tracker_Source_OpenRosa_Form::_processAnswer(string $key, $input, string $type)

If needed process the answer



* Visibility: **protected**


#### Arguments
* $key **string**
* $input **mixed**
* $type **string**



### createTable

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::createTable()





* Visibility: **private**




### flattenAnswers

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::flattenAnswers($xml, $parent)





* Visibility: **private**


#### Arguments
* $xml **mixed**
* $parent **mixed**



### flattenBind

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::flattenBind($xml)





* Visibility: **private**


#### Arguments
* $xml **mixed**



### flattenBody

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::flattenBody(\SimpleXMLElement $xml, \type $context)

Return flattend element



* Visibility: **private**


#### Arguments
* $xml **SimpleXMLElement**
* $context **type**



### flattenInstance

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::flattenInstance($xml, $parent)





* Visibility: **private**


#### Arguments
* $xml **mixed**
* $parent **mixed**



### getDeviceIdField

    string OpenRosa_Tracker_Source_OpenRosa_Form::getDeviceIdField()

Returns what field (path) contains the attributes jr:preload="property" jr:preloadParams="deviceid"
from the moden -> bind elements



* Visibility: **public**




### getFormID

    string OpenRosa_Tracker_Source_OpenRosa_Form::getFormID()

Returns the formID from the instance element id attribute



* Visibility: **public**




### getFormVersion

    string OpenRosa_Tracker_Source_OpenRosa_Form::getFormVersion()

Returns the formVersion from the instance element version attribute



* Visibility: **public**




### getModel

    \Gems_Model_JoinModel OpenRosa_Tracker_Source_OpenRosa_Form::getModel()





* Visibility: **public**




### getRelatedTableName

    string OpenRosa_Tracker_Source_OpenRosa_Form::getRelatedTableName()

Get the table name for the repeating group in a form



* Visibility: **public**




### getTableName

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::getTableName()





* Visibility: **public**




### getTitle

    string OpenRosa_Tracker_Source_OpenRosa_Form::getTitle()

Returns the form title from the h:title element



* Visibility: **public**




### saveAnswer

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::saveAnswer($file, $remove)





* Visibility: **public**


#### Arguments
* $file **mixed**
* $remove **mixed**



### formatImg

    mixed OpenRosa_Tracker_Source_OpenRosa_Form::formatImg($value, $new, $name, array $context)





* Visibility: **public**


#### Arguments
* $value **mixed**
* $new **mixed**
* $name **mixed**
* $context **array**


