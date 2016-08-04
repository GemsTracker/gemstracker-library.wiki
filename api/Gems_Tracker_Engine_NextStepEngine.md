Gems_Tracker_Engine_NextStepEngine
===============

Step engine that uses a begin date from the previous round and calculates the end date using the token itself.




* Class name: Gems_Tracker_Engine_NextStepEngine
* Namespace: 
* Parent class: [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)



Constants
----------


### ANSWER_TABLE

    const ANSWER_TABLE = 'ans'





### APPOINTMENT_TABLE

    const APPOINTMENT_TABLE = 'app'





### NO_TABLE

    const NO_TABLE = 'nul'





### RESPONDENT_TRACK_TABLE

    const RESPONDENT_TRACK_TABLE = 'rtr'





### TOKEN_TABLE

    const TOKEN_TABLE = 'tok'





Properties
----------


### $_roundModelClass

    protected string $_roundModelClass = 'MUtil_Model_TableModel'





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $_fieldsDefinition

    protected \Gems\Tracker\Engine\FieldsDefinition; $_fieldsDefinition

Stores how the fields are define for this track



* Visibility: **protected**


### $_roundObjects

    protected array $_roundObjects





* Visibility: **protected**


### $_rounds

    protected array $_rounds





* Visibility: **protected**


### $_trackData

    protected array $_trackData





* Visibility: **protected**


### $_trackId

    protected integer $_trackId





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $events

    protected \Gems_Events $events





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### applySurveyListValidAfter

    mixed Gems_Tracker_Engine_StepEngineAbstract::applySurveyListValidAfter(\MUtil_Model_ModelAbstract $model, array $itemData)

Set the surveys to be listed as valid after choices for this item and the way they are displayed (if at all)



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;



### applySurveyListValidFor

    mixed Gems_Tracker_Engine_StepEngineAbstract::applySurveyListValidFor(\MUtil_Model_ModelAbstract $model, array $itemData)

Set the surveys to be listed as valid for choices for this item and the way they are displayed (if at all)



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;



### convertTo

    mixed Gems_Tracker_Engine_TrackEngineInterface::convertTo(\type $conversionTargetClass)

Convert a TrackEngine instance to a TrackEngine of another type.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $conversionTargetClass **type**



### getConversionTargets

    array Gems_Tracker_Engine_TrackEngineInterface::getConversionTargets(array $options)

Returns a list of classnames this track engine can be converted into.

Should always contain at least the class itself.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $options **array** - &lt;p&gt;The track engine class options available in as a &quot;track engine class names&quot; =&gt; &quot;descriptions&quot; array&lt;/p&gt;



### getDescription

    string Gems_Tracker_Engine_TrackEngineInterface::getDescription()

A longer description of the workings of the engine.

Engine level function, should be the same for each class instance.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getName

    string Gems_Tracker_Engine_TrackEngineInterface::getName()

A pretty name for use in dropdown selection boxes.

Engine level function, should be the same for each class instance.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getValidFromDate

    \MUtil_Date Gems_Tracker_Engine_StepEngineAbstract::getValidFromDate(string $fieldSource, string $fieldName, integer $prevRoundId, \Gems_Tracker_Token $token, \Gems_Tracker_RespondentTrack $respTrack)

Returns the date to use to calculate the ValidFrom if any



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $fieldSource **string** - &lt;p&gt;Source for field from round&lt;/p&gt;
* $fieldName **string** - &lt;p&gt;Name from round&lt;/p&gt;
* $prevRoundId **integer** - &lt;p&gt;Id from round&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**



### getValidUntilDate

    \MUtil_Date Gems_Tracker_Engine_StepEngineAbstract::getValidUntilDate(string $fieldSource, string $fieldName, integer $prevRoundId, \Gems_Tracker_Token $token, \Gems_Tracker_RespondentTrack $respTrack, \MUtil_Date $validFrom)

