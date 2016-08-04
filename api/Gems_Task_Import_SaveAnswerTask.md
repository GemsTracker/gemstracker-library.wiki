Gems_Task_Import_SaveAnswerTask
===============






* Class name: Gems_Task_Import_SaveAnswerTask
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $targetModel

    protected \MUtil_Model_ModelAbstract $targetModel





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Task_Import_SaveAnswerTask::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### execute

    mixed Gems_Task_Import_SaveAnswerTask::execute(array $row, $noToken, $tokenCompletion)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $row **array** - &lt;p&gt;Row to save&lt;/p&gt;
* $noToken **mixed**
* $tokenCompletion **mixed**


