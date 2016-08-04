Gems_Import_Importer
===============

Gems specific importer class




* Class name: Gems_Import_Importer
* Namespace: 
* Parent class: MUtil_Model_Importer





Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### getBasicImportBatch

    \MUtil_Task_TaskBatch Gems_Import_Importer::getBasicImportBatch(string $idPart, \MUtil_Task_TaskBatch $batch)





* Visibility: **protected**


#### Arguments
* $idPart **string** - &lt;p&gt;End part for batch id&lt;/p&gt;
* $batch **MUtil_Task_TaskBatch** - &lt;p&gt;Optional batch with different source etc..&lt;/p&gt;



### getImportOnlyBatch

    \MUtil_Task_TaskBatch Gems_Import_Importer::getImportOnlyBatch(\MUtil_Task_TaskBatch $batch)





* Visibility: **public**


#### Arguments
* $batch **MUtil_Task_TaskBatch** - &lt;p&gt;Optional batch with different source etc..&lt;/p&gt;


