Gems\Task\Tracker\Export\TrackExportAbstract
===============






* Class name: TrackExportAbstract
* Namespace: Gems\Task\Tracker\Export
* This is an **abstract** class
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $_file

    private \Gems\Task\Tracker\Export\file $_file





* Visibility: **private**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### exportFieldHeaders

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFieldHeaders(array $data)

Write the array keys to the output



* Visibility: **protected**


#### Arguments
* $data **array** - &lt;p&gt;With headers as the keys&lt;/p&gt;



### exportFieldData

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFieldData(array $data)

Write the array to the output to file



* Visibility: **protected**


#### Arguments
* $data **array**



### exportFlush

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFlush()

Flush the output



* Visibility: **protected**




### exportTypeHeader

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportTypeHeader($header, $prependNewline)

Write the export type to the output



* Visibility: **protected**


#### Arguments
* $header **mixed**
* $prependNewline **mixed**



### setBatch

    \MUtil_Task_TaskInterface Gems\Task\Tracker\Export\TrackExportAbstract::setBatch(\MUtil_Task_TaskBatch $batch)

Sets the batch this task belongs to

This method will be called from the \Gems_Task_TaskRunnerBatch upon execution of the
task. It allows the task to communicate with the batch queue.

* Visibility: **public**


#### Arguments
* $batch **MUtil_Task_TaskBatch**



### translateFieldCode

    string Gems\Task\Tracker\Export\TrackExportAbstract::translateFieldCode(\Gems\Tracker\Engine\FieldsDefinition $fields, string $fieldId)

Translate a field code to the field order number



* Visibility: **protected**


#### Arguments
* $fields **[Gems\Tracker\Engine\FieldsDefinition](Gems-Tracker-Engine-FieldsDefinition.md)**
* $fieldId **string**


