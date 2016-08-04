Gems_Task_Tracker_RefreshQuestion
===============






* Class name: Gems_Task_Tracker_RefreshQuestion
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_Tracker_RefreshQuestion::execute($surveyId, $questionId, $order)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $surveyId **mixed**
* $questionId **mixed**
* $order **mixed**


