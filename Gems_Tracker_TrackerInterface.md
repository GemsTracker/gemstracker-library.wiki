Gems_Tracker_TrackerInterface
===============

This interface lists all API-level methods in the Tracker class.

This interface only exists to prevent the \Gems_Loader_TargetLoaderAbstract
functions of being accessible when working with a tracker. Do not create
a second implementation is this interface but always create a subclass of
the \Gems_Tracker class.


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


* Interface name: Gems_Tracker_TrackerInterface
* Namespace: 
* This is an **interface**






Methods
-------


### checkTrackRounds

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::checkTrackRounds(string $batchId, integer $userId, string $cond)

Checks tracks for changes to the the track and round definitions
and corrects them.

Does recalculate changed tracks

* Visibility: **public**


#### Arguments
* $batchId **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string** - &lt;p&gt;Optional where statement for selecting tracks&lt;/p&gt;



### createRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Tracker_TrackerInterface::createRespondentTrack(integer $respondentId, integer $organizationId, integer $trackId, integer $userId, mixed $respTrackData, array $trackFieldsData)

Create a new track for a patient



* Visibility: **public**


#### Arguments
* $respondentId **integer** - &lt;p&gt;The real patientId (grs_id_user), not the patientnr (gr2o_patient_nr)&lt;/p&gt;
* $organizationId **integer**
* $trackId **integer**
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $respTrackData **mixed** - &lt;p&gt;Optional array containing field values or the start date.&lt;/p&gt;
* $trackFieldsData **array**



### createTrackClass

    object Gems_Tracker_TrackerInterface::createTrackClass(string $className, mixed $param1, mixed $param2)

Dynamically load and create a [Gems|Project]_Tracker class



* Visibility: **public**


#### Arguments
* $className **string**
* $param1 **mixed**
* $param2 **mixed**



### filterChangesOnly

    array Gems_Tracker_TrackerInterface::filterChangesOnly(array $oldValues, array $newValues)

Utility function for detecting unchanged values.



* Visibility: **public**


#### Arguments
* $oldValues **array**
* $newValues **array**



### filterToken

    string Gems_Tracker_TrackerInterface::filterToken(string $tokenId)

Removes all unacceptable characters from the input token and inserts any fixed characters left out



* Visibility: **public**


#### Arguments
* $tokenId **string**



### getAllCodeFields

    array Gems_Tracker_TrackerInterface::getAllCodeFields()

Returns an array of all field id's for all tracks that have a code id



* Visibility: **public**




### getAppointment

    \Gems_Agenda_Appointment Gems_Tracker_TrackerInterface::getAppointment(mixed $appointmentData)

Get an appointment object



* Visibility: **public**


#### Arguments
* $appointmentData **mixed** - &lt;p&gt;Appointment id or array containing appintment data&lt;/p&gt;



### getAskTokenForm

    \Gems_Tracker_Form_AskTokenForm Gems_Tracker_TrackerInterface::getAskTokenForm(mixed $args_array)

Returns a form to ask for a token



* Visibility: **public**


#### Arguments
* $args_array **mixed** - &lt;p&gt;\MUtil_Ra::args array for Form initiation.&lt;/p&gt;



### getRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Tracker_TrackerInterface::getRespondentTrack(mixed $respTrackData)





* Visibility: **public**


#### Arguments
* $respTrackData **mixed** - &lt;p&gt;Track id or array containing trackdata&lt;/p&gt;



### getRespondentTracks

    array Gems_Tracker_TrackerInterface::getRespondentTracks(integer $respondentId, integer $organizationId, mixed $order)

Get all tracks for a respondent

Specify the optional $order to sort other than on start date

* Visibility: **public**


#### Arguments
* $respondentId **integer**
* $organizationId **integer**
* $order **mixed** - &lt;p&gt;The column(s) and direction to order by&lt;/p&gt;



### getRespondentTrackModel

    \Gems_Tracker_Model_RespondentTrackModel Gems_Tracker_TrackerInterface::getRespondentTrackModel()

Load project specific model or general Gems model otherwise



* Visibility: **public**




### getSource

    \Gems_Tracker_Source_SourceInterface Gems_Tracker_TrackerInterface::getSource(mixed $sourceData)

Retrieve a SourceInterface with a given id

Should only be called by \Gems_Tracker, \Gems_Tracker_Survey or \Gems_Tracker_Token (or should
this one use \Gems_Tracker_Survey instead?)

* Visibility: **public**


#### Arguments
* $sourceData **mixed** - &lt;p&gt;Gems source id or array containing gems source data&lt;/p&gt;



### getSourceClasses

    array Gems_Tracker_TrackerInterface::getSourceClasses()

Returns all registered source classes



* Visibility: **public**




### getSourceDatabaseClasses

    array Gems_Tracker_TrackerInterface::getSourceDatabaseClasses()

Returns all registered database source classes



* Visibility: **public**




### getSurvey

    \Gems_Tracker_Survey Gems_Tracker_TrackerInterface::getSurvey(mixed $surveyData)





* Visibility: **public**


#### Arguments
* $surveyData **mixed** - &lt;p&gt;Gems survey id or array containing gems survey data&lt;/p&gt;



### getSurveyBySourceId

    \Gems_Tracker_Survey Gems_Tracker_TrackerInterface::getSurveyBySourceId(mixed $sourceSurveyId, integer $sourceId)





