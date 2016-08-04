Gems_Export_ExportBatchInterface
===============

The export interface

Exporting survey-data can be done for various sorts of output formats, this interface
describes the methods needed to implement an output format


* Interface name: Gems_Export_ExportBatchInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Export_ExportInterface](Gems_Export_ExportInterface.md)





Methods
-------


### handleExportBatch

    mixed Gems_Export_ExportBatchInterface::handleExportBatch(array $filter, string $language, array $data)

This method handles setting up all needed steps for the batch export

Normally this will initialize the file to download and set up as much
steps as needed and the final job to close the file.

To offer a file for download, add a message with the key 'file' to the
batch. The message must be an array of 'headers' that contains an array
of headers to set for the download and 'file' that holds the path to the
file relative to GEMS_ROOT_DIR . '/var/tmp/'

* Visibility: **public**


#### Arguments
* $filter **array** - &lt;p&gt;The filter to use&lt;/p&gt;
* $language **string** - &lt;p&gt;The language used / to use for the export&lt;/p&gt;
* $data **array** - &lt;p&gt;The formdata&lt;/p&gt;



### setBatch

    mixed Gems_Export_ExportBatchInterface::setBatch(\Gems_Task_TaskRunnerBatch $batch)

Set the batch to be used by this source

Use $this->hasBatch to check for existence

* Visibility: **public**


#### Arguments
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**



### getFormElements

    array Gems_Export_ExportInterface::getFormElements(\type $form, \type $data)

Return an array of Form Elements for this specific export



* Visibility: **public**
* This method is defined by [Gems_Export_ExportInterface](Gems_Export_ExportInterface.md)


#### Arguments
* $form **type**
* $data **type**



### getDefaults

    array Gems_Export_ExportInterface::getDefaults()

Sets the default form values when this export type is first chosen



* Visibility: **public**
* This method is defined by [Gems_Export_ExportInterface](Gems_Export_ExportInterface.md)




### getName

    string Gems_Export_ExportInterface::getName()

Returns the unique name for this class

It will be used for handling this export's specific options

* Visibility: **public**
* This method is defined by [Gems_Export_ExportInterface](Gems_Export_ExportInterface.md)




### handleExport

    mixed Gems_Export_ExportInterface::handleExport(array $data, \Gems_Tracker_Survey $survey, array $answers, \MUtil_Model_ModelAbstract $answerModel, string $language)

This method handles the export with the given options

The method takes care of rendering the right script by using $this->export->controller to
access the controller object.

* Visibility: **public**
* This method is defined by [Gems_Export_ExportInterface](Gems_Export_ExportInterface.md)


#### Arguments
* $data **array** - &lt;p&gt;The formdata&lt;/p&gt;
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)** - &lt;p&gt;The survey object we are exporting&lt;/p&gt;
* $answers **array** - &lt;p&gt;The array of answers&lt;/p&gt;
* $answerModel **MUtil_Model_ModelAbstract** - &lt;p&gt;The modified answermodel that includes info about extra attributes&lt;/p&gt;
* $language **string** - &lt;p&gt;The language used / to use for the export&lt;/p&gt;


