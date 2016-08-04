Gems_Tracker_Token
===============

Object class for checking and changing tokens.




* Class name: Gems_Tracker_Token
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)



Constants
----------


### COMPLETION_NOCHANGE

    const COMPLETION_NOCHANGE = 0





### COMPLETION_DATACHANGE

    const COMPLETION_DATACHANGE = 1





### COMPLETION_EVENTCHANGE

    const COMPLETION_EVENTCHANGE = 2





Properties
----------


### $_cache

    private array $_cache = array()





* Visibility: **private**


### $_gemsData

    protected array $_gemsData = array()





* Visibility: **protected**


### $_loopCheck

    protected boolean $_loopCheck = false

Helper var for preventing infinite loops



* Visibility: **protected**


### $_nextToken

    private \Gems_Tracker_Token $_nextToken = null





* Visibility: **private**


### $_previousToken

    private \Gems_Tracker_Token $_previousToken = null





* Visibility: **private**


### $_relation

    protected array $_relation = null

Holds the relation (if any) for this token



* Visibility: **protected**


### $_respondentObject

    protected \Gems_Tracker_Respondent $_respondentObject = null





* Visibility: **protected**


### $_sourceDataRaw

    private array $_sourceDataRaw





* Visibility: **private**


### $_tokenId

    protected string $_tokenId





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $exists

    public boolean $exists = true

True when the token does exist.



* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $logger

    protected \Gems_Log $logger

Logger instance



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $respTrack

    protected \Gems_Tracker_RespondentTrack $respTrack





* Visibility: **protected**


### $resultFieldLength

    protected integer $resultFieldLength = null

The size of the result field, calculated from meta data when null,
but can be set by project specific class to fixed value



* Visibility: **protected**


### $staticResultFieldLength

    protected integer $staticResultFieldLength = null

Cache for storing the calculation of the length



* Visibility: **protected**
* This property is **static**.


### $survey

    protected \Gems_Tracker_Survey $survey





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $translate

    public \Zend_Translate $translate





* Visibility: **public**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_Token::__construct(mixed $gemsTokenData)

Creates the token object



* Visibility: **public**


#### Arguments
* $gemsTokenData **mixed** - &lt;p&gt;Token Id or array containing token record&lt;/p&gt;



### _addRelation

    mixed Gems_Tracker_Token::_addRelation(\Gems_Tracker_Token_TokenSelect $select)

Add relation to the select statement



* Visibility: **protected**


#### Arguments
* $select **[Gems_Tracker_Token_TokenSelect](Gems_Tracker_Token_TokenSelect.md)**



### _ensureRespondentData

    mixed Gems_Tracker_Token::_ensureRespondentData()

Makes sure the respondent data is part of the $this->_gemsData



* Visibility: **protected**




### _getResultFieldLength

    integer Gems_Tracker_Token::_getResultFieldLength()

The maximum length of the result field



* Visibility: **protected**




### _updateToken

    integer Gems_Tracker_Token::_updateToken(array $values, integer $userId)

Update the token, both in the database and in memory.



* Visibility: **protected**


#### Arguments
* $values **array** - &lt;p&gt;The values that this token should be set to&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### applyToMenuSource

    \Gems_Tracker_Token Gems_Tracker_Token::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this token



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### assignTo

    integer Gems_Tracker_Token::assignTo(integer $respondentRelationId, integer $relationFieldId)

Assign this token to a specific relation



* Visibility: **public**


#### Arguments
* $respondentRelationId **integer**
* $relationFieldId **integer**



### cacheGet

    mixed Gems_Tracker_Token::cacheGet(string $key, mixed $defaultValue)

Retrieve a certain $key from the local cache

For speeding up things the token can hold a local cache, living as long as the
token object exists in memory. Sources can use this to store reusable information.

To reset the cache on an update, the source can use the cacheReset method or the
setCache method to update the changed value.

* Visibility: **public**


#### Arguments
* $key **string** - &lt;p&gt;The key used in the cache&lt;/p&gt;
* $defaultValue **mixed** - &lt;p&gt;The optional default value to use when it is not present&lt;/p&gt;



### cacheHas

    boolean Gems_Tracker_Token::cacheHas(string $key)

find out if a certain key is present in the cache



* Visibility: **public**


#### Arguments
* $key **string**



### cacheReset

    mixed Gems_Tracker_Token::cacheReset(string|null $key)

Reset the local cache for this token

You can pass in an optional $key parameter to reset just that key, otherwise all
the cache will be reset

* Visibility: **public**


#### Arguments
* $key **string|null** - &lt;p&gt;The key to reset&lt;/p&gt;



