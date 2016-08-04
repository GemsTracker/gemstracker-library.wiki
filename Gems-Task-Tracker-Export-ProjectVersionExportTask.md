Gems\Task\Tracker\Export\ProjectVersionExportTask
===============






* Class name: ProjectVersionExportTask
* Namespace: Gems\Task\Tracker\Export
* Parent class: [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)





Properties
----------


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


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


### execute

    mixed Gems\Task\Tracker\Export\ProjectVersionExportTask::execute($trackId, $exportOrganizations)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $trackId **mixed**
* $exportOrganizations **mixed**



### exportFieldHeaders

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFieldHeaders(array $data)

Write the array keys to the output



* Visibility: **protected**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)


#### Arguments
* $data **array** - &lt;p&gt;With headers as the keys&lt;/p&gt;



### exportFieldData

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFieldData(array $data)

Write the array to the output to file



* Visibility: **protected**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)


#### Arguments
* $data **array**



### exportFlush

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportFlush()

Flush the output



* Visibility: **protected**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)




### exportTypeHeader

    mixed Gems\Task\Tracker\Export\TrackExportAbstract::exportTypeHeader($header, $prependNewline)

Write the export type to the output



* Visibility: **protected**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)


#### Arguments
* $header **mixed**
* $prependNewline **mixed**



### setBatch

    \MUtil_Task_TaskInterface Gems\Task\Tracker\Export\TrackExportAbstract::setBatch(\MUtil_Task_TaskBatch $batch)

Sets the batch this task belongs to

This method will be called from the \Gems_Task_TaskRunnerBatch upon execution of the
task. It allows the task to communicate with the batch queue.

* Visibility: **public**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)


#### Arguments
* $batch **MUtil_Task_TaskBatch**



### translateFieldCode

    string Gems\Task\Tracker\Export\TrackExportAbstract::translateFieldCode(\Gems\Tracker\Engine\FieldsDefinition $fields, string $fieldId)

Translate a field code to the field order number



* Visibility: **protected**
* This method is defined by [Gems\Task\Tracker\Export\TrackExportAbstract](Gems-Task-Tracker-Export-TrackExportAbstract.md)


#### Arguments
* $fields **[Gems\Tracker\Engine\FieldsDefinition](Gems-Tracker-Engine-FieldsDefinition.md)**
* $fieldId **string**


