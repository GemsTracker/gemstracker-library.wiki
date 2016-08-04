Gems_Task_Tracker_CheckTrackRounds
===============

Check token completion in a batch job

This task handles the token completion check, adding tasks to the queue
when needed.


* Class name: Gems_Task_Tracker_CheckTrackRounds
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

    mixed Gems_Task_Tracker_CheckTrackRounds::execute($respTrackData, $userId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $respTrackData **mixed**
* $userId **mixed**


