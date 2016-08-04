Gems_Task_Db_UpdatePatchLevel
===============






* Class name: Gems_Task_Db_UpdatePatchLevel
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_Db_UpdatePatchLevel::execute(integer $patchLevel)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $patchLevel **integer** - &lt;p&gt;Only execute patches for this patchlevel&lt;/p&gt;


