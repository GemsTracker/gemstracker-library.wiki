Gems_Tracker
===============

The tracker is the central access point doing anything with tracks or tokens.

Tracker contains a number of getXxx functions to create Token, Survey,
RespondentTrack, [Survey]SourceInterface and TrackEngine objects.

Tracker also offers \MUtil_Model_ModelAbstract children for RespondentTracks,
Surveys, Tokens and Tracks.

Other object classes accessible through gems_Tracker are TokenLibrary (defines
how tokens are created and checked), TokenSelect (\Gems_Tracker_Token_TokenSelect
extension) and TokenValidator.

Other functions are general utility functions, e.g. checkTrackRounds(), createToken(),
processCompletedTokens() and recalculateTokens().


* Class name: Gems_Tracker
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)
* This class implements: [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


Constants
----------


### DB_DATE_FORMAT

    const DB_DATE_FORMAT = 'yyyy-MM-dd'





### DB_DATETIME_FORMAT

    const DB_DATETIME_FORMAT = 'yyyy-MM-dd HH:mm:ss'





Properties
----------


### $_respTracks

    private array $_respTracks = array()





* Visibility: **private**


### $_sourceClasses

    protected array $_sourceClasses = array('LimeSurvey1m9Database' => 'Lime Survey 1.90 DB', 'LimeSurvey1m91Database' => 'Lime Survey 1.91+ DB', 'LimeSurvey2m00Database' => 'Lime Survey 2.00 DB')

This variable holds all registered source classes, may be changed in derived classes



* Visibility: **protected**


### $_sources

    private array $_sources = array()





* Visibility: **private**


### $_surveys

    private array $_surveys = array()





* Visibility: **private**


### $_tokenLibrary

    private \Gems_Tracker_TokenLibrary $_tokenLibrary





* Visibility: **private**


### $_tokenModels

    private array $_tokenModels = array()





* Visibility: **private**


### $_tokens

    private array $_tokens = array()





* Visibility: **private**


### $_trackEngines

    private array $_trackEngines = array()





* Visibility: **private**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $logger

    protected \Gems_Log $logger





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $session

    protected \Zend_Session $session





* Visibility: **protected**


### $verbose

    public boolean $verbose = false

Set to true to get detailed information on all tracker actions



* Visibility: **public**
* This property is **static**.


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


### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



### _checkUserId

    integer Gems_Tracker::_checkUserId(integer $userId)

Replaces a null or empty userId with that of the current user



* Visibility: **private**


#### Arguments
* $userId **integer**



### addSourceClasses

    mixed Gems_Tracker::addSourceClasses(array $stack)

Add one or more survey sourceclasses



* Visibility: **public**


#### Arguments
* $stack **array** - &lt;p&gt;classname / description array of sourceclasses&lt;/p&gt;



### checkTrackRounds

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::checkTrackRounds(string $batchId, integer $userId, string $cond)

Checks tracks for changes to the the track and round definitions
and corrects them.

Does recalculate changed tracks

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $batchId **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string** - &lt;p&gt;Optional where statement for selecting tracks&lt;/p&gt;



### createRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Tracker_TrackerInterface::createRespondentTrack(integer $respondentId, integer $organizationId, integer $trackId, integer $userId, mixed $respTrackData, array $trackFieldsData)

Create a new track for a patient



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $respondentId **integer** - &lt;p&gt;The real patientId (grs_id_user), not the patientnr (gr2o_patient_nr)&lt;/p&gt;
* $organizationId **integer**
* $trackId **integer**
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $respTrackData **mixed** - &lt;p&gt;Optional array containing field values or the start date.&lt;/p&gt;
* $trackFieldsData **array**



### createToken

    string Gems_Tracker::createToken(array $tokenData, integer $userId)

Creates a new token with a new random token Id



* Visibility: **public**


#### Arguments
* $tokenData **array** - &lt;p&gt;The other new data for the token&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### createTrackClass

    object Gems_Tracker_TrackerInterface::createTrackClass(string $className, mixed $param1, mixed $param2)

Dynamically load and create a [Gems|Project]_Tracker class



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $className **string**
* $param1 **mixed**
* $param2 **mixed**



### filterChangesOnly

    array Gems_Tracker_TrackerInterface::filterChangesOnly(array $oldValues, array $newValues)

Utility function for detecting unchanged values.



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $oldValues **array**
* $newValues **array**



### filterToken

    string Gems_Tracker_TrackerInterface::filterToken(string $tokenId)

Removes all unacceptable characters from the input token and inserts any fixed characters left out



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $tokenId **string**



### getAllCodeFields

    array Gems_Tracker_TrackerInterface::getAllCodeFields()

Returns an array of all field id's for all tracks that have a code id



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getAppointment

    \Gems_Agenda_Appointment Gems_Tracker_TrackerInterface::getAppointment(mixed $appointmentData)

Get an appointment object



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $appointmentData **mixed** - &lt;p&gt;Appointment id or array containing appintment data&lt;/p&gt;



### getAskTokenForm

    \Gems_Tracker_Form_AskTokenForm Gems_Tracker_TrackerInterface::getAskTokenForm(mixed $args_array)

Returns a form to ask for a token



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for Form initiation.&lt;/p&gt;



### getRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Tracker_TrackerInterface::getRespondentTrack(mixed $respTrackData)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $respTrackData **mixed** - &lt;p&gt;Track id or array containing trackdata&lt;/p&gt;



### getRespondentTrackModel

    \Gems_Tracker_Model_RespondentTrackModel Gems_Tracker_TrackerInterface::getRespondentTrackModel()

Load project specific model or general Gems model otherwise



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getRespondentTracks

    array Gems_Tracker_TrackerInterface::getRespondentTracks(integer $respondentId, integer $organizationId, mixed $order)

Get all tracks for a respondent

Specify the optional $order to sort other than on start date

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $respondentId **integer**
* $organizationId **integer**
* $order **mixed** - &lt;p&gt;The column(s) and direction to order by&lt;/p&gt;



### getSource

    \Gems_Tracker_Source_SourceInterface Gems_Tracker_TrackerInterface::getSource(mixed $sourceData)

Retrieve a SourceInterface with a given id

Should only be called by \Gems_Tracker, \Gems_Tracker_Survey or \Gems_Tracker_Token (or should
this one use \Gems_Tracker_Survey instead?)

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $sourceData **mixed** - &lt;p&gt;Gems source id or array containing gems source data&lt;/p&gt;



### getSourceClasses

    array Gems_Tracker_TrackerInterface::getSourceClasses()

Returns all registered source classes



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getSourceDatabaseClasses

    array Gems_Tracker_TrackerInterface::getSourceDatabaseClasses()

Returns all registered database source classes



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getSurvey

    \Gems_Tracker_Survey Gems_Tracker_TrackerInterface::getSurvey(mixed $surveyData)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $surveyData **mixed** - &lt;p&gt;Gems survey id or array containing gems survey data&lt;/p&gt;



### getSurveyBySourceId

    \Gems_Tracker_Survey Gems_Tracker_TrackerInterface::getSurveyBySourceId(mixed $sourceSurveyId, integer $sourceId)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $sourceSurveyId **mixed** - &lt;p&gt;The source survey id&lt;/p&gt;
* $sourceId **integer** - &lt;p&gt;The gems source id of the source&lt;/p&gt;



### getSurveyModel

    \Gems_Tracker_SurveyModel Gems_Tracker_TrackerInterface::getSurveyModel(\Gems_Tracker_Survey $survey, \Gems_Tracker_Source_SourceInterface $source)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $source **[Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)**



### getToken

    \Gems_Tracker_Token Gems_Tracker_TrackerInterface::getToken(mixed $tokenData)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $tokenData **mixed** - &lt;p&gt;Token id or array containing tokendata&lt;/p&gt;



### getTokenFilter

    \Gems_Tracker_Token_TokenFilter Gems_Tracker_TrackerInterface::getTokenFilter()





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTokenLibrary

    \Gems_Tracker_Token_TokenLibrary Gems_Tracker_TrackerInterface::getTokenLibrary()

Use this function only within \Gems_Tracker!!



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTokenModel

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_TrackerInterface::getTokenModel(string $modelClass)

Returns a token model of the specified class with full display information



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $modelClass **string** - &lt;p&gt;Optional class to use instead of StandardTokenModel. Must be subclass.&lt;/p&gt;



### getTokenSelect

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_TrackerInterface::getTokenSelect($fields)

Create a select statement on the token table



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $fields **mixed**



### getTokenValidator

    \Gems_Tracker_Token_TokenValidator Gems_Tracker_TrackerInterface::getTokenValidator()





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTrackDisplayGroups

    array Gems_Tracker_TrackerInterface::getTrackDisplayGroups()

Get the allowed display groups for tracks in this project.



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_TrackerInterface::getTrackEngine(mixed $trackData)





* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $trackData **mixed** - &lt;p&gt;Gems track id or array containing gems track data&lt;/p&gt;



### getTrackEngineClasses

    array Gems_Tracker_TrackerInterface::getTrackEngineClasses()

Returns dummy objects for all registered track engines class names

Instead of creating another object layer all classes defined by
getTrackEngineClassNames() are loaded with dummy data so that the
TrackEngineInterface functions containing general class information
can be used.

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTrackEngineClassNames

    array Gems_Tracker::getTrackEngineClassNames()

Returns all registered track engines class names



* Visibility: **protected**




### getTrackEngineEditSnippets

    array Gems_Tracker_TrackerInterface::getTrackEngineEditSnippets()

Return the edit snippets for editing or creating a new track



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### getTrackEngineList

    array Gems_Tracker_TrackerInterface::getTrackEngineList(boolean $extended, boolean $userCreatableOnly)

Returns all registered track engines classes for use in drop down lists.



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $extended **boolean** - &lt;p&gt;When true return a longer name.&lt;/p&gt;
* $userCreatableOnly **boolean** - &lt;p&gt;Return only the classes that can be created by the user interface&lt;/p&gt;



### getTrackModel

    \Gems_Tracker_Model_TrackModel Gems_Tracker_TrackerInterface::getTrackModel()

Simple function for a default track model.



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)




