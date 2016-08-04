Gems_Util
===============

Class for general utility functions and access to general utility classes.

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_Util
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)





Properties
----------


### $basepath

    protected \Gems_Util_BasePath $basepath





* Visibility: **protected**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $dbLookup

    protected \Gems_Util_DbLookup $dbLookup





* Visibility: **protected**


### $localized

    protected \Gems_Util_Localized $localized





* Visibility: **protected**


### $monitor

    protected \Gems\Util\Monitor $monitor





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $receptionCodeLibrary

    protected \Gems_Util_ReceptionCodeLibrary $receptionCodeLibrary





* Visibility: **protected**


### $requestCache

    protected \Gems_Util_RequestCache $requestCache





* Visibility: **protected**


### $tokenData

    protected \Gems_Util_TokenData $tokenData





* Visibility: **protected**


### $trackData

    protected \Gems_Util_TrackData $trackData





* Visibility: **protected**


### $translated

    protected \Gems_Util_Translated $translated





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


### getConsent

    \Gems\Util\ConsentCode Gems_Util::getConsent(string $description)

Returns a single consent code object.



* Visibility: **public**


#### Arguments
* $description **string**



### getConsentRejected

    string Gems_Util::getConsentRejected()

Retrieve the consentCODE to use for rejected responses by the survey system
The mapping of actual consents to consentCODEs is done in the gems__consents table



* Visibility: **public**




### getConsentTypes

    array Gems_Util::getConsentTypes()

Retrieve the array of possible consentCODEs to use for responses by the survey system
The mapping of actual consents to consentCODEs is done in the gems__consents table



* Visibility: **public**




### getConsentUnknown

    string Gems_Util::getConsentUnknown()

Get the code for an unknwon user consent

This is de consent description from gems__consents, not the consentCODE

* Visibility: **public**




### getCronJobLock

    \Gems_Util_LockFile Gems_Util::getCronJobLock()

Returns the cron job lock



* Visibility: **public**




### getCurrentURI

    string Gems_Util::getCurrentURI(string $subpath)

Returns the current 'base site' url, optionally with a subpath.



* Visibility: **public**


#### Arguments
* $subpath **string** - &lt;p&gt;Optional string&lt;/p&gt;



### getDefaultConsent

    string Gems_Util::getDefaultConsent()

Get the default user consent

This is de consent description from gems__consents, not the consentCODE

* Visibility: **public**




### getDbLookup

    \Gems_Util_DbLookup Gems_Util::getDbLookup()





* Visibility: **public**




### getImageUri

    mixed Gems_Util::getImageUri($imageFile)





* Visibility: **public**


#### Arguments
* $imageFile **mixed**



### getLocalized

    \Gems_Util_Localized Gems_Util::getLocalized()





* Visibility: **public**




### getMaintenanceLock

    \Gems_Util_LockFile Gems_Util::getMaintenanceLock()

Returns the maintenance lock



* Visibility: **public**




### getMonitor

    \Gems\Util\Monitor Gems_Util::getMonitor()

Returns the job monitor



* Visibility: **public**




### getReceptionCode

    \Gems_Util_ReceptionCode Gems_Util::getReceptionCode(string $code)

Returns a single reception code object.



* Visibility: **public**


#### Arguments
* $code **string**



### getReceptionCodeLibrary

    \Gems_Util_ReceptionCodeLibrary Gems_Util::getReceptionCodeLibrary()

Returns a



* Visibility: **public**




### getRequestCache

    \Gems_Util_RequestCache Gems_Util::getRequestCache(string $sourceAction, boolean $readonly)





* Visibility: **public**


#### Arguments
* $sourceAction **string** - &lt;p&gt;The action to get the cache from if not the current one.&lt;/p&gt;
* $readonly **boolean** - &lt;p&gt;Optional, tell the cache not to store any new values&lt;/p&gt;



### getTokenData

    \Gems_Util_TokenData Gems_Util::getTokenData()





* Visibility: **public**




### getTrackData

    \Gems_Util_TrackData Gems_Util::getTrackData()





* Visibility: **public**




### getTranslated

    \Gems_Util_Translated Gems_Util::getTranslated()





* Visibility: **public**




### isAllowedIP

    boolean Gems_Util::isAllowedIP(string $ip, string $ipRanges)

Checks if a given IP is allowed according to a set
of IP addresses / ranges.

Multiple addresses/ranges are separated by a colon,
an individual range takes the form of
10.0.0.0-10.0.0.255 (subnet masks are not supported)

* Visibility: **public**


#### Arguments
* $ip **string**
* $ipRanges **string**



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


