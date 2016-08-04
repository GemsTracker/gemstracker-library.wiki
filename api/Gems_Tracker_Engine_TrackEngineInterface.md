Gems_Tracker_Engine_TrackEngineInterface
===============






* Interface name: Gems_Tracker_Engine_TrackEngineInterface
* Namespace: 
* This is an **interface**






Methods
-------


### __construct

    mixed Gems_Tracker_Engine_TrackEngineInterface::__construct(array $trackData)





* Visibility: **public**


#### Arguments
* $trackData **array** - &lt;p&gt;array containing track record&lt;/p&gt;



### addFieldsToModel

    \Gems_Tracker_Engine_TrackEngineAbstract Gems_Tracker_Engine_TrackEngineInterface::addFieldsToModel(\MUtil_Model_ModelAbstract $model, boolean $addDependency)

Integrate field loading en showing and editing



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $addDependency **boolean** - &lt;p&gt;True when editing, can be false in all other cases&lt;/p&gt;



### applyToMenuSource

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_Engine_TrackEngineInterface::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this track engine



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### calculateFieldsInfo

    string Gems_Tracker_Engine_TrackEngineInterface::calculateFieldsInfo(array $data)

Calculate the track info from the fields



* Visibility: **public**


#### Arguments
* $data **array** - &lt;p&gt;The values to save&lt;/p&gt;



### calculateRoundCount

    integer Gems_Tracker_Engine_TrackEngineInterface::calculateRoundCount()

Calculate the number of active rounds in this track from the database.



* Visibility: **public**




### checkRoundsFor

    mixed Gems_Tracker_Engine_TrackEngineInterface::checkRoundsFor(\Gems_Tracker_RespondentTrack $respTrack, integer $userId, \Gems_Task_TaskRunnerBatch $batch)

Check for the existence of all tokens and create them otherwise



* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**



### checkTokensFrom

    integer Gems_Tracker_Engine_TrackEngineInterface::checkTokensFrom(\Gems_Tracker_RespondentTrack $respTrack, \Gems_Tracker_Token $startToken, integer $userId, \Gems_Tracker_Token $skipToken)

Check the valid from and until dates in the track starting at a specified token



* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $startToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;The token to start at&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $skipToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Optional token to skip in the recalculation&lt;/p&gt;