Returns the date to use to calculate the ValidUntil if any



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $fieldSource **string** - &lt;p&gt;Source for field from round&lt;/p&gt;
* $fieldName **string** - &lt;p&gt;Name from round&lt;/p&gt;
* $prevRoundId **integer** - &lt;p&gt;Id from round&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**
* $validFrom **MUtil_Date** - &lt;p&gt;The calculated new valid from value&lt;/p&gt;



### _applyOptions

    mixed Gems_Tracker_Engine_StepEngineAbstract::_applyOptions(\MUtil_Model_ModelAbstract $model, string $fieldName, array $options, array $itemData)

Helper function for default handling of multi options value sets



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $fieldName **string**
* $options **array**
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;



### _sourceUsesSurvey

    boolean Gems_Tracker_Engine_StepEngineAbstract::_sourceUsesSurvey(string $source)

Returns true if the source uses values from another token.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $source **string** - &lt;p&gt;The current source&lt;/p&gt;



### applyDatesValidAfter

    mixed Gems_Tracker_Engine_StepEngineAbstract::applyDatesValidAfter(\MUtil_Model_ModelAbstract $model, array $itemData, string $language)

Set the after dates to be listed for this item and the way they are displayed (if at all)



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### applyDatesValidFor

    mixed Gems_Tracker_Engine_StepEngineAbstract::applyDatesValidFor(\MUtil_Model_ModelAbstract $model, array $itemData, string $language)

Set the for dates to be listed for this item and the way they are displayed (if at all)



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### applyRespondentRelation

    boolean Gems_Tracker_Engine_StepEngineAbstract::applyRespondentRelation(\MUtil_Model_ModelAbstract $model, array $itemData)

Apply respondent relation settings to the round model

For respondent surveys, we allow to set a relation, with possible choices:

 null => the respondent
 0    => undefined (specifiy when assigning)
 >0   => the id of the track field of type relation to use

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;



### calculateFromDate

    \MUtil_Date Gems_Tracker_Engine_StepEngineAbstract::calculateFromDate(\MUtil_Date $startDate, string $type, integer $period)





* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $startDate **MUtil_Date**
* $type **string**
* $period **integer**



### calculateUntilDate

    \MUtil_Date Gems_Tracker_Engine_StepEngineAbstract::calculateUntilDate(\MUtil_Date $startDate, string $type, integer $period)





* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $startDate **MUtil_Date**
* $type **string**
* $period **integer**



### checkTokensFrom

    integer Gems_Tracker_Engine_TrackEngineInterface::checkTokensFrom(\Gems_Tracker_RespondentTrack $respTrack, \Gems_Tracker_Token $startToken, integer $userId, \Gems_Tracker_Token $skipToken)

Check the valid from and until dates in the track starting at a specified token



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $startToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;The token to start at&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $skipToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Optional token to skip in the recalculation&lt;/p&gt;



### checkTokensFromStart

    \Gems_Tracker_ChangeTracker Gems_Tracker_Engine_TrackEngineInterface::checkTokensFromStart(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Check the valid from and until dates in the track



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### displayDateCalculation

    string Gems_Tracker_Engine_StepEngineAbstract::displayDateCalculation(mixed $value, $new, string $name, array $context)

Changes the display of gro_valid_[after|for]_field into something readable



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $new **mixed**
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### displayRoundId

    string Gems_Tracker_Engine_StepEngineAbstract::displayRoundId(mixed $value, $new, string $name, array $context)

Changes the display of gro_valid_[for|after]_id into something readable

Makes it empty when not applicable

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $new **mixed**
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### getAnswerSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getAnswerSnippetNames()

An array of snippet names for displaying the answers to a survey.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getDateOptionsFor

    \type Gems_Tracker_Engine_StepEngineAbstract::getDateOptionsFor($sourceType, integer $roundId, string $language, boolean $validAfter)

Returns the date fields selectable using the current source



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $sourceType **mixed**
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $validAfter **boolean** - &lt;p&gt;True if it concenrs _valid_after_ dates&lt;/p&gt;



### getRespondentRelationFields

    array Gems_Tracker_Engine_StepEngineAbstract::getRespondentRelationFields()

Get all respondent relation fields

Returns an array of field id => field name

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)