* Visibility: **public**


#### Arguments
* $sourceSurveyId **mixed** - &lt;p&gt;The source survey id&lt;/p&gt;
* $sourceId **integer** - &lt;p&gt;The gems source id of the source&lt;/p&gt;



### getSurveyModel

    \Gems_Tracker_SurveyModel Gems_Tracker_TrackerInterface::getSurveyModel(\Gems_Tracker_Survey $survey, \Gems_Tracker_Source_SourceInterface $source)





* Visibility: **public**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $source **[Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)**



### getToken

    \Gems_Tracker_Token Gems_Tracker_TrackerInterface::getToken(mixed $tokenData)





* Visibility: **public**


#### Arguments
* $tokenData **mixed** - &lt;p&gt;Token id or array containing tokendata&lt;/p&gt;



### getTokenFilter

    \Gems_Tracker_Token_TokenFilter Gems_Tracker_TrackerInterface::getTokenFilter()





* Visibility: **public**




### getTokenLibrary

    \Gems_Tracker_Token_TokenLibrary Gems_Tracker_TrackerInterface::getTokenLibrary()

Use this function only within \Gems_Tracker!!



* Visibility: **public**




### getTokenModel

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_TrackerInterface::getTokenModel(string $modelClass)

Returns a token model of the specified class with full display information



* Visibility: **public**


#### Arguments
* $modelClass **string** - &lt;p&gt;Optional class to use instead of StandardTokenModel. Must be subclass.&lt;/p&gt;



### getTokenSelect

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_TrackerInterface::getTokenSelect($fields)

Create a select statement on the token table



* Visibility: **public**


#### Arguments
* $fields **mixed**



### getTokenValidator

    \Gems_Tracker_Token_TokenValidator Gems_Tracker_TrackerInterface::getTokenValidator()





* Visibility: **public**




### getTrackDisplayGroups

    array Gems_Tracker_TrackerInterface::getTrackDisplayGroups()

Get the allowed display groups for tracks in this project.



* Visibility: **public**




### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_TrackerInterface::getTrackEngine(mixed $trackData)





* Visibility: **public**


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




### getTrackEngineEditSnippets

    array Gems_Tracker_TrackerInterface::getTrackEngineEditSnippets()

Return the edit snippets for editing or creating a new track



* Visibility: **public**




### getTrackEngineList

    array Gems_Tracker_TrackerInterface::getTrackEngineList(boolean $extended, boolean $userCreatableOnly)

Returns all registered track engines classes for use in drop down lists.



* Visibility: **public**


#### Arguments
* $extended **boolean** - &lt;p&gt;When true return a longer name.&lt;/p&gt;
* $userCreatableOnly **boolean** - &lt;p&gt;Return only the classes that can be created by the user interface&lt;/p&gt;



### getTrackModel

    \Gems_Tracker_Model_TrackModel Gems_Tracker_TrackerInterface::getTrackModel()

Simple function for a default track model.



* Visibility: **public**




### processCompletedTokens

    boolean Gems_Tracker_TrackerInterface::processCompletedTokens(integer $respondentId, integer $userId, integer $orgId, boolean $quickCheck)

Checks the token table to see if there are any answered surveys to be processed

If the survey was started (and the token was forwarded to limesurvey) we need to check
if is was completed. If so, we might want to check the track the survey is in to enable
or disable future rounds

Does not reflect changes to tracks or rounds.

* Visibility: **public**


#### Arguments
* $respondentId **integer** - &lt;p&gt;Id of the respondent to check for or NULL&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $orgId **integer** - &lt;p&gt;Optional Id of the organization to check for&lt;/p&gt;
* $quickCheck **boolean** - &lt;p&gt;Check only tokens with recent gto_start_time&#039;s&lt;/p&gt;



### recalculateTokens

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::recalculateTokens(string $batch_id, integer $userId, string $cond)

Recalculates all token dates, timing and results
and outputs text messages.

Does not reflect changes to tracks or rounds.

* Visibility: **public**


#### Arguments
* $batch_id **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string**



### recalcTrackFields

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::recalcTrackFields(string $batchId, integer $userId, string $cond)

Recalculates the fields in tracks.

Does recalculate changed tracks

* Visibility: **public**


#### Arguments
* $batchId **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $cond **string** - &lt;p&gt;Optional where statement for selecting tracks&lt;/p&gt;



### refreshTokenAttributes

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::refreshTokenAttributes(string $batch_id, string $cond)

Refreshes the tokens in the source



* Visibility: **public**


#### Arguments
* $batch_id **string** - &lt;p&gt;A unique identifier for the current batch&lt;/p&gt;
* $cond **string** - &lt;p&gt;An optional where statement&lt;/p&gt;



### removeToken

    \Gems_Tracker Gems_Tracker_TrackerInterface::removeToken(string|\Gems_Tracker_Token $token)

Remove token from cache for saving memory



* Visibility: **public**


#### Arguments
* $token **string|[string](Gems_Tracker_Token.md)**



### synchronizeSources

    \Gems_Task_TaskRunnerBatch Gems_Tracker_TrackerInterface::synchronizeSources(integer $sourceId, integer $userId)

Recalculates all token dates, timing and results
and outputs text messages.

Does not reflect changes to tracks or rounds.

* Visibility: **public**


#### Arguments
* $sourceId **integer** - &lt;p&gt;A source identifier&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;


