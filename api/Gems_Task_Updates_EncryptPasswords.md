Gems_Task_Updates_EncryptPasswords
===============






* Class name: Gems_Task_Updates_EncryptPasswords
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $project

    public \Gems_Project_ProjectSettings $project





* Visibility: **public**


Methods
-------


### execute

    mixed Gems_Task_Updates_EncryptPasswords::execute($tableName, $idField, $passwordField, $methodField)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $tableName **mixed**
* $idField **mixed**
* $passwordField **mixed**
* $methodField **mixed**


