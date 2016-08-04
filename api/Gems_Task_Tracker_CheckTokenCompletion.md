Gems_Task_Tracker_CheckTokenCompletion
===============

Check token completion in a batch job

This task handles the token completion check, adding tasks to the queue
when needed.


* Class name: Gems_Task_Tracker_CheckTokenCompletion
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_Tracker_CheckTokenCompletion::execute($tokenData, $userId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $tokenData **mixed**
* $userId **mixed**


