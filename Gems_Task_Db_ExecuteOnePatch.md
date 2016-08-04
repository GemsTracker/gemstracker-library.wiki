Gems_Task_Db_ExecuteOnePatch
===============

Execute a certain patch command




* Class name: Gems_Task_Db_ExecuteOnePatch
* Namespace: 
* Parent class: [Gems_Task_Db_PatchAbstract](Gems_Task_Db_PatchAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $patcher

    protected \Gems_Util_DatabasePatcher $patcher





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_Db_ExecuteOnePatch::execute(string $location, string $sql, integer $completed, integer $patchId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $location **string**
* $sql **string**
* $completed **integer**
* $patchId **integer**



### checkRegistryRequestsAnswers

    boolean Gems_Task_Db_PatchAbstract::checkRegistryRequestsAnswers()

Now we have the requests answered, add the DatabasePatcher as it needs the db object



* Visibility: **public**
* This method is defined by [Gems_Task_Db_PatchAbstract](Gems_Task_Db_PatchAbstract.md)



