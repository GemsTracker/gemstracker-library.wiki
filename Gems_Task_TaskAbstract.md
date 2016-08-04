Gems_Task_TaskAbstract
===============

Abstract class for easier implementation of the \Gems_Task for usage with
\Gems_Task_TaskRunnerBatch providing some convenience methods to loading and
translation.




* Class name: Gems_Task_TaskAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Registry_TargetAbstract
* This class implements: MUtil_Task_TaskInterface* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.





Properties
----------


### $_batch

    protected \MUtil_Task_TaskBatch $_batch





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $loader

    public \Gems_Loader $loader





* Visibility: **public**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $translate

    public \Zend_Translate_Adapter $translate





* Visibility: **public**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


Methods
-------


### execute

    mixed Gems_Task_TaskAbstract::execute()

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### isFinished

    boolean Gems_Task_TaskAbstract::isFinished()

Return true when the task has finished.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.




### setBatch

    mixed Gems_Task_TaskAbstract::setBatch(\MUtil_Task_TaskBatch $batch)

Sets the batch this task belongs to

This method will be called from the \Gems_Task_TaskRunnerBatch upon execution of the
task. It allows the task to communicate with the batch queue.

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $batch **MUtil_Task_TaskBatch**


