Gems_Tracker_RespondentTrack
===============

Object representing a track assignment to a respondent.




* Class name: Gems_Tracker_RespondentTrack
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $_activeTokens

    protected array $_activeTokens = array()





* Visibility: **protected**


### $_checkStart

    protected \Gems_Tracker_Token $_checkStart





* Visibility: **protected**


### $_fieldData

    protected array $_fieldData = null

If a field has a code name the value will occur both using
the code name and using the id.



* Visibility: **protected**


### $_firstToken

    protected \Gems_Tracker_Token $_firstToken





* Visibility: **protected**


### $_respondentObject

    protected \Gems_Tracker_Respondent $_respondentObject = null





* Visibility: **protected**


### $_respTrackData

    protected array $_respTrackData





* Visibility: **protected**


### $_respTrackId

    protected integer $_respTrackId





* Visibility: **protected**


### $_rounds

    protected array $_rounds = null





* Visibility: **protected**


### $_tokens

    protected array $_tokens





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


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_RespondentTrack::__construct(mixed $respTracksData)





* Visibility: **public**


#### Arguments
* $respTracksData **mixed** - &lt;p&gt;Track Id or array containing reps2track record&lt;/p&gt;



### _checkTrackCount

    integer Gems_Tracker_RespondentTrack::_checkTrackCount(integer $userId)

Check this respondent track for the number of tokens completed / to do



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### _ensureFieldData

    mixed Gems_Tracker_RespondentTrack::_ensureFieldData(boolean $reload)

Makes sure the fieldData is in $this->_fieldData



* Visibility: **private**


#### Arguments
* $reload **boolean** - &lt;p&gt;Optional parameter to force reload.&lt;/p&gt;



### _fixFieldData

    mixed Gems_Tracker_RespondentTrack::_fixFieldData()

Adds the code fields to the fieldData array



* Visibility: **public**




### _ensureRespondentData

    mixed Gems_Tracker_RespondentTrack::_ensureRespondentData()

Makes sure the respondent data is part of the $this->_respTrackData



* Visibility: **protected**




### _ensureRounds

    mixed Gems_Tracker_RespondentTrack::_ensureRounds(boolean $reload)

Makes sure the rounds info is loaded



* Visibility: **protected**


#### Arguments
* $reload **boolean**



### _updateTrack

    mixed Gems_Tracker_RespondentTrack::_updateTrack(array $values, $userId)





* Visibility: **private**


#### Arguments
* $values **array**
* $userId **mixed**



### addSurveyToTrack

    \Gems_Tracker_Token Gems_Tracker_RespondentTrack::addSurveyToTrack(\type $surveyId, \type $surveyData, integer $userId, boolean $checkTrack)

Add a one-off survey to the existing track.



* Visibility: **public**


#### Arguments
* $surveyId **type** - &lt;p&gt;the gsu_id of the survey to add&lt;/p&gt;
* $surveyData **type**
* $userId **integer**
* $checkTrack **boolean** - &lt;p&gt;Should the track be checked? Set to false when adding more then one and check manually&lt;/p&gt;



### addTokenToTrack

    \Gems_Tracker_Token Gems_Tracker_RespondentTrack::addTokenToTrack(\Gems_Tracker_Token $token, $tokenData, integer $userId, boolean $checkTrack)

Add a one-off survey to the existing track.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $tokenData **mixed**
* $userId **integer**
* $checkTrack **boolean** - &lt;p&gt;Should the track be checked? Set to false when adding more then one and check manually&lt;/p&gt;



### applyToMenuSource

    \Gems_Tracker_RespondentTrack Gems_Tracker_RespondentTrack::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this token



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### assignTokensToRelations

    integer Gems_Tracker_RespondentTrack::assignTokensToRelations()

Assign the tokens to the correct relation

Only surveys that have not yet been answered will be assigned to the correct relation.

* Visibility: **public**




### calculateEndDate

    string Gems_Tracker_RespondentTrack::calculateEndDate()

Calculates the track end date

The end date can be calculated when:
 - all active tokens have a completion date
 - or all active tokens have a valid until date
 - or the end date of the tokens is calculated using the end date

 You can overrule this calculation at the project level.

* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems_Tracker_RespondentTrack::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### checkTrackTokens

    integer Gems_Tracker_RespondentTrack::checkTrackTokens(integer $userId, \Gems_Tracker_Token $fromToken, \Gems_Tracker_Token $skipToken)

Check this respondent track for changes to the tokens



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $fromToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Optional token to start from&lt;/p&gt;
* $skipToken **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Optional token to skip in the recalculation when $fromToken is used&lt;/p&gt;



### getActiveRoundToken

    \Gems_Tracker_Token Gems_Tracker_RespondentTrack::getActiveRoundToken(\type $roundId, \Gems_Tracker_Token $token)

Returns a token with a success reception code for this round or null



* Visibility: **public**


#### Arguments
* $roundId **type** - &lt;p&gt;Gems round id&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Optional token to add as a round (for speed optimization)&lt;/p&gt;



### getCode

    string Gems_Tracker_RespondentTrack::getCode()





* Visibility: **public**




### getCodeFields

    array Gems_Tracker_RespondentTrack::getCodeFields()

Return all possible code fields with the values filled for those that exist for this track,
optionally with a prefix



* Visibility: **public**




### getComment

    string Gems_Tracker_RespondentTrack::getComment()





* Visibility: **public**




### getCompleted

    integer Gems_Tracker_RespondentTrack::getCompleted()





* Visibility: **public**




### getCount

    integer Gems_Tracker_RespondentTrack::getCount()





* Visibility: **public**




### getCurrentRound

    string Gems_Tracker_RespondentTrack::getCurrentRound()

The round description of the first round that has not been answered.



* Visibility: **public**




### getDate

    \MUtil_Date Gems_Tracker_RespondentTrack::getDate(string $fieldName)





* Visibility: **public**


#### Arguments
* $fieldName **string**



### getDeleteSnippets

    array Gems_Tracker_RespondentTrack::getDeleteSnippets()





* Visibility: **public**




### getEditSnippets

    array Gems_Tracker_RespondentTrack::getEditSnippets()





* Visibility: **public**




### getEndDate

    \MUtil_Date Gems_Tracker_RespondentTrack::getEndDate()

The end date of this track



* Visibility: **public**




### getFieldData

    array Gems_Tracker_RespondentTrack::getFieldData()

Returns the field data for this respondent track id.



* Visibility: **public**




### getFieldsInfo

    string Gems_Tracker_RespondentTrack::getFieldsInfo()

Returns the description of this track as stored in the fields.



* Visibility: **public**




### getFirstToken

    \Gems_Tracker_Token Gems_Tracker_RespondentTrack::getFirstToken()

Returns the first token in this track



* Visibility: **public**




### getLastToken

    \Gems_Tracker_Token Gems_Tracker_RespondentTrack::getLastToken()

Returns the first token in this track



* Visibility: **public**




### getPatientNumber

    string Gems_Tracker_RespondentTrack::getPatientNumber()





* Visibility: **public**




### getOrganizationId

    integer Gems_Tracker_RespondentTrack::getOrganizationId()





* Visibility: **public**




### getReceptionCode

    \Gems_Util_ReceptionCode Gems_Tracker_RespondentTrack::getReceptionCode()

Return the \Gems_Util_ReceptionCode object



* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Tracker_RespondentTrack::getRespondent()

Get the respondent linked to this token



* Visibility: **public**




### getRespondentId

    integer Gems_Tracker_RespondentTrack::getRespondentId()





* Visibility: **public**




### getRespondentLanguage

    string Gems_Tracker_RespondentTrack::getRespondentLanguage()

Return the default language for the respondent



* Visibility: **public**




### getRespondentName

    string Gems_Tracker_RespondentTrack::getRespondentName()

Return the name of the respondent



* Visibility: **public**




### getRespondentTrackId

    integer Gems_Tracker_RespondentTrack::getRespondentTrackId()





* Visibility: **public**




### getRoundAfterAppointmentId

    integer Gems_Tracker_RespondentTrack::getRoundAfterAppointmentId(integer $roundId)

Return the appointment (if any) linked to the valid after setting of given roundId



* Visibility: **public**


#### Arguments
* $roundId **integer**



### getRoundCode

    string|null Gems_Tracker_RespondentTrack::getRoundCode(integer $roundId)

Return the round code for a given roundId



* Visibility: **public**


#### Arguments
* $roundId **integer**