### cacheSet

    mixed Gems_Tracker_Token::cacheSet(string $key, mixed $value)

Set a $key in the local cache



* Visibility: **public**


#### Arguments
* $key **string**
* $value **mixed**



### calculateReturnUrl

    string Gems_Tracker_Token::calculateReturnUrl()

Returns the full url Gems should forward to after survey completion.

This fix allows multiple sites with multiple url's to share a single
installation.

* Visibility: **protected**




### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Token::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### checkTokenCompletion

    integer Gems_Tracker_Token::checkTokenCompletion(integer $userId)

Checks whether the survey for this token was completed and processes the result



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;The id of the gems user&lt;/p&gt;



### createReplacement

    string Gems_Tracker_Token::createReplacement(string $newComment, integer $userId)

Creates an almost exact copy of this token at the same place in the track,
only without answers and other source data

Returns the new token id

* Visibility: **public**


#### Arguments
* $newComment **string** - &lt;p&gt;Description of why the token was replaced&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### getAllUnansweredTokens

    array Gems_Tracker_Token::getAllUnansweredTokens($where)

Get all unanswered tokens for the person answering this token

Similar to @see $this->getNextUnansweredToken()
Similar to @see $this->getTokenCountUnanswered()

* Visibility: **public**


#### Arguments
* $where **mixed**



### getAnswerDateTime

    \MUtil_Date Gems_Tracker_Token::getAnswerDateTime(string $fieldName)

Returns a field from the raw answers as a date object.



* Visibility: **public**


#### Arguments
* $fieldName **string** - &lt;p&gt;Name of answer field&lt;/p&gt;



### getAnswerSnippetNames

    string Gems_Tracker_Token::getAnswerSnippetNames()

Returns a snippet name that can be used to display the answers to this token.



* Visibility: **public**




### getArrayCopy

    array Gems_Tracker_Token::getArrayCopy()

A copy of the data array



* Visibility: **public**




### getChangedBy

    integer Gems_Tracker_Token::getChangedBy()

Returns the staff or respondent id of the person
who last changed this token.



* Visibility: **public**




### getComment

    string Gems_Tracker_Token::getComment()

Return the comment for this token



* Visibility: **public**




### getCompletionTime

    \MUtil_Date Gems_Tracker_Token::getCompletionTime()





* Visibility: **public**




### getConsentCode

    string Gems_Tracker_Token::getConsentCode()





* Visibility: **public**




### getCreatedBy

    integer Gems_Tracker_Token::getCreatedBy()

Returns the staff or respondent id of the person
who created this token.



* Visibility: **public**




### getDateTime

    \MUtil_Date Gems_Tracker_Token::getDateTime(string $fieldName)





* Visibility: **public**


#### Arguments
* $fieldName **string**



### getDeleteSnippetNames

    array Gems_Tracker_Token::getDeleteSnippetNames()

Returns an array of snippet names that can be used to delete this token.



* Visibility: **public**




### getEditSnippetNames

    array Gems_Tracker_Token::getEditSnippetNames()

Returns an array of snippet names that can be used to edit this token.



* Visibility: **public**




### getEmail

    string|null Gems_Tracker_Token::getEmail()

Get the email address of the person who needs to fill out this survey.

This method will return null when no address available

* Visibility: **public**




### getMailSentDate

    string Gems_Tracker_Token::getMailSentDate()





* Visibility: **public**




### getModel

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Token::getModel()

Returns a model that can be used to save, edit, etc. the token



* Visibility: **public**




### getNextToken

    \Gems_Tracker_Token Gems_Tracker_Token::getNextToken()

Returns the next token in this track



* Visibility: **public**




### getNextUnansweredToken

    \Gems_Tracker_Token Gems_Tracker_Token::getNextUnansweredToken()

Returns the next unanswered token for the person answering this token



* Visibility: **public**




### getOrganization

    \Gems_User_Organization Gems_Tracker_Token::getOrganization()





* Visibility: **public**




### getOrganizationId

    integer Gems_Tracker_Token::getOrganizationId()





* Visibility: **public**




### getPatientNumber

    string Gems_Tracker_Token::getPatientNumber()





* Visibility: **public**




### getPreviousSuccessToken

    \Gems_Tracker_Token Gems_Tracker_Token::getPreviousSuccessToken()

Returns the previous token that has succes in this track



* Visibility: **public**




### getPreviousToken

    \Gems_Tracker_Token Gems_Tracker_Token::getPreviousToken()

Returns the previous token in this track



* Visibility: **public**




### getRawAnswers

    array Gems_Tracker_Token::getRawAnswers()