### processCompletedTokens

    boolean Gems_Tracker_TrackerInterface::processCompletedTokens(integer $respondentId, integer $userId, integer $orgId, boolean $quickCheck)

Checks the token table to see if there are any answered surveys to be processed

If the survey was started (and the token was forwarded to limesurvey) we need to check
if is was completed. If so, we might want to check the track the survey is in to enable
or disable future rounds

Does not reflect changes to tracks or rounds.

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $respondentId **integer** - &lt;p&gt;Id of the respondent to check for or NULL&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $orgId **integer** - &lt;p&gt;Optional Id of the organization to check for&lt;/p&gt;
* $quickCheck **boolean** - &lt;p&gt;Check only tokens with recent gto_start_time&#039;s&lt;/p&gt;



### processTokensBatch

    \Gems_Task_TaskRunnerBatch Gems_Tracker::processTokensBatch(string $batch_id, \Gems_Tracker_Token_TokenSelect $tokenSelect, integer $userId)

Checks the token table to see if there are any answered surveys to be processed

If the survey was started (and the token was forwarded to limesurvey) we need to check
if is was completed. If so, we might want to check the track the survey is in to enable
or disable future rounds

Does not reflect changes to tracks or rounds.

* Visibility: **protected**


#### Arguments
* $batch_id **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $tokenSelect **[Gems_Tracker_Token_TokenSelect](Gems_Tracker_Token_TokenSelect.md)** - &lt;p&gt;Select statements selecting tokens&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### recalculateTokens

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::recalculateTokens(string $batch_id, integer $userId, string $cond)

