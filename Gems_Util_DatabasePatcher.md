Gems_Util_DatabasePatcher
===============

File for checking and executing (new) patches.




* Class name: Gems_Util_DatabasePatcher
* Namespace: 





Properties
----------


### $_loaded_patches

    private array $_loaded_patches





* Visibility: **private**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $patch_databases

    protected array $patch_databases





* Visibility: **protected**


### $patch_sources

    protected array $patch_sources





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Util_DatabasePatcher::__construct(\Zend_Db_Adapter_Abstract $db, mixed $files, array $databases)





* Visibility: **public**


#### Arguments
* $db **Zend_Db_Adapter_Abstract**
* $files **mixed** - &lt;p&gt;Array of file names or single file name&lt;/p&gt;
* $databases **array** - &lt;p&gt;Nested array with rowes containing path, name and db keys.&lt;/p&gt;



### _loadPatches

    mixed Gems_Util_DatabasePatcher::_loadPatches(integer $minimumLevel, integer $maximumLevel)

Load all patches from all patch files with the range



* Visibility: **private**


#### Arguments
* $minimumLevel **integer**
* $maximumLevel **integer**



### _loadPatchFile

    mixed Gems_Util_DatabasePatcher::_loadPatchFile(string $file, string $location, integer $minimumLevel, integer $maximumLevel)

Load all patches from a single patch file



* Visibility: **private**


#### Arguments
* $file **string** - &lt;p&gt;Full filename&lt;/p&gt;
* $location **string** - &lt;p&gt;Location description&lt;/p&gt;
* $minimumLevel **integer**
* $maximumLevel **integer**



### getMinimumPatchLevel

    integer Gems_Util_DatabasePatcher::getMinimumPatchLevel()

New installations should not be trequired to run patches. This esthablishes that level.



* Visibility: **protected**




### getPatchDatabase

    \Zend_Db_Adapter_Abstract Gems_Util_DatabasePatcher::getPatchDatabase(string $location)

Get the database for a location



* Visibility: **public**


#### Arguments
* $location **string**



### hasPatchFiles

    boolean Gems_Util_DatabasePatcher::hasPatchFiles()

There exist files with patches to load



* Visibility: **public**




### loadPatchBatch

    \MUtil_Task_TaskBatch Gems_Util_DatabasePatcher::loadPatchBatch(integer $patchLevel, boolean $ignoreCompleted, boolean $ignoreExecuted, \MUtil_Task_TaskBatch $batch)

Loads execution of selected db patches for the given $patchLevel into a TaskBatch.



* Visibility: **public**


#### Arguments
* $patchLevel **integer** - &lt;p&gt;Only execute patches for this patchlevel&lt;/p&gt;
* $ignoreCompleted **boolean** - &lt;p&gt;Set to yes to skip patches that where already completed&lt;/p&gt;
* $ignoreExecuted **boolean** - &lt;p&gt;Set to yes to skip patches that where already executed
(this includes the ones that are executed but not completed)&lt;/p&gt;
* $batch **MUtil_Task_TaskBatch** - &lt;p&gt;Optional batch, otherwise one is created&lt;/p&gt;



### uploadPatches

    mixed Gems_Util_DatabasePatcher::uploadPatches(integer $applicationLevel)

Load all (new and changed) patches from all patch files into permanent storage in the database



* Visibility: **public**


#### Arguments
* $applicationLevel **integer** - &lt;p&gt;Highest level of patches to load (no loading of future patches)&lt;/p&gt;


