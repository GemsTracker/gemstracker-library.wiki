Gems\Task\Tracker\Import\UpdateFieldCalculationTask
===============






* Class name: UpdateFieldCalculationTask
* Namespace: Gems\Task\Tracker\Import
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems\Task\Tracker\Import\UpdateFieldCalculationTask::execute($lineNr, $fieldId, $fieldSub, $fieldCalc)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $lineNr **mixed**
* $fieldId **mixed**
* $fieldSub **mixed**
* $fieldCalc **mixed**