Recalculates all token dates, timing and results
and outputs text messages.

Does not reflect changes to tracks or rounds.

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $batch_id **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string**



### recalcTrackFields

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::recalcTrackFields(string $batchId, integer $userId, string $cond)

Recalculates the fields in tracks.

Does recalculate changed tracks

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $batchId **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string** - &lt;p&gt;Optional where statement for selecting tracks&lt;/p&gt;



### refreshTokenAttributes

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::refreshTokenAttributes(string $batch_id, string $cond)

Refreshes the tokens in the source



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $batch_id **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $cond **string** - &lt;p&gt;An optional where statement&lt;/p&gt;



### removeToken

    \Gems_Tracker Gems_Tracker_TrackerInterface::removeToken(string|\Gems_Tracker_Token $token)

Remove token from cache for saving memory



* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $token **string|[string](Gems_Tracker_Token.md)**



### synchronizeSources

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::synchronizeSources(integer $sourceId, integer $userId)

Recalculates all token dates, timing and results
and outputs text messages.

Does not reflect changes to tracks or rounds.

* Visibility: **public**
* This method is defined by [Gems_Tracker_TrackerInterface](Gems_Tracker_TrackerInterface.md)


#### Arguments
* $sourceId **integer** - &lt;p&gt;A source identifier&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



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


