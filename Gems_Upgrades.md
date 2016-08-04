Gems_Upgrades
===============

Short description for Upgrades

Long description for class Upgrades (if any)...


* Class name: Gems_Upgrades
* Namespace: 
* Parent class: [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)





Properties
----------


### $_context

    protected mixed $_context = null





* Visibility: **protected**


### $_upgradeStack

    protected mixed $_upgradeStack = array()





* Visibility: **protected**


### $_messages

    protected mixed $_messages = array()





* Visibility: **protected**


### $originalFile

    protected \Zend_Config $originalFile

Holds the inital config file



* Visibility: **protected**


### $upgradeFile

    protected \Zend_Config $upgradeFile

Holds the config file specific to this environment



* Visibility: **protected**


### $_batch

    protected \Gems_Task_TaskRunnerBatch $_batch





* Visibility: **protected**


### $_info

    protected \Zend_Config_Ini $_info





* Visibility: **protected**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $project

    public \Gems_Project_ProjectSettings $project





* Visibility: **public**


### $translate

    public \Zend_Translate_Adapter $translate





* Visibility: **public**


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


### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



### Upgrade143to150

    mixed Gems_Upgrades::Upgrade143to150()

To upgrade from 143 to 15 we need to do some work:
1. execute db patches 42 and 43
2. create new tables



* Visibility: **public**




### Upgrade150to151

    mixed Gems_Upgrades::Upgrade150to151()

To upgrade to 1.5.1 just execute patchlevel 44



* Visibility: **public**




### Upgrade151to152

    mixed Gems_Upgrades::Upgrade151to152()

To upgrade to 1.5.2 just execute patchlevel 45



* Visibility: **public**




### Upgrade152to153

    mixed Gems_Upgrades::Upgrade152to153()

To upgrade to 1.5.2 just execute patchlevel 46



* Visibility: **public**




### Upgrade153to154

    mixed Gems_Upgrades::Upgrade153to154()

To upgrade to 1.5.4 just execute patchlevel 47



* Visibility: **public**




### Upgrade154to155

    mixed Gems_Upgrades::Upgrade154to155()

To upgrade to 1.5.5 just execute patchlevel 48



* Visibility: **public**




### Upgrade155to156

    mixed Gems_Upgrades::Upgrade155to156()

To upgrade to 1.5.6 just execute patchlevel 49



* Visibility: **public**




### Upgrade156to157

    mixed Gems_Upgrades::Upgrade156to157()

To upgrade to 1.5.7 just execute patchlevel 50



* Visibility: **public**




### Upgrade157to16

    mixed Gems_Upgrades::Upgrade157to16()

To upgrade to 1.6 just execute patchlevel 51



* Visibility: **public**




### Upgrade16to161

    mixed Gems_Upgrades::Upgrade16to161()

To upgrade to 1.6.1 just execute patchlevel 52



* Visibility: **public**




### Upgrade161to162

    mixed Gems_Upgrades::Upgrade161to162()

To upgrade to 1.6.2 just execute patchlevel 53



* Visibility: **public**




### Upgrade162to163

    mixed Gems_Upgrades::Upgrade162to163()

To upgrade to 1.6.3 just execute patchlevel 54



* Visibility: **public**




### Upgrade163to164

    mixed Gems_Upgrades::Upgrade163to164()

To upgrade to 1.6.4 just execute patchlevel 55



* Visibility: **public**




### Upgrade164to170

    mixed Gems_Upgrades::Upgrade164to170()

To upgrade to 1.7.0



* Visibility: **public**




### Upgrade170to171

    mixed Gems_Upgrades::Upgrade170to171()

To upgrade to 1.7.1



* Visibility: **public**




### Upgrade171to172

    mixed Gems_Upgrades::Upgrade171to172()

To upgrade to 1.7.2



* Visibility: **public**




### Upgrade172to181

    mixed Gems_Upgrades::Upgrade172to181()

To upgrade to 1.8.1



* Visibility: **public**




### _

    string Gems_UpgradesAbstract::_(string $messageId, \type $locale)

Proxy to the translate object



* Visibility: **protected**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $messageId **string**
* $locale **type**



### addMessage

    mixed Gems_UpgradesAbstract::addMessage(string $message)

Add a message to the stack



* Visibility: **protected**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $message **string**



### clearMessages

    mixed Gems_UpgradesAbstract::clearMessages()

Reset the message stack



* Visibility: **protected**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)




### execute

    false|integer Gems_UpgradesAbstract::execute(string $context, integer|null $to, integer|null $from)

Execute upgrades for the given $context

When no $to or $from are given, the given $context will be upgraded from the current level
to the max level. Otherwise the $from and/or $to will be used to determine what upgrades
to execute.

* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string** - &lt;p&gt;The context to execute the upgrades for&lt;/p&gt;
* $to **integer|null** - &lt;p&gt;The level to upgrade to&lt;/p&gt;
* $from **integer|null** - &lt;p&gt;The level to start the upgrade on&lt;/p&gt;



### getContext

    string Gems_UpgradesAbstract::getContext()

Retrieve the current context



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)




### getLevel

    integer Gems_UpgradesAbstract::getLevel(string $context)

Get the current upgrade level for the given $context



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string**



### getMaxLevel

    integer Gems_UpgradesAbstract::getMaxLevel(string|null $context)

Get the highest level for the given $context



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string|null**



### getNextLevel

    \type Gems_UpgradesAbstract::getNextLevel(\type $context, \type $level)

Get the next level for a given level and context

When context is null, it will get the current context
When level is null, it will get the current level

* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **type**
* $level **type**



### getMessages

    array Gems_UpgradesAbstract::getMessages()

Get all messages that were recorded during the upgrade process



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)




### getUpgrades

    array Gems_UpgradesAbstract::getUpgrades(string $context)

Retrieve the upgrades for a certain context, will return an empty array when nothing present.



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string**



### getUpgradesInfo

    array Gems_UpgradesAbstract::getUpgradesInfo(string $requestedContext)

Retrieve info about the $requestedContext or all contexts when omitted



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $requestedContext **string**



### register

    boolean Gems_UpgradesAbstract::register(array|string $callback, string $info, integer $index, string $context)

Register an upgrade in the stack, it can be executed by using $this->execute

Index and context are optional and will be generated when omitted. For the
user interface to be clear $info should provide a good description of what
the upgrade does.

* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $callback **array|string** - &lt;p&gt;A valid callback, either string for a method of the current class or array otherwise&lt;/p&gt;
* $info **string** - &lt;p&gt;A descriptive message about what this upgrade does&lt;/p&gt;
* $index **integer** - &lt;p&gt;The number of the upgrade&lt;/p&gt;
* $context **string** - &lt;p&gt;The context to which this upgrade applies&lt;/p&gt;



### setBatch

    mixed Gems_UpgradesAbstract::setBatch(\Gems_Task_TaskRunnerBatch $batch)

Set the batch to use



* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**



### setContext

    mixed Gems_UpgradesAbstract::setContext(string $context)

Change the active context

Usefull when adding upgrades in the construct to save typing

* Visibility: **public**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string**



### setLevel

    mixed Gems_UpgradesAbstract::setLevel(string $context, integer $level, boolean $force)

Set the upgrade level for the given $context to a certain level

Will only update when the $level is higher than the achieved level, unless
when $force = true when it will always update.

* Visibility: **protected**
* This method is defined by [Gems_UpgradesAbstract](Gems_UpgradesAbstract.md)


#### Arguments
* $context **string**
* $level **integer**
* $force **boolean**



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


