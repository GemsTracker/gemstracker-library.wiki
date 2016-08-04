Gems_Events
===============

Per project overruleable event processing engine

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_Events
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)



Constants
----------


### TRACK_CALCULATION_EVENT

    const TRACK_CALCULATION_EVENT = 'Track/Calculate'





### TRACK_COMPLETION_EVENT

    const TRACK_COMPLETION_EVENT = 'Track/Completed'





### TRACK_FIELDUPDATE_EVENT

    const TRACK_FIELDUPDATE_EVENT = 'Track/FieldUpdate'





### ROUND_CHANGED_EVENT

    const ROUND_CHANGED_EVENT = 'Round/Changed'





### SURVEY_BEFORE_ANSWERING_EVENT

    const SURVEY_BEFORE_ANSWERING_EVENT = 'Survey/BeforeAnswering'





### SURVEY_COMPLETION_EVENT

    const SURVEY_COMPLETION_EVENT = 'Survey/Completed'





### SURVEY_DISPLAY_EVENT

    const SURVEY_DISPLAY_EVENT = 'Survey/Display'





Properties
----------


### $_eventClasses

    protected array $_eventClasses = array(self::TRACK_CALCULATION_EVENT => 'Gems_Event_TrackCalculationEventInterface', self::TRACK_COMPLETION_EVENT => 'Gems_Event_TrackCompletedEventInterface', self::TRACK_FIELDUPDATE_EVENT => 'Gems_Event_TrackFieldUpdateEventInterface', self::ROUND_CHANGED_EVENT => 'Gems_Event_RoundChangedEventInterface', self::SURVEY_BEFORE_ANSWERING_EVENT => 'Gems_Event_SurveyBeforeAnsweringEventInterface', self::SURVEY_COMPLETION_EVENT => 'Gems_Event_SurveyCompletedEventInterface', self::SURVEY_DISPLAY_EVENT => 'Gems_Event_SurveyDisplayEventInterface')

Each event type must implement an event class or interface derived
from EventInterface specified in this array.



* Visibility: **protected**


### $util

    protected \Gems_Util $util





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


### _getEventClass

    string Gems_Events::_getEventClass(string $eventType)

Lookup event class for an event type. This class or interfce should at the very least
implement the EventInterface.



* Visibility: **protected**


#### Arguments
* $eventType **string** - &lt;p&gt;The type (i.e. lookup directory) to find the associated class for&lt;/p&gt;



### _getEventDirs

    array Gems_Events::_getEventDirs(string $eventType)





* Visibility: **protected**


#### Arguments
* $eventType **string** - &lt;p&gt;An event subdirectory (may contain multiple levels split by &#039;/&#039;&lt;/p&gt;



### _listEvents

    \Gems_tracker_TrackerEventInterface Gems_Events::_listEvents(string $eventType)

Returns a list of selectable events with an empty element as the first option.



* Visibility: **protected**


#### Arguments
* $eventType **string** - &lt;p&gt;The type (i.e. lookup directory with an associated class) of the events to list&lt;/p&gt;



### _loadEvent

    \Gems_tracker_TrackerEventInterface Gems_Events::_loadEvent(string $eventName, string $eventType)

Loads and initiates an event class and returns the class (without triggering the event itself).



* Visibility: **protected**


#### Arguments
* $eventName **string** - &lt;p&gt;The class name of the individual event to load&lt;/p&gt;
* $eventType **string** - &lt;p&gt;The type (i.e. lookup directory with an associated class) of the event&lt;/p&gt;



### listRoundChangedEvents

    array Gems_Events::listRoundChangedEvents()





* Visibility: **public**




### listSurveyBeforeAnsweringEvents

    array Gems_Events::listSurveyBeforeAnsweringEvents()





* Visibility: **public**




### listSurveyCompletionEvents

    array Gems_Events::listSurveyCompletionEvents()





* Visibility: **public**




### listSurveyDisplayEvents

    array Gems_Events::listSurveyDisplayEvents()





* Visibility: **public**




### listTrackCalculationEvents

    array Gems_Events::listTrackCalculationEvents()





* Visibility: **public**




### listTrackCompletionEvents

    array Gems_Events::listTrackCompletionEvents()





* Visibility: **public**




### listTrackFieldUpdateEvents

    array Gems_Events::listTrackFieldUpdateEvents()





* Visibility: **public**




### loadRoundChangedEvent

    \Gems_Event_RoundChangedEventInterface Gems_Events::loadRoundChangedEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadSurveyBeforeAnsweringEvent

    \Gems_Event_SurveyBeforeAnsweringEventInterface Gems_Events::loadSurveyBeforeAnsweringEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadSurveyCompletionEvent

    \Gems_Event_SurveyCompletedEventInterface Gems_Events::loadSurveyCompletionEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadSurveyDisplayEvent

    \Gems_Event_SurveyDisplayEventInterface Gems_Events::loadSurveyDisplayEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadTrackCalculationEvent

    \Gems_Event_TrackCalculationEventInterface Gems_Events::loadTrackCalculationEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadTrackCompletionEvent

    \Gems_Event_TrackCompletedEventInterface Gems_Events::loadTrackCompletionEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



### loadTrackFieldUpdateEvent

    \Gems_TrackFieldUpdateEventInterface Gems_Events::loadTrackFieldUpdateEvent(string $eventName)





* Visibility: **public**


#### Arguments
* $eventName **string**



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


