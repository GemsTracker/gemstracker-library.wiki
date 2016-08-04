Gems_Export_ExportInterface
===============

The export interface

Exporting survey-data can be done for various sorts of output formats, this interface
describes the methods needed to implement an output format


* Interface name: Gems_Export_ExportInterface
* Namespace: 
* This is an **interface**






Methods
-------


### getFormElements

    array Gems_Export_ExportInterface::getFormElements(\type $form, \type $data)

Return an array of Form Elements for this specific export



* Visibility: **public**


#### Arguments
* $form **type**
* $data **type**



### getDefaults

    array Gems_Export_ExportInterface::getDefaults()

Sets the default form values when this export type is first chosen



* Visibility: **public**




### getName

    string Gems_Export_ExportInterface::getName()

Returns the unique name for this class

It will be used for handling this export's specific options

* Visibility: **public**




### handleExport

    mixed Gems_Export_ExportInterface::handleExport(array $data, \Gems_Tracker_Survey $survey, array $answers, \MUtil_Model_ModelAbstract $answerModel, string $language)

This method handles the export with the given options

The method takes care of rendering the right script by using $this->export->controller to
access the controller object.

* Visibility: **public**


#### Arguments
* $data **array** - &lt;p&gt;The formdata&lt;/p&gt;
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)** - &lt;p&gt;The survey object we are exporting&lt;/p&gt;
* $answers **array** - &lt;p&gt;The array of answers&lt;/p&gt;
* $answerModel **MUtil_Model_ModelAbstract** - &lt;p&gt;The modified answermodel that includes info about extra attributes&lt;/p&gt;
* $language **string** - &lt;p&gt;The language used / to use for the export&lt;/p&gt;


