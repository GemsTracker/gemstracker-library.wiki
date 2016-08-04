Gems\Task\Tracker\Import\UpdateRoundValidTask
===============






* Class name: UpdateRoundValidTask
* Namespace: Gems\Task\Tracker\Import
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems\Task\Tracker\Import\UpdateRoundValidTask::execute($lineNr, $forRoundOrder, $usesRoundRound, $roundField)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $lineNr **mixed**
* $forRoundOrder **mixed**
* $usesRoundRound **mixed**
* $roundField **mixed**


