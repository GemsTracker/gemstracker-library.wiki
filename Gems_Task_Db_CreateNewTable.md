Gems_Task_Db_CreateNewTable
===============

Create a single new table

Cleans the cache when a new tables was created


* Class name: Gems_Task_Db_CreateNewTable
* Namespace: 
* Parent class: [Gems_Task_TaskAbstract](Gems_Task_TaskAbstract.md)





Properties
----------


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $dbaModel

    public \Gems_Model_DbaModel $dbaModel





* Visibility: **public**


### $escort

    public \GemsEscort $escort





* Visibility: **public**


### $project

    public \Gems_Project_ProjectSettings $project





* Visibility: **public**


### $_batch

    protected \MUtil_Task_TaskBatch $_batch





* Visibility: **protected**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $translate

    public \Zend_Translate_Adapter $translate





* Visibility: **public**


Methods
-------


### execute

    mixed Gems_Task_TaskAbstract::execute()

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Task_TaskAbstract](Gems_Task_TaskAbstract.md)




### checkRegistryRequestsAnswers

    boolean Gems_Task_Db_CreateNewTable::checkRegistryRequestsAnswers()

Now we have the requests answered, add the DatabasePatcher as it needs the db object



* Visibility: **public**




### isFinished

    boolean Gems_Task_TaskAbstract::isFinished()

Return true when the task has finished.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Task_TaskAbstract](Gems_Task_TaskAbstract.md)




### setBatch

    mixed Gems_Task_TaskAbstract::setBatch(\MUtil_Task_TaskBatch $batch)

Sets the batch this task belongs to

This method will be called from the \Gems_Task_TaskRunnerBatch upon execution of the
task. It allows the task to communicate with the batch queue.

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Task_TaskAbstract](Gems_Task_TaskAbstract.md)


#### Arguments
* $batch **MUtil_Task_TaskBatch**


