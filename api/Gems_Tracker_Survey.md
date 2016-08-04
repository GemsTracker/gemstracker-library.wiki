Gems_Tracker_Survey
===============

Object representing a specific Survey




* Class name: Gems_Tracker_Survey
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $_gemsSurvey

    private array $_gemsSurvey





* Visibility: **private**


### $_source

    private \Gems_Tracker_SourceInterface $_source





* Visibility: **private**


### $_surveyId

    private string $_surveyId





* Visibility: **private**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $events

    protected \Gems_Events $events





* Visibility: **protected**


### $exists

    public boolean $exists = true

True when the survey does exist.



* Visibility: **public**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_Survey::__construct(mixed $gemsSurveyData)





* Visibility: **public**


#### Arguments
* $gemsSurveyData **mixed** - &lt;p&gt;Token Id or array containing token record&lt;/p&gt;



### _ensureGroupData

    mixed Gems_Tracker_Survey::_ensureGroupData(boolean $reload)

Makes sure the group data is part of the $this->_gemsSurvey



* Visibility: **private**


#### Arguments
* $reload **boolean** - &lt;p&gt;Optional parameter to force reload.&lt;/p&gt;



### _updateSurvey

    integer Gems_Tracker_Survey::_updateSurvey(array $values, integer $userId)

Update the survey, both in the database and in memory.



* Visibility: **private**


#### Arguments
* $values **array** - &lt;p&gt;The values that this token should be set to&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Survey::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### copyTokenToSource

    integer Gems_Tracker_Survey::copyTokenToSource(\Gems_Tracker_Token $token, string $language)

Inserts the token in the source (if needed) and sets those attributes the source wants to set.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $language **string**



### getAnswerDateTime

    \MUtil_Date Gems_Tracker_Survey::getAnswerDateTime(string $fieldName, \Gems_Tracker_Token $token)

Returns a field from the raw answers as a date object.



* Visibility: **public**


#### Arguments
* $fieldName **string** - &lt;p&gt;Name of answer field&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### getAnswerSnippetNames

    array Gems_Tracker_Survey::getAnswerSnippetNames(\Gems_Tracker_Token $token)

Returns a snippet name that can be used to display the answers to the token or nothing.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### getAnswerModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Survey::getAnswerModel(string $language)

Returns a model for displaying the answers to this survey in the requested language.



* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### getCode

    string Gems_Tracker_Survey::getCode()





* Visibility: **public**




### getCompletionTime

    \MUtil_Date Gems_Tracker_Survey::getCompletionTime(\Gems_Tracker_Token $token)

The time the survey was completed according to the source



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### getDatesList

    array Gems_Tracker_Survey::getDatesList(string $language)

Returns an array containing fieldname => label for each date field in the survey.

Used in dropdown list etc..

* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### getDescription

    string Gems_Tracker_Survey::getDescription()





* Visibility: **public**




### getDuration

    string Gems_Tracker_Survey::getDuration()





* Visibility: **public**




### getExportCode

    string Gems_Tracker_Survey::getExportCode()





* Visibility: **public**




### getGroupId

    integer Gems_Tracker_Survey::getGroupId()





* Visibility: **public**




### getInsertDateUntil

    \MUtil_Date Gems_Tracker_Survey::getInsertDateUntil(\MUtil_Date $from)

Calculate the until date for single survey insertion



* Visibility: **public**


#### Arguments
* $from **MUtil_Date**



### getName

    string Gems_Tracker_Survey::getName()





* Visibility: **public**




### getQuestionInformation

    array Gems_Tracker_Survey::getQuestionInformation(string $language)

Returns an array of array with the structure:
     question => string,
     class    => question|question_sub
     group    => is for grouping
     type     => (optional) source specific type
     answers  => string for single types,
                 array for selection of,
                 nothing for no answer



* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### getQuestionList

    array Gems_Tracker_Survey::getQuestionList(string $language)