### checkTokensFromStart

    \Gems_Tracker_ChangeTracker Gems_Tracker_Engine_TrackEngineInterface::checkTokensFromStart(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Check the valid from and until dates in the track



* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### convertTo

    mixed Gems_Tracker_Engine_TrackEngineInterface::convertTo(\type $conversionTargetClass)

Convert a TrackEngine instance to a TrackEngine of another type.



* Visibility: **public**


#### Arguments
* $conversionTargetClass **type**



### copyTrack

    integer Gems_Tracker_Engine_TrackEngineInterface::copyTrack(\inte $oldTrackId)

Copy a track and all it's related data (rounds/fields etc)



* Visibility: **public**


#### Arguments
* $oldTrackId **inte** - &lt;p&gt;The id of the track to copy&lt;/p&gt;



### getAnswerSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getAnswerSnippetNames()

An array of snippet names for displaying the answers to a survey.



* Visibility: **public**




### getConversionTargets

    array Gems_Tracker_Engine_TrackEngineInterface::getConversionTargets(array $options)

Returns a list of classnames this track engine can be converted into.

Should always contain at least the class itself.

* Visibility: **public**


#### Arguments
* $options **array** - &lt;p&gt;The track engine class options available in as a &quot;track engine class names&quot; =&gt; &quot;descriptions&quot; array&lt;/p&gt;



### getDescription

    string Gems_Tracker_Engine_TrackEngineInterface::getDescription()

A longer description of the workings of the engine.

Engine level function, should be the same for each class instance.

* Visibility: **public**




### getFieldNames

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldNames()

Returns an array of the fields in this track
key / value are id / field name



* Visibility: **public**




### getFieldsData

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsData(integer $respTrackId)

Returns the field data for the respondent track id.



* Visibility: **public**


#### Arguments
* $respTrackId **integer** - &lt;p&gt;Gems respondent track id or null when new&lt;/p&gt;



### getFieldsDataStorageModel

    \Gems\Tracker\Model\FieldDataModel Gems_Tracker_Engine_TrackEngineInterface::getFieldsDataStorageModel()

Get the storage model for field values



* Visibility: **public**




### getFieldsDefinition

    \Gems\Tracker\Engine\FieldsDefinition; Gems_Tracker_Engine_TrackEngineInterface::getFieldsDefinition()

Returns the field definition for the track enige.



* Visibility: **public**




### getFieldsMaintenanceModel

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsMaintenanceModel(boolean $detailed, string $action)

Returns the fields required for editing a track of this type.



* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;Create a model for the display of detailed item data or just a browse table&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action&lt;/p&gt;



### getFieldsOfType

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsOfType(string $fieldType)

Returns an array name => code of all the fields of the type specified



* Visibility: **public**


#### Arguments
* $fieldType **string**



### getFieldUpdateEvent

    \Gems_TrackFieldUpdateEventInterface Gems_Tracker_Engine_TrackEngineInterface::getFieldUpdateEvent()

Get the FieldUpdateEvent for this trackId



* Visibility: **public**




### getFirstRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getFirstRoundId()

Get the round id of the first round



* Visibility: **public**




### getName

    string Gems_Tracker_Engine_TrackEngineInterface::getName()

A pretty name for use in dropdown selection boxes.

Engine level function, should be the same for each class instance.

* Visibility: **public**




### getNextRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getNextRoundId(integer $roundId)

Look up the round id for the next round



* Visibility: **public**


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;



### getPreviousRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getPreviousRoundId(integer $roundId, integer $roundOrder)

Look up the round id for the previous round



* Visibility: **public**


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;
* $roundOrder **integer** - &lt;p&gt;Optional extra round order, for when the current round may have changed.&lt;/p&gt;



### getRoundAnswerSnippets

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundAnswerSnippets(\Gems_Tracker_Token $token)

Returns a snippet name that can be used to display the answers to the token or nothing.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### getRoundChangedEvent

    \Gems_Event_RoundChangedEventInterface Gems_Tracker_Engine_TrackEngineInterface::getRoundChangedEvent(integer $roundId)

Return the Round Changed event name for this round



* Visibility: **public**


#### Arguments
* $roundId **integer**



### getRoundDefaults

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundDefaults()

Get the defaults for a new round



* Visibility: **public**




### getRoundDescriptions

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundDescriptions()

The round descriptions for this track



* Visibility: **public**




### getRoundEditSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundEditSnippetNames()

An array of snippet names for editing a round.



* Visibility: **public**




### getRound

    \Gems\Tracker\Round Gems_Tracker_Engine_TrackEngineInterface::getRound(integer $roundId)

Get the round object



* Visibility: **public**


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;



### getRoundModel

    \Gems_Model_JoinModel Gems_Tracker_Engine_TrackEngineInterface::getRoundModel(boolean $detailed, string $action)

Returns a model that can be used to retrieve or save the data.



* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;Create a model for the display of detailed item data or just a browse table&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action&lt;/p&gt;



### getRounds

    array Gems_Tracker_Engine_TrackEngineInterface::getRounds()

Get all the round objects



* Visibility: **public**




### getRoundShowSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundShowSnippetNames()

An array of snippet names for editing a round.



* Visibility: **public**




### getTokenDeleteSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenDeleteSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for deleting a token.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent delete snippets&lt;/p&gt;



### getTokenEditSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenEditSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for editing a token.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent edit snippets&lt;/p&gt;



### getTokenModel

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Engine_TrackEngineInterface::getTokenModel()

Returns a model that can be used to save, edit, etc. the token



* Visibility: **public**




### getTokenShowSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenShowSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for displaying a token



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent show snippets&lt;/p&gt;



### getTrackCalculationEvent

    \Gems_Event_TrackCalculationEventInterface Gems_Tracker_Engine_TrackEngineInterface::getTrackCalculationEvent()

Get the TrackCompletedEvent for the given trackId



* Visibility: **public**




### getTrackCompletionEvent

    \Gems_Event_TrackCompletedEventInterface|null Gems_Tracker_Engine_TrackEngineInterface::getTrackCompletionEvent()

Get the TrackCompletedEvent for the given trackId



* Visibility: **public**




### getTrackId

    integer Gems_Tracker_Engine_TrackEngineInterface::getTrackId()





* Visibility: **public**




### getTrackName

    string Gems_Tracker_Engine_TrackEngineInterface::getTrackName()





* Visibility: **public**




### getTrackType

    string Gems_Tracker_Engine_TrackEngineInterface::getTrackType()

The track type of this engine



* Visibility: **public**




### isAppointmentField

    boolean Gems_Tracker_Engine_TrackEngineInterface::isAppointmentField(string $fieldName)

Is the field an appointment type



* Visibility: **public**


#### Arguments
* $fieldName **string**



### isUserCreatable

    boolean Gems_Tracker_Engine_TrackEngineInterface::isUserCreatable()

True if the user can create this kind of track in TrackMaintenanceAction.

False if this type of track is created by specialized user interface actions.

Engine level function, should be the same for each class instance.

* Visibility: **public**




### updateRoundCount

    integer Gems_Tracker_Engine_TrackEngineInterface::updateRoundCount(integer $userId)

Updates the number of rounds in this track.



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;


