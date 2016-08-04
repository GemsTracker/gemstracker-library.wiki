Gems_Task_Tracker_BulkCheckTokenCompletion
===============

Check token completion in a batch job

This task handles the token completion check, but tries to limit the amount of
database queries by using a bulk check per survey.


* Class name: Gems_Task_Tracker_BulkCheckTokenCompletion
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

    mixed Gems_Task_Tracker_BulkCheckTokenCompletion::execute($tokenData, $userId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $tokenData **mixed**
* $userId **mixed**