### getRoundModel

    \Gems_Model_JoinModel Gems_Tracker_Engine_TrackEngineInterface::getRoundModel(boolean $detailed, string $action)

Returns a model that can be used to retrieve or save the data.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $detailed **boolean** - &lt;p&gt;Create a model for the display of detailed item data or just a browse table&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action&lt;/p&gt;



### getRoundTranslations

    array Gems_Tracker_Engine_StepEngineAbstract::getRoundTranslations()

Get the display values for rounds



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)




### getSourceList

    array Gems_Tracker_Engine_StepEngineAbstract::getSourceList(boolean $validAfter, boolean $firstRound, boolean $detailed)

Returns the source choices in an array.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $validAfter **boolean** - &lt;p&gt;True if it concerns _valid_after_ dates&lt;/p&gt;
* $firstRound **boolean** - &lt;p&gt;List for first round&lt;/p&gt;
* $detailed **boolean** - &lt;p&gt;Return extended info&lt;/p&gt;



### getSurveyId

    integer Gems_Tracker_Engine_StepEngineAbstract::getSurveyId(integer $roundId)

Look up the survey id associated with a round



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;



### getTokenDeleteSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenDeleteSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for deleting a token.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent delete snippets&lt;/p&gt;



### getTokenEditSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenEditSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for editing a token.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent edit snippets&lt;/p&gt;



### getTokenShowSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getTokenShowSnippetNames(\Gems_Tracker_Token $token)

An array of snippet names for displaying a token



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Allows token status dependent show snippets&lt;/p&gt;



### getTrackDeleteSnippetNames

    array Gems_Tracker_Engine_StepEngineAbstract::getTrackDeleteSnippetNames(\Gems_Tracker_RespondentTrack $respTrack)

An array of snippet names for deleting a track.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Allows track status dependent edit snippets&lt;/p&gt;



### getTrackCreateSnippetNames

    array Gems_Tracker_Engine_StepEngineAbstract::getTrackCreateSnippetNames()

An array of snippet names for editing a track.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)




### getTrackEditSnippetNames

    array Gems_Tracker_Engine_StepEngineAbstract::getTrackEditSnippetNames(\Gems_Tracker_RespondentTrack $respTrack)

An array of snippet names for editing a track.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Allows track status dependent edit snippets&lt;/p&gt;



### getTrackType

    string Gems_Tracker_Engine_TrackEngineInterface::getTrackType()

The track type of this engine



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### isUserCreatable

    boolean Gems_Tracker_Engine_TrackEngineInterface::isUserCreatable()

True if the user can create this kind of track in TrackMaintenanceAction.

False if this type of track is created by specialized user interface actions.

Engine level function, should be the same for each class instance.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### setDateListFor

    mixed Gems_Tracker_Engine_StepEngineAbstract::setDateListFor(\MUtil_Model_ModelAbstract $model, string $fieldName, string $source, integer $roundId, string $language, boolean $validAfter)

The logic to set the display of the valid_X_field date list field.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $fieldName **string** - &lt;p&gt;The valid_X_field to set&lt;/p&gt;
* $source **string** - &lt;p&gt;The date list source as defined by this object&lt;/p&gt;
* $roundId **integer** - &lt;p&gt;Optional a round id&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $validAfter **boolean** - &lt;p&gt;True if it concerns _valid_after_ dates&lt;/p&gt;



### updateRoundModelToItem

    mixed Gems_Tracker_Engine_StepEngineAbstract::updateRoundModelToItem(\MUtil_Model_ModelAbstract $model, array $itemData, string $language)

