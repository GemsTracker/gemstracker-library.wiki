Gems_Task_Db_AddPatches
===============

Execute a certain patchlevel

Cleans the cache when patches where executed


* Class name: Gems_Task_Db_AddPatches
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

    mixed Gems_Task_Db_AddPatches::execute(integer $patchLevel, boolean $ignoreCompleted, boolean $ignoreExecuted)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $patchLevel **integer** - &lt;p&gt;Only execute patches for this patchlevel&lt;/p&gt;
* $ignoreCompleted **boolean** - &lt;p&gt;Set to yes to skip patches that where already completed&lt;/p&gt;
* $ignoreExecuted **boolean** - &lt;p&gt;Set to yes to skip patches that where already executed
(this includes the ones that are executed but not completed)&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Task_Db_PatchAbstract::checkRegistryRequestsAnswers()

Now we have the requests answered, add the DatabasePatcher as it needs the db object



* Visibility: **public**
* This method is defined by [Gems_Task_Db_PatchAbstract](Gems_Task_Db_PatchAbstract.md)



