Gems\Task\Mail\ExecuteMailJobTask
===============

Description

Long description


* Class name: ExecuteMailJobTask
* Namespace: Gems\Task\Mail
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


Methods
-------


### execute

    mixed Gems\Task\Mail\ExecuteMailJobTask::execute($jobId)





* Visibility: **public**


#### Arguments
* $jobId **mixed**



### getUserEmail

    string Gems\Task\Mail\ExecuteMailJobTask::getUserEmail(integer $userId)

Returns the Email belonging to this user.



* Visibility: **protected**


#### Arguments
* $userId **integer**