Returns a fieldlist with the field names as key and labels as array.



* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;



### getRawTokenAnswerRow

    array Gems_Tracker_Survey::getRawTokenAnswerRow(string $tokenId)

Returns the answers in simple raw array format, without value processing etc.

Function may return more fields than just the answers.

* Visibility: **public**


#### Arguments
* $tokenId **string** - &lt;p&gt;Gems Token Id&lt;/p&gt;



### getRawTokenAnswerRows

    array Gems_Tracker_Survey::getRawTokenAnswerRows(array $filter)

Returns the answers of multiple tokens in simple raw nested array format,
without value processing etc.

Function may return more fields than just the answers.

* Visibility: **public**


#### Arguments
* $filter **array** - &lt;p&gt;XXX&lt;/p&gt;



### getRawTokenAnswerRowsCount

    array Gems_Tracker_Survey::getRawTokenAnswerRowsCount(array $filter)

Returns the number of answers of multiple tokens



* Visibility: **public**


#### Arguments
* $filter **array** - &lt;p&gt;XXX&lt;/p&gt;



### getResultField

    string Gems_Tracker_Survey::getResultField()

Retrieve the name of the resultfield

The resultfield should be present in this surveys answers.

* Visibility: **public**




### getStartTime

    \MUtil_Date Gems_Tracker_Survey::getStartTime(\Gems_Tracker_Token $token)

The time the survey was started according to the source



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### getSource

    \Gems_Tracker_Source_SourceInterface Gems_Tracker_Survey::getSource()





* Visibility: **public**




### getSourceSurveyId

    integer Gems_Tracker_Survey::getSourceSurveyId()





* Visibility: **public**




### getStatus

    string Gems_Tracker_Survey::getStatus()





* Visibility: **public**




### getSurveyBeforeAnsweringEvent

    \Gems_Event_SurveyBeforeAnsweringEventInterface Gems_Tracker_Survey::getSurveyBeforeAnsweringEvent()

Return the Survey Before Answering event (if any)



* Visibility: **public**




### getSurveyCompletedEvent

    \Gems_Event_SurveyCompletedEventInterface Gems_Tracker_Survey::getSurveyCompletedEvent()

Return the Survey Completed event



* Visibility: **public**




### getSurveyId

    integer Gems_Tracker_Survey::getSurveyId()





* Visibility: **public**




### getTokenUrl

    string Gems_Tracker_Survey::getTokenUrl(\Gems_Tracker_Token $token, string $language)

Returns the url that (should) start the survey for this token



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $language **string**



### hasPdf

    boolean Gems_Tracker_Survey::hasPdf()





* Visibility: **public**




### inSource

    boolean Gems_Tracker_Survey::inSource(\Gems_Tracker_Token $token)

Checks whether the token is in the source.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### isActive

    boolean Gems_Tracker_Survey::isActive()





* Visibility: **public**




### isActiveInSource

    boolean Gems_Tracker_Survey::isActiveInSource()





* Visibility: **public**




### isCompleted

    boolean Gems_Tracker_Survey::isCompleted(\Gems_Tracker_Token $token)

Returns true if the survey was completed according to the source



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### isTakenByStaff

    boolean Gems_Tracker_Survey::isTakenByStaff()

Should this survey be filled in by staff members.



* Visibility: **public**




### saveSurvey

    integer Gems_Tracker_Survey::saveSurvey(array $values, integer $userId)

Update the survey, both in the database and in memory.



* Visibility: **public**


#### Arguments
* $values **array** - &lt;p&gt;The values that this token should be set to&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### updateConsent

    integer Gems_Tracker_Survey::updateConsent(\Gems_Tracker_Token $token, string $consentCode)

Updates the consent code of the the token in the source (if needed)



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $consentCode **string** - &lt;p&gt;Optional consent code, otherwise code from token is used.&lt;/p&gt;



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