Returns the answers in simple raw array format, without value processing etc.

Function may return more fields than just the answers.

* Visibility: **public**




### getReceptionCode

    \Gems_Util_ReceptionCode Gems_Tracker_Token::getReceptionCode()

Return the \Gems_Util_ReceptionCode object



* Visibility: **public**




### getRelation

    \Gems_Model_RespondentRelationInstance Gems_Tracker_Token::getRelation()

Get the relation object if any



* Visibility: **public**




### getRelationFieldId

    integer Gems_Tracker_Token::getRelationFieldId()

Return the id of the relation field

This is not the id of the relation, but the id of the trackfield that defines
the relation.

* Visibility: **public**




### getRelationFieldName

    string Gems_Tracker_Token::getRelationFieldName()

Get the name of the relationfield for this token



* Visibility: **public**




### getRelationId

    integer Gems_Tracker_Token::getRelationId()

Return the id of the relation currently assigned to this token



* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Tracker_Token::getRespondent()

Get the respondent linked to this token



* Visibility: **public**




### getRespondentGender

    string Gems_Tracker_Token::getRespondentGender()

Returns the gender as a letter code



* Visibility: **public**




### getRespondentGenderHello

    string Gems_Tracker_Token::getRespondentGenderHello()

Returns the gender for use as part of a sentence, e.g. Dear Mr/Mrs



* Visibility: **public**




### getRespondentId

    integer Gems_Tracker_Token::getRespondentId()





* Visibility: **public**




### getRespondentLanguage

    string Gems_Tracker_Token::getRespondentLanguage()

Return the default language for the respondent



* Visibility: **public**




### getRespondentLastName

    string Gems_Tracker_Token::getRespondentLastName()





* Visibility: **public**




### getRespondentName

    string Gems_Tracker_Token::getRespondentName()

Get the name of the person answering this token

Could be the patient or the relation when assigned to one

* Visibility: **public**




### getRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Tracker_Token::getRespondentTrack()





* Visibility: **public**




### getRespondentTrackId

    integer Gems_Tracker_Token::getRespondentTrackId()





* Visibility: **public**




### getReturnUrl

    string Gems_Tracker_Token::getReturnUrl()

The full return url for a redirect



* Visibility: **public**




### getRoundCode

    string|null Gems_Tracker_Token::getRoundCode()

Get the round code for this token



* Visibility: **public**




### getRoundDescription

    string Gems_Tracker_Token::getRoundDescription()





* Visibility: **public**




### getRoundId

    integer Gems_Tracker_Token::getRoundId()





* Visibility: **public**




### getRoundOrder

    integer Gems_Tracker_Token::getRoundOrder()





* Visibility: **public**




### getSubjectname

    string Gems_Tracker_Token::getSubjectname()

Return the name of the respondent

To be used when there is a relation and you need to know the name of the respondent

* Visibility: **public**




### getShowSnippetNames

    string Gems_Tracker_Token::getShowSnippetNames()

Returns a snippet name that can be used to display this token.



* Visibility: **public**




### getStatus

    string Gems_Tracker_Token::getStatus()

Returns a string that tells if the token is open, completed or any other
status you might like. This will not be interpreted by the tracker it is
for display purposes only



* Visibility: **public**




### getSurvey

    \Gems_Tracker_Survey Gems_Tracker_Token::getSurvey()





* Visibility: **public**




### getSurveyId

    integer Gems_Tracker_Token::getSurveyId()





* Visibility: **public**




### getSurveyAnswerModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Token::getSurveyAnswerModel(string $language)





* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### getSurveyName

    string Gems_Tracker_Token::getSurveyName()





* Visibility: **public**




### getTokenCountUnanswered

    integer Gems_Tracker_Token::getTokenCountUnanswered()

Returns the number of unanswered tokens for the person answering this token,
minus this token itself



* Visibility: **public**




### getTokenId

    string Gems_Tracker_Token::getTokenId()





* Visibility: **public**




### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Tracker_Token::getTrackEngine()

Get the track engine that generated this token



* Visibility: **public**




### getTrackId

    integer Gems_Tracker_Token::getTrackId()





* Visibility: **public**




### getTrackName

    mixed Gems_Tracker_Token::getTrackName()





* Visibility: **public**




### getUrl

    mixed Gems_Tracker_Token::getUrl(string $language, integer $userId)





* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;The language currently used by the user&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The id of the gems user&lt;/p&gt;



### getValidFrom

    \MUtil_Date Gems_Tracker_Token::getValidFrom()





* Visibility: **public**