Updates the model to reflect the values for the current item data



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_StepEngineAbstract](Gems_Tracker_Engine_StepEngineAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The round model&lt;/p&gt;
* $itemData **array** - &lt;p&gt;The current items data&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### __construct

    mixed Gems_Tracker_Engine_TrackEngineInterface::__construct(array $trackData)





* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $trackData **array** - &lt;p&gt;array containing track record&lt;/p&gt;



### _ensureRounds

    mixed Gems_Tracker_Engine_TrackEngineAbstract::_ensureRounds()

Loads the rounds data for this type of track engine.

Can be overruled by sub classes.

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### _getAvailableIcons

    array<mixed,string> Gems_Tracker_Engine_TrackEngineAbstract::_getAvailableIcons()

Returns a list of available icons under 'htdocs/pulse/icons'



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### _update

    integer Gems_Tracker_Engine_TrackEngineAbstract::_update(array $values, integer $userId)

Update the track, both in the database and in memory.



* Visibility: **private**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)


#### Arguments
* $values **array** - &lt;p&gt;The values that this token should be set to&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### addFieldsToModel

    \Gems_Tracker_Engine_TrackEngineAbstract Gems_Tracker_Engine_TrackEngineInterface::addFieldsToModel(\MUtil_Model_ModelAbstract $model, boolean $addDependency)

Integrate field loading en showing and editing



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $addDependency **boolean** - &lt;p&gt;True when editing, can be false in all other cases&lt;/p&gt;



