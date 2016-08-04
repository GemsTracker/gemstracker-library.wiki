Gems_Loader
===============

LoaderAbstract is used for classes that chain from \Gems_Loader and that thus allow
projects to overrule the original implementation.

I.e if you create a class <Project_name>_Model or <Project_name>_Util, that class is loaded
automatically instead of \Gems_Model or \Gems_Util. <Project_name>_Model should be a subclass
of \Gems_Model.

You can set more than one overrule level. I.e. you can specify the class chain Demopulse,
Pulse, Gems. The loader will then always look first in Demopulse, then in Pulse and
lastly in Gems.

The class inherits from \MUtil_Registry_Source as the chained classes may have values
that should be set automatically, e.g. from \Zend_Registry.


* Class name: Gems_Loader
* Namespace: 
* Parent class: [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)





Properties
----------


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $events

    protected \Gems_Events $events





* Visibility: **protected**


### $export

    protected \Gems_Export $export





* Visibility: **protected**


### $importLoader

    protected \Gems_Import_ImportLoader $importLoader





* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $models

    protected \Gems_Model $models





* Visibility: **protected**


### $pdf

    protected \Gems_Pdf $pdf





* Visibility: **protected**


### $respondentexport

    protected \Gems_Export_RespondentExport $respondentexport





* Visibility: **protected**


### $roles

    protected \Gems_Roles $roles





* Visibility: **protected**


### $selector

    protected \Gems_Selector $selector





* Visibility: **protected**


### $snippetLoader

    protected \Gems_Snippets_SnippetLoader $snippetLoader





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $upgrades

    protected \Gems_Upgrades $upgrades





* Visibility: **protected**


### $userLoader

    protected \Gems_User_UserLoader $userLoader





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $versions

    protected \Gems_Versions $versions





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


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


Methods
-------


### createMenu

    \Gems_Menu Gems_Loader::createMenu(\GemsEscort $escort)

Load project specific menu or general Gems menu otherwise



* Visibility: **public**


#### Arguments
* $escort **[GemsEscort](GemsEscort.md)**



### getAgenda

    \Gems_Agenda Gems_Loader::getAgenda()





* Visibility: **public**




### getCurrentUser

    \Gems_User_User Gems_Loader::getCurrentUser()





* Visibility: **public**




### getEvents

    \Gems_Events Gems_Loader::getEvents()





* Visibility: **public**




### getExport

    \Gems_Export Gems_Loader::getExport()





* Visibility: **public**




### getExportModelSource

    \Gems_Export Gems_Loader::getExportModelSource($exportModelSourceName)





* Visibility: **public**


#### Arguments
* $exportModelSourceName **mixed**



### getInstance

    mixed Gems_Loader::getInstance(string $name, \MUtil_Model_ModelAbstract $model, array $data)

Returns an instance (row) of the the model, this allows for easy loading of instances

Best usage would be to load from within the model, so return type can be
fixed there and code completion would work like desired

* Visibility: **public**


#### Arguments
* $name **string**
* $model **MUtil_Model_ModelAbstract**
* $data **array**



### getImportLoader

    \Gems_Import_ImportLoader Gems_Loader::getImportLoader()





* Visibility: **public**




### getMail

    \Gems_Mail Gems_Loader::getMail($charset)





* Visibility: **public**


#### Arguments
* $charset **mixed**



### getMailLoader

    \Gems_Mail_MailLoader Gems_Loader::getMailLoader()





* Visibility: **public**




### getMailTargets

    mixed Gems_Loader::getMailTargets()





* Visibility: **public**




### getMenu

    \Gems_Menu Gems_Loader::getMenu()

Get the project specific menu or general Gems menu otherwise



* Visibility: **public**




### getMessenger

    \Zend_Controller_Action_Helper_FlashMessenger Gems_Loader::getMessenger()





* Visibility: **public**




### getModels

    \Gems_Model Gems_Loader::getModels()





* Visibility: **public**




### getOrganization

    \Gems_User_Organization Gems_Loader::getOrganization(integer $organizationId)

Returns an organization object, initiated from the database.



* Visibility: **public**


#### Arguments
* $organizationId **integer** - &lt;p&gt;Optional, uses current user when empty&lt;/p&gt;



### getPdf

    \Gems_Pdf Gems_Loader::getPdf()





* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Loader::getRespondent(string $patientId, integer $organizationId, integer $respondentId)

Get a respondent object



* Visibility: **public**


#### Arguments
* $patientId **string** - &lt;p&gt;Patient number, you can use $respondentId instead&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $respondentId **integer** - &lt;p&gt;Optional respondent id, used when patient id is empty&lt;/p&gt;



### getRespondentExport

    \Gems_Export_RespondentExport Gems_Loader::getRespondentExport()

Get a new respondentExport



* Visibility: **public**




### getRoles

    \Gems_Roles Gems_Loader::getRoles(\GemsEscort $escort)





* Visibility: **public**


#### Arguments
* $escort **[GemsEscort](GemsEscort.md)**



### getSelector

    \Gems_Selector Gems_Loader::getSelector()





* Visibility: **public**




### getSnippetLoader

    \Gems_Snippets_SnippetLoader Gems_Loader::getSnippetLoader($container)





* Visibility: **public**


#### Arguments
* $container **mixed**



### getTaskRunnerBatch

    \Gems_Task_TaskRunnerBatch Gems_Loader::getTaskRunnerBatch(\type $id, \MUtil_Batch_Stack_Stackinterface $stack)





* Visibility: **public**


#### Arguments
* $id **type**
* $stack **MUtil_Batch_Stack_Stackinterface** - &lt;p&gt;Optional different stack than session stack&lt;/p&gt;



### getTestExport

    \Gems_Export Gems_Loader::getTestExport()





* Visibility: **public**




### getTracker

    \Gems_Tracker_TrackerInterface Gems_Loader::getTracker()





* Visibility: **public**




### getUpgrades

    \Gems_Upgrades Gems_Loader::getUpgrades()





* Visibility: **public**




### getUser

    \Gems_User_User Gems_Loader::getUser(string $login_name, integer $organization)





* Visibility: **public**


#### Arguments
* $login_name **string**
* $organization **integer**



### getUserLoader

    \Gems_User_UserLoader Gems_Loader::getUserLoader()





* Visibility: **public**




### getUtil

    \Gems_Util Gems_Loader::getUtil()





* Visibility: **public**




### getVersions

    \Gems_Versions Gems_Loader::getVersions()





* Visibility: **public**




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