### getValidUntil

    \MUtil_Date Gems_Tracker_Token::getValidUntil()





* Visibility: **public**




### hasAnswersLoaded

    boolean Gems_Tracker_Token::hasAnswersLoaded()

Returns true when the answers are loaded.

There may not be any answers, but the attemt to retrieve them was made.

* Visibility: **public**




### hasRelation

    boolean Gems_Tracker_Token::hasRelation()

Is this token linked to a relation?



* Visibility: **public**




### hasResult

    boolean Gems_Tracker_Token::hasResult()





* Visibility: **public**




### handleAfterCompletion

    array Gems_Tracker_Token::handleAfterCompletion()

Survey dependent calculations / answer changes that must occur after a survey is completed



* Visibility: **public**




### handleBeforeAnswering

    array Gems_Tracker_Token::handleBeforeAnswering()

Survey dependent calculations / answer changes that must occur after a survey is completed



* Visibility: **public**




### hasRedoCode

    boolean Gems_Tracker_Token::hasRedoCode()





* Visibility: **public**




### hasRedoCopyCode

    boolean Gems_Tracker_Token::hasRedoCopyCode()

True if the reception code is a redo survey copy.



* Visibility: **public**




### hasSuccesCode

    boolean Gems_Tracker_Token::hasSuccesCode()





* Visibility: **public**




### inSource

    boolean Gems_Tracker_Token::inSource()

True is this token was exported to the source.



* Visibility: **public**




### isCompleted

    boolean Gems_Tracker_Token::isCompleted()





* Visibility: **public**




### isCurrentlyValid

    boolean Gems_Tracker_Token::isCurrentlyValid()

True when the valid from is set and in the past and the valid until is not set or is in the future



* Visibility: **public**




### isExpired

    boolean Gems_Tracker_Token::isExpired()

True when the valid until is set and is in the past



* Visibility: **public**




### isNotYetValid

    boolean Gems_Tracker_Token::isNotYetValid()

True when the valid from is in the future or not yet set



* Visibility: **public**




### isValidFromManual

    boolean Gems_Tracker_Token::isValidFromManual()





* Visibility: **public**




### isValidUntilManual

    boolean Gems_Tracker_Token::isValidUntilManual()





* Visibility: **public**




### refresh

    \Gems_Tracker_Token Gems_Tracker_Token::refresh(array $gemsData)





* Visibility: **public**


#### Arguments
* $gemsData **array** - &lt;p&gt;Optional, the data refresh with, otherwise refresh from database.&lt;/p&gt;



### setCompletionTime

    \Gems_Tracker_Token Gems_Tracker_Token::setCompletionTime(string|\MUtil_Date $completionTime, integer $userId)





* Visibility: **public**


#### Arguments
* $completionTime **string|MUtil_Date** - &lt;p&gt;Completion time as a date or null&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### setNextToken

    \Gems_Tracker_Token Gems_Tracker_Token::setNextToken(\Gems_Tracker_Token $token)

Sets the next token in this track



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### setRawAnswers

    mixed Gems_Tracker_Token::setRawAnswers(array $answers)

Sets answers for this token to the values defined in the $answers array. Also handles updating the
internal answercache if present



* Visibility: **public**


#### Arguments
* $answers **array**



### setReceptionCode

    integer Gems_Tracker_Token::setReceptionCode(string $code, string $comment, integer $userId)

Set the reception code for this token and make sure the necessary
cascade to the source takes place.



* Visibility: **public**


#### Arguments
* $code **string** - &lt;p&gt;The new (non-success) reception code or a \Gems_Util_ReceptionCode object&lt;/p&gt;
* $comment **string** - &lt;p&gt;Comment False values leave value unchanged&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### setRoundDescription

    integer Gems_Tracker_Token::setRoundDescription(string $description, integer $userId)

Set a round description for the token



* Visibility: **public**


#### Arguments
* $description **string** - &lt;p&gt;The new round description&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### setValidFrom

    integer Gems_Tracker_Token::setValidFrom(mixed $validFrom, mixed $validUntil, integer $userId)





* Visibility: **public**


#### Arguments
* $validFrom **mixed** - &lt;p&gt;\Zend_Date or string&lt;/p&gt;
* $validUntil **mixed** - &lt;p&gt;null, \Zend_Date or string. False values leave values unchangeds&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### toResponseDatabase

    mixed Gems_Tracker_Token::toResponseDatabase(integer $userId)

Handle sending responses to the response database (if used)

Triggered by checkTokenCompletion

* Visibility: **protected**


#### Arguments
* $userId **integer** - &lt;p&gt;The id of the gems user&lt;/p&gt;



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


