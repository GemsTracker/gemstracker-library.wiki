Gems_Task_Tracker_ProcessTokenCompletion
===============

Handles completion of a token, mostly started by \Gems_Task_CheckTokenCompletion




* Class name: Gems_Task_Tracker_ProcessTokenCompletion
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


Methods
-------


### execute

    mixed Gems_Task_Tracker_ProcessTokenCompletion::execute($tokenData, $userId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $tokenData **mixed**
* $userId **mixed**


