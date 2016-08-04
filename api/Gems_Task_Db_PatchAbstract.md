Gems_Task_Db_PatchAbstract
===============






* Class name: Gems_Task_Db_PatchAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Task_TaskAbstract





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


### checkRegistryRequestsAnswers

    boolean Gems_Task_Db_PatchAbstract::checkRegistryRequestsAnswers()

Now we have the requests answered, add the DatabasePatcher as it needs the db object



* Visibility: **public**