### getStartDate

    \MUtil_Date Gems_Tracker_RespondentTrack::getStartDate()

The start date of this track



* Visibility: **public**




### getTokens

    array Gems_Tracker_RespondentTrack::getTokens(boolean $refresh)

Returns all the tokens in this track



* Visibility: **public**


#### Arguments
* $refresh **boolean** - &lt;p&gt;When true, always reload&lt;/p&gt;



### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_RespondentTrack::getTrackEngine()





* Visibility: **public**




### getTrackId

    integer Gems_Tracker_RespondentTrack::getTrackId()





* Visibility: **public**




### handleRoundCompletion

    integer Gems_Tracker_RespondentTrack::handleRoundCompletion(mixed $token, integer $userId)





* Visibility: **public**


#### Arguments
* $token **mixed**
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### handleFieldUpdate

    mixed Gems_Tracker_RespondentTrack::handleFieldUpdate(integer $userId)

Find out if there are field update events and delegate to the event if needed



* Visibility: **public**


#### Arguments
* $userId **integer**



### handleTrackCalculation

    mixed Gems_Tracker_RespondentTrack::handleTrackCalculation(integer $userId)

Find out if there are track calculation events and delegate to the event if needed



* Visibility: **public**


#### Arguments
* $userId **integer**



### handleTrackCompletion

    mixed Gems_Tracker_RespondentTrack::handleTrackCompletion(array $values, integer $userId)

Find out if there are track completion events and delegate to the event if needed



* Visibility: **public**


#### Arguments
* $values **array** - &lt;p&gt;The values changed before entering this event&lt;/p&gt;
* $userId **integer**



### hasSuccesCode

    boolean Gems_Tracker_RespondentTrack::hasSuccesCode()





* Visibility: **public**




### isOpen

    boolean Gems_Tracker_RespondentTrack::isOpen()

Are there still unanswered rounds



* Visibility: **public**




### recalculateFields

    integer Gems_Tracker_RespondentTrack::recalculateFields(integer $userId, $fieldsChanged)

Refresh the fields (to reflect any changed appointments)



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;The current user or null if a recalculation should not be performed&lt;/p&gt;
* $fieldsChanged **mixed**



### refresh

    \Gems_Tracker_RespondentTrack Gems_Tracker_RespondentTrack::refresh(array $gemsData)





* Visibility: **public**


#### Arguments
* $gemsData **array** - &lt;p&gt;Optional, the data refresh with, otherwise refresh from database.&lt;/p&gt;



### restoreTokens

    integer Gems_Tracker_RespondentTrack::restoreTokens(\Gems_Util_ReceptionCode $oldCode, \Gems_Util_ReceptionCode $newCode)

Restores tokens for this track, when the reception code matches the given $oldCode

Used when restoring a respondent or this tracks, and the restore tracks/tokens
box is checked.

* Visibility: **public**


#### Arguments
* $oldCode **[Gems_Util_ReceptionCode](Gems_Util_ReceptionCode.md)** - &lt;p&gt;The old reception code&lt;/p&gt;
* $newCode **[Gems_Util_ReceptionCode](Gems_Util_ReceptionCode.md)** - &lt;p&gt;the new reception code&lt;/p&gt;



### setEndDate

    integer Gems_Tracker_RespondentTrack::setEndDate(mixed $endDate, integer $userId)

Set the end date for this respondent track.



* Visibility: **public**


#### Arguments
* $endDate **mixed** - &lt;p&gt;The new end date for this track&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### setFieldData

    array Gems_Tracker_RespondentTrack::setFieldData(array $data, integer $userId)

Update one or more values for this track's fielddata.

Return the complete set of fielddata

* Visibility: **public**


#### Arguments
* $data **array**
* $userId **integer** - &lt;p&gt;The current user, when passed the track_info is recalculated and saved&lt;/p&gt;



### setReceptionCode

    integer Gems_Tracker_RespondentTrack::setReceptionCode(string $code, string $comment, integer $userId)

Set the reception code for this respondent track and make sure the
necessary cascade to the tokens and thus the source takes place.



* Visibility: **public**


#### Arguments
* $code **string** - &lt;p&gt;The new (non-success) reception code or a \Gems_Util_ReceptionCode object&lt;/p&gt;
* $comment **string** - &lt;p&gt;Comment for tokens. False values leave value unchanged&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


