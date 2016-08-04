Gems_Import_ImportLoader
===============

The import loader is used to gather all the GemsTracker specific knowledge
for importing model data.

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_Import_ImportLoader
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)





Properties
----------


### $_orgCode

    protected string $_orgCode





* Visibility: **protected**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $currentOrganization

    protected \Gems_User_Organization $currentOrganization





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $project

    public \Gems_Project_ProjectSettings $project





* Visibility: **public**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $_dirs

    protected array $_dirs

The prefix/path location to look for classes.

The standard value is
- <Project_name> => application/classes
- Gems => library/Gems/classes

But an alternative could be:
- Demopulse => application/classes
- Pulse => application/classes
- Gems => library/Gems/classes

* Visibility: **protected**


### $_loader

    protected \MUtil_Loader_PluginLoader $_loader





* Visibility: **protected**


Methods
-------


### getAnswerImporters

    array Gems_Import_ImportLoader::getAnswerImporters(\Gems_Tracker_Survey $survey, string $filename)

Function to load survey specific import translators,
as opposed to the generic answer translators loaded
using $this->getTranslators('answers')



* Visibility: **public**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $filename **string** - &lt;p&gt;Optional, name of file to import&lt;/p&gt;



### getControllerTargetModel

    \MUtil_Model_ModelAbstract Gems_Import_ImportLoader::getControllerTargetModel(string $controller)

The model to use with a controller



* Visibility: **protected**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;



### getDefaultTranslator

    string Gems_Import_ImportLoader::getDefaultTranslator(string $controller, string $filename)

Name of the default import translator



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;
* $filename **string** - &lt;p&gt;Optional, name of file to import&lt;/p&gt;



### getFailureDirectory

    string Gems_Import_ImportLoader::getFailureDirectory(string $controller)

The directory where the file should be stored when the import failed



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;



### getFileImporter

    \Gems_Import_Importer Gems_Import_ImportLoader::getFileImporter(string $filename)





* Visibility: **public**


#### Arguments
* $filename **string** - &lt;p&gt;Name of file to import&lt;/p&gt;



### getFileImportMask

    string Gems_Import_ImportLoader::getFileImportMask()

The regex mask for source filenames, use of / slashes for directory seperator required



* Visibility: **public**




### getFileImportRoot

    string Gems_Import_ImportLoader::getFileImportRoot()

Get the directory to use as the root for automatic import



* Visibility: **public**




### getFilenameController

    string Gems_Import_ImportLoader::getFilenameController(string $filename)

Get the controller that should be linked to the filename



* Visibility: **public**


#### Arguments
* $filename **string** - &lt;p&gt;Name of file to import&lt;/p&gt;



### getImporter

    \Gems_Import_Importer Gems_Import_ImportLoader::getImporter(string $controller, \MUtil_Model_ModelAbstract $targetModel)





* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;
* $targetModel **MUtil_Model_ModelAbstract**



### getOrganizationCode

    string Gems_Import_ImportLoader::getOrganizationCode()

Get the organization name/code used by the long term filename



* Visibility: **public**




### getLongtermFileName

    string Gems_Import_ImportLoader::getLongtermFileName(string $controller)

The file name to use for final storage, minus the extension



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;



### getSuccessDirectory

    string Gems_Import_ImportLoader::getSuccessDirectory(string $controller)

The directory where the file should be stored when the import succeeded



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;



### getTempDirectory

    string Gems_Import_ImportLoader::getTempDirectory()

The directory to use for temporary storage



* Visibility: **public**




### getTranslateAdapter

    \Zend_Translate_Adapter Gems_Import_ImportLoader::getTranslateAdapter()

Returns a translate adaptor



* Visibility: **protected**




### getTranslators

    array Gems_Import_ImportLoader::getTranslators(string $controller, string $filename)

Get the possible translators for the import snippet.



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Name of controller (or other id)&lt;/p&gt;
* $filename **string** - &lt;p&gt;Optional, name of file to import&lt;/p&gt;



### setOrganizationCode

    \Gems_Import_ImportLoader Gems_Import_ImportLoader::setOrganizationCode(string $code)

Set the organization name/code used by the long term filename



* Visibility: **public**


#### Arguments
* $code **string**



### afterRegistry

    void Gems_Loader_TargetLoaderAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### answerRegistryRequest

    boolean Gems_Loader_TargetLoaderAbstract::answerRegistryRequest(string $name, mixed $resource)

Allows the loader to set resources.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of resource to set&lt;/p&gt;
* $resource **mixed** - &lt;p&gt;The resource.&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Loader_TargetLoaderAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### filterRequestNames

    boolean Gems_Loader_TargetLoaderAbstract::filterRequestNames(string $name)

Filters the names that should not be requested.

Can be overriden.

* Visibility: **protected**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string**



### getRegistryRequests

    array Gems_Loader_TargetLoaderAbstract::getRegistryRequests()

Allows the loader to know the resources to set.

Returns those object variables defined by the subclass but not at the level of this definition.

Can be overruled.

* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



### __get

    mixed Gems_Loader_LoaderAbstract::__get($name)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **mixed**



### _cascadedDirs

    array Gems_Loader_LoaderAbstract::_cascadedDirs(array $dirs, string $cascade, boolean $fullClassnameFallback)

Add a subdirectory / sub name to a list of class load paths



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $dirs **array** - &lt;p&gt;prefix =&gt; path&lt;/p&gt;
* $cascade **string** - &lt;p&gt;The sub directories to cascade to&lt;/p&gt;
* $fullClassnameFallback **boolean** - &lt;p&gt;Allows full class name specification instead of just plugin name part&lt;/p&gt;



### _getClass

    mixed Gems_Loader_LoaderAbstract::_getClass(string $name, string $className, array $arguments)

Returns $this->$name, creating the item if it does not yet exist.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The $name of the variable to store this object in.&lt;/p&gt;
* $className **string** - &lt;p&gt;Class name or null if the same as $name, prepending $this-&gt;_dirs.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### _loadClass

    mixed Gems_Loader_LoaderAbstract::_loadClass(string $name, boolean $create, array $arguments)

Create or loads the class. When only loading, this function returns a StaticCall object that
can be invoked lazely.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The class name, minus the part in $this-&gt;_dirs.&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create the object, or only when an \MUtil_Registry_TargetInterface instance.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### addPrefixPath

    \Gems_Loader_LoaderAbstract Gems_Loader_LoaderAbstract::addPrefixPath(string $prefix, $path, boolean $prepend)

Add prefixed paths to the registry of paths



* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $prefix **string**
* $path **mixed**
* $prepend **boolean** - &lt;p&gt;Put path at the beginning of the stack (has no effect when prefix / dir already set)&lt;/p&gt;


