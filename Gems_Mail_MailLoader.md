Gems_Mail_MailLoader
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


* Class name: Gems_Mail_MailLoader
* Namespace: 
* Parent class: [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $mailTargets

    protected array $mailTargets = array('staff' => 'Staff', 'respondent' => 'Respondent', 'token' => 'Token', 'staffPassword' => 'Password reset')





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


### getMailElements

    \Gems_Mail_MailElements Gems_Mail_MailLoader::getMailElements()

Return the mail elements helper class



* Visibility: **public**




### getMailer

    \Gems_Mail_MailerAbstract Gems_Mail_MailLoader::getMailer(\[type] $target, $id, $orgId)

Get the correct mailer class from the given target



* Visibility: **public**


#### Arguments
* $target **[type]** - &lt;p&gt;mailtarget (lowercase)&lt;/p&gt;
* $id **mixed**
* $orgId **mixed**



### getMailTargets

    Array Gems_Mail_MailLoader::getMailTargets()

Get the possible mailtargets



* Visibility: **public**




### getMailForm

    \Gems_Mail_MailForm Gems_Mail_MailLoader::getMailForm()

Get default mailform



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