### addNewTokens

    integer Gems_Tracker_Engine_TrackEngineAbstract::addNewTokens(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Creates all tokens that should exist, but do not exist

NOTE: When overruling this function you should not create tokens because they
were deleted by the user

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### afterRegistry

    void Gems_Tracker_Engine_TrackEngineAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### applyToMenuSource

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_Engine_TrackEngineInterface::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this track engine



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### calculateFieldsInfo

    string Gems_Tracker_Engine_TrackEngineInterface::calculateFieldsInfo(array $data)

Calculate the track info from the fields



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $data **array** - &lt;p&gt;The values to save&lt;/p&gt;



### calculateRoundCount

    integer Gems_Tracker_Engine_TrackEngineInterface::calculateRoundCount()

Calculate the number of active rounds in this track from the database.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### checkExistingRoundsFor

    integer Gems_Tracker_Engine_TrackEngineAbstract::checkExistingRoundsFor(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Checks all existing tokens and updates any changes to the original rounds (when necessary)



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Engine_TrackEngineAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### checkRoundsFor

    mixed Gems_Tracker_Engine_TrackEngineInterface::checkRoundsFor(\Gems_Tracker_RespondentTrack $respTrack, integer $userId, \Gems_Task_TaskRunnerBatch $batch)

Check for the existence of all tokens and create them otherwise



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**



### copyTrack

    integer Gems_Tracker_Engine_TrackEngineInterface::copyTrack(\inte $oldTrackId)

Copy a track and all it's related data (rounds/fields etc)



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $oldTrackId **inte** - &lt;p&gt;The id of the track to copy&lt;/p&gt;



### createRoundModel

    \Gems_Model_JoinModel Gems_Tracker_Engine_TrackEngineAbstract::createRoundModel()

Create model for rounds. Allowes overriding by sub classes.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### getFieldNames

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldNames()

Returns an array of the fields in this track
key / value are id / field name



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getFields

    array Gems_Tracker_Engine_TrackEngineAbstract::getFields()

Returns an array of the fields in this track
key / value are id / code



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)




### getFieldsData

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsData(integer $respTrackId)

Returns the field data for the respondent track id.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $respTrackId **integer** - &lt;p&gt;Gems respondent track id or null when new&lt;/p&gt;



### getFieldsDataStorageModel

    \Gems\Tracker\Model\FieldDataModel Gems_Tracker_Engine_TrackEngineInterface::getFieldsDataStorageModel()

Get the storage model for field values



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getFieldsDefinition

    \Gems\Tracker\Engine\FieldsDefinition; Gems_Tracker_Engine_TrackEngineInterface::getFieldsDefinition()

Returns the field definition for the track enige.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getFieldsMaintenanceModel

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsMaintenanceModel(boolean $detailed, string $action)

Returns the fields required for editing a track of this type.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $detailed **boolean** - &lt;p&gt;Create a model for the display of detailed item data or just a browse table&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action&lt;/p&gt;



### getFieldsOfType

    array Gems_Tracker_Engine_TrackEngineInterface::getFieldsOfType(string $fieldType)

Returns an array name => code of all the fields of the type specified



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $fieldType **string**



### getFieldUpdateEvent

    \Gems_TrackFieldUpdateEventInterface Gems_Tracker_Engine_TrackEngineInterface::getFieldUpdateEvent()

Get the FieldUpdateEvent for this trackId



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getFirstRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getFirstRoundId()

Get the round id of the first round



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getNextRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getNextRoundId(integer $roundId)

Look up the round id for the next round



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;



### getPreviousRoundId

    integer Gems_Tracker_Engine_TrackEngineInterface::getPreviousRoundId(integer $roundId, integer $roundOrder)

Look up the round id for the previous round



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;
* $roundOrder **integer** - &lt;p&gt;Optional extra round order, for when the current round may have changed.&lt;/p&gt;



### getRound

    \Gems\Tracker\Round Gems_Tracker_Engine_TrackEngineInterface::getRound(integer $roundId)

Get the round object



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $roundId **integer** - &lt;p&gt;Gems round id&lt;/p&gt;



### getRoundAnswerSnippets

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundAnswerSnippets(\Gems_Tracker_Token $token)

Returns a snippet name that can be used to display the answers to the token or nothing.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### getRoundChangedEvent

    \Gems_Event_RoundChangedEventInterface Gems_Tracker_Engine_TrackEngineInterface::getRoundChangedEvent(integer $roundId)

Return the Round Changed event name for this round



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $roundId **integer**



### getRoundDefaults

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundDefaults()

Get the defaults for a new round



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getRoundDescriptions

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundDescriptions()

The round descriptions for this track



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getRoundEditSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundEditSnippetNames()

An array of snippet names for editing a round.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getRounds

    array Gems_Tracker_Engine_TrackEngineInterface::getRounds()

Get all the round objects



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getRoundShowSnippetNames

    array Gems_Tracker_Engine_TrackEngineInterface::getRoundShowSnippetNames()

An array of snippet names for editing a round.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getTokenModel

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Engine_TrackEngineInterface::getTokenModel()

Returns a model that can be used to save, edit, etc. the token



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getTrackCalculationEvent

    \Gems_Event_TrackCalculationEventInterface Gems_Tracker_Engine_TrackEngineInterface::getTrackCalculationEvent()

Get the TrackCompletedEvent for the given trackId



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getTrackCompletionEvent

    \Gems_Event_TrackCompletedEventInterface|null Gems_Tracker_Engine_TrackEngineInterface::getTrackCompletionEvent()

Get the TrackCompletedEvent for the given trackId



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getTrackId

    integer Gems_Tracker_Engine_TrackEngineInterface::getTrackId()





* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### getTrackName

    string Gems_Tracker_Engine_TrackEngineInterface::getTrackName()





* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)




### isAppointmentField

    boolean Gems_Tracker_Engine_TrackEngineInterface::isAppointmentField(string $fieldName)

Is the field an appointment type



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $fieldName **string**



### removeInactiveRounds

    integer Gems_Tracker_Engine_TrackEngineAbstract::removeInactiveRounds(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Remove the unanswered tokens for inactive rounds.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Engine_TrackEngineAbstract](Gems_Tracker_Engine_TrackEngineAbstract.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;The respondent track to check&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### updateRoundCount

    integer Gems_Tracker_Engine_TrackEngineInterface::updateRoundCount(integer $userId)

Updates the number of rounds in this track.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Engine_TrackEngineInterface](Gems_Tracker_Engine_TrackEngineInterface.md)


#### Arguments
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;


