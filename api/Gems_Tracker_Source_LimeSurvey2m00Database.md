Gems_Tracker_Source_LimeSurvey2m00Database
===============

Class description of LimeSurvey1m91Database

Difference with 1.9 version:
  - private field was renamed to anonymized
  - url for survey was changed


* Class name: Gems_Tracker_Source_LimeSurvey2m00Database
* Namespace: 
* Parent class: [Gems_Tracker_Source_LimeSurvey1m91Database](Gems_Tracker_Source_LimeSurvey1m91Database.md)



Constants
----------


### CACHE_TOKEN_INFO

    const CACHE_TOKEN_INFO = 'tokenInfo'





### LS_DB_COMPLETION_FORMAT

    const LS_DB_COMPLETION_FORMAT = 'yyyy-MM-dd HH:mm'





### LS_DB_DATE_FORMAT

    const LS_DB_DATE_FORMAT = 'yyyy-MM-dd'





### LS_DB_DATETIME_FORMAT

    const LS_DB_DATETIME_FORMAT = 'yyyy-MM-dd HH:mm:ss'





### QUESTIONS_TABLE

    const QUESTIONS_TABLE = 'questions'





### SURVEY_TABLE

    const SURVEY_TABLE = 'survey_'





### SURVEYS_LANG_TABLE

    const SURVEYS_LANG_TABLE = 'surveys_languagesettings'





### SURVEYS_TABLE

    const SURVEYS_TABLE = 'surveys'





### TOKEN_TABLE

    const TOKEN_TABLE = 'tokens_'





Properties
----------


### $_anonymizedField

    protected string $_anonymizedField = 'private'





* Visibility: **protected**


### $_attributeMap

    protected array $_attributeMap = array('respondentid' => 'attribute_1', 'organizationid' => 'attribute_2', 'consentcode' => 'attribute_3', 'resptrackid' => 'attribute_4')

A map containing attributename => databasefieldname mappings

Should contain maps for respondentid, organizationid and consentcode.

* Visibility: **protected**


### $_fieldMaps

    private array $_fieldMaps





* Visibility: **private**


### $_languageMap

    private array $_languageMap





* Visibility: **private**


### $attributeSize

    protected integer $attributeSize = 255

The default text length attribute fields should have.



* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $logger

    protected \Gems_Log $logger





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $_gemsDb

    private \Gems_Task_TaskRunnerBatch $_gemsDb

Holds the current batch if there is any



* Visibility: **private**


### $_sourceData

    private array $_sourceData

The information from the gems__sources for this source



* Visibility: **private**


### $_sourceDb

    private \Zend_Db_Adapter_Abstract $_sourceDb

The database connection to the source, usedable by all implementations that use a database



* Visibility: **private**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


Methods
-------


### _checkTokenTable

    array Gems_Tracker_Source_LimeSurvey1m9Database::_checkTokenTable(array $tokenTable)

Check a token table for any changes needed by this version.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $tokenTable **array**



### _fillAttributeMap

    array Gems_Tracker_Source_LimeSurvey1m9Database::_fillAttributeMap(\Gems_Tracker_Token $token)

Returns a list of field names that should be set in a newly inserted token.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### addnewAttributeDefaults

    array Gems_Tracker_Source_LimeSurvey2m00Database::addnewAttributeDefaults(array $values)

Adds the fields without default new in 2.00



* Visibility: **public**
* This method is **static**.


#### Arguments
* $values **array**



### addnewAttributeFields

    array Gems_Tracker_Source_LimeSurvey2m00Database::addnewAttributeFields(array $tokenTable, array $missingFields)

Adds the fields without default new in 2.00



* Visibility: **public**
* This method is **static**.


#### Arguments
* $tokenTable **array**
* $missingFields **array**



### _getFieldMap

    \Gems_Tracker_Source_LimeSurvey1m9FieldMap Gems_Tracker_Source_LimeSurvey1m9Database::_getFieldMap(integer $sourceSurveyId, string $language)

Return a fieldmap object



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;
* $language **string** - &lt;p&gt;Optional (ISO) Language, uses default language for survey when null&lt;/p&gt;



### getTokenUrl

    string Gems_Tracker_Source_SourceInterface::getTokenUrl(\Gems_Tracker_Token $token, string $language, integer $surveyId, string $sourceSurveyId)

Returns the url that (should) start the survey for this token



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $language **string**
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### _checkReturnURI

    mixed Gems_Tracker_Source_LimeSurvey1m9Database::_checkReturnURI(string $sourceSurveyId, \Gems_Tracker_Survey $survey, array $messages)

Checks the return URI in LimeSurvey and sets it to the correct one when needed



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **string**
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $messages **array**



### _extractFieldLength

    integer Gems_Tracker_Source_LimeSurvey1m9Database::_extractFieldLength(string $typeDescr)





* Visibility: **private**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $typeDescr **string** - &lt;p&gt;E.g. int(11) or varchar(36)&lt;/p&gt;



### _filterAnswersOnly

    array Gems_Tracker_Source_LimeSurvey1m9Database::_filterAnswersOnly(integer $sourceSurveyId, array $answers)

Filters an answers array, return only those fields that where answered by the user.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;
* $answers **array**



### _getLanguage

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getLanguage(integer $sourceSurveyId, string $language)

Returns the langauge to use for the survey when this language is specified.

Uses the requested language if it exists for the survey, the default language for the survey otherwise

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) Language&lt;/p&gt;



### _getReturnURI

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getReturnURI()

Get the return URI to return from LimeSurvey to GemsTracker



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)




### _getReturnURIDescription

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getReturnURIDescription(string $language)

Get the return URI description to set in LimeSurvey



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $language **string**



### _getSid

    integer Gems_Tracker_Source_LimeSurvey1m9Database::_getSid(integer $surveyId)

Looks up the LimeSurvey Survey Id



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $surveyId **integer**



### _getSourceSurveysForSynchronisation

    array Gems_Tracker_Source_SourceAbstract::_getSourceSurveysForSynchronisation()

Returns all surveys for synchronization



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)




### _getSurveyLanguagesTableName

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getSurveyLanguagesTableName()

The survey languages table contains the survey level texts per survey



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)




### _getSurveyTableName

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getSurveyTableName(integer $sourceSurveyId)

There exists a survey table for each active survey. The table contains the answers to the survey



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;



### _getSurveysTableName

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getSurveysTableName()

The survey table contains one row per each survey in LS



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)




### _getToken

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getToken($tokenId, boolean $reverse)

Replaces hyphen with underscore so LimeSurvey won't choke on it



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $tokenId **mixed**
* $reverse **boolean** - &lt;p&gt;Reverse the action to go from limesurvey to GemsTracker token (default is false)&lt;/p&gt;



### _getTokenTableName

    string Gems_Tracker_Source_LimeSurvey1m9Database::_getTokenTableName(integer $sourceSurveyId)

There exists a token table for each active survey with tokens.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;



### _isLanguage

    boolean Gems_Tracker_Source_LimeSurvey1m9Database::_isLanguage(integer $sourceSurveyId, string $language)

Check if the specified language is available in Lime Survey



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) Language&lt;/p&gt;



### checkSourceActive

    boolean Gems_Tracker_Source_SourceInterface::checkSourceActive(integer $userId)

Checks wether this particular source is active or not and should handle updating the gems-db
with the right information about this source



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### checkSurvey

    mixed Gems_Tracker_Source_SourceInterface::checkSurvey(string $sourceSurveyId, integer $surveyId, integer $userId)

Survey source synchronization check function



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $sourceSurveyId **string**
* $surveyId **integer**
* $userId **integer**



### copyTokenToSource

    integer Gems_Tracker_Source_SourceInterface::copyTokenToSource(\Gems_Tracker_Token $token, string $language, integer $surveyId, string $sourceSurveyId)

Inserts the token in the source (if needed) and sets those attributes the source wants to set.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $language **string**
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getAnswerDateTime

    \MUtil_Date Gems_Tracker_Source_SourceInterface::getAnswerDateTime(string $fieldName, \Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Returns a field from the raw answers as a date object.

A seperate function as only the source knows what format the date/time value has.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $fieldName **string** - &lt;p&gt;Name of answer field&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getAttributes

    mixed Gems_Tracker_Source_LimeSurvey1m9Database::getAttributes()





* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)




### getCompletionTime

    \MUtil_Date Gems_Tracker_Source_SourceInterface::getCompletionTime(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Gets the time the survey was completed according to the source

A source always return null when it does not know this time (or does not know
it well enough). In the case \Gems_Tracker_Token will do it's best to keep
track by itself.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getCompletedTokens

    array Gems_Tracker_Source_LimeSurvey1m9Database::getCompletedTokens(array $tokenIds, integer $sourceSurveyId)

Bulk check token completion

Returns all tokens from the input array that are completed, by doing
this in bulk we saved overhead and only do a deep check on the completed
tokens.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $tokenIds **array**
* $sourceSurveyId **integer**



### getDatesList

    array Gems_Tracker_Source_SourceInterface::getDatesList(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array containing fieldname => label for each date field in the survey.

Used in dropdown list etc..

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getFullQuestionList

    array Gems_Tracker_Source_LimeSurvey1m9Database::getFullQuestionList(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array of arrays with the structure:
     question => string,
     class    => question|question_sub
     group    => is for grouping
     type     => (optional) source specific type
     answers  => string for single types,
                 array for selection of,
                 nothing for no answer



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getQuestionInformation

    array Gems_Tracker_Source_SourceInterface::getQuestionInformation(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array of arrays with the structure:
     question => string,
     class    => question|question_sub
     group    => is for grouping
     type     => (optional) source specific type
     answers  => string for single types,
                 array for selection of,
                 nothing for no answer



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getQuestionList

    array Gems_Tracker_Source_SourceInterface::getQuestionList(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array containing fieldname => label for dropdown list etc.

.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRow

    array Gems_Tracker_Source_SourceInterface::getRawTokenAnswerRow(string $tokenId, integer $surveyId, string $sourceSurveyId)

Returns the answers in simple raw array format, without value processing etc.

Function may return more fields than just the answers.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $tokenId **string** - &lt;p&gt;Gems Token Id&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRows

    array Gems_Tracker_Source_SourceInterface::getRawTokenAnswerRows(array $filter, integer $surveyId, string $sourceSurveyId)

Returns the answers of multiple tokens in simple raw nested array format,
without value processing etc.

Function may return more fields than just the answers.
The $filter param is an array of filters to apply to the selection, it has
some special formatting rules. The key is the db-field to filter on and the
value could be a value or an array of values to filter on.

Special keys that should be mapped to the right field by the source are:
 respondentid
 organizationid
 consentcode
 token

So a filter of [token]=>[abc-def][def-abc] will return the results for these two tokens
while a filter of [organizationid] => 70 will return all results for this organization.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $filter **array** - &lt;p&gt;filter array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRowsCount

    integer Gems_Tracker_Source_SourceInterface::getRawTokenAnswerRowsCount(array $filter, integer $surveyId, string $sourceSurveyId)

Returns the recordcount for a given filter



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $filter **array** - &lt;p&gt;filter array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRowsSelect

    \Zend_Db_Select Gems_Tracker_Source_LimeSurvey1m9Database::getRawTokenAnswerRowsSelect(array $filter, \type $surveyId, \type $sourceSurveyId)

Get the select object to use for RawTokenAnswerRows



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $filter **array**
* $surveyId **type**
* $sourceSurveyId **type**



### getStartTime

    \MUtil_Date Gems_Tracker_Source_SourceInterface::getStartTime(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Gets the time the survey was started according to the source.

A source always return null when it does not know this time (or does not know
it well enough). In the case \Gems_Tracker_Token will do it's best to keep
track by itself.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getSurveyAnswerModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Source_SourceInterface::getSurveyAnswerModel(\Gems_Tracker_Survey $survey, string $language, string $sourceSurveyId)

Returns a model for the survey answers



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $language **string** - &lt;p&gt;Optional (ISO) language string&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getTokenInfo

    \type Gems_Tracker_Source_LimeSurvey1m9Database::getTokenInfo(\Gems_Tracker_Token $token, \type $surveyId, \type $sourceSurveyId, array $fields)

Retrieve all fields stored in the token table, and store them in the tokencache



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_LimeSurvey1m9Database](Gems_Tracker_Source_LimeSurvey1m9Database.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $surveyId **type**
* $sourceSurveyId **type**
* $fields **array**



### inSource

    boolean Gems_Tracker_Source_SourceInterface::inSource(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Returns true if a batch is set



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### isCompleted

    boolean Gems_Tracker_Source_SourceInterface::isCompleted(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Returns true if the survey was completed according to the source



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### setRawTokenAnswers

    true Gems_Tracker_Source_SourceInterface::setRawTokenAnswers(\Gems_Tracker_Token $token, $answers, integer $surveyId, string $sourceSurveyId)

Set the batch to be used by this source

Use $this->hasBatch to check for existence

* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $answers **mixed** - &lt;p&gt;array Field =&gt; Value array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### setTokenCompletionTime

    mixed Gems_Tracker_Source_SourceInterface::setTokenCompletionTime(\Gems_Tracker_Token $token, \Zend_Date|null $completionTime, integer $surveyId, string $sourceSurveyId)

Sets the completion time.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $completionTime **Zend_Date|null** - &lt;p&gt;\Zend_Date or null&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id (actually required)&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### updateConsent

    array Gems_Tracker_Source_SourceInterface::updateConsent(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId, string $consentCode)

Updates the gems database with the latest information about the surveys in this source adapter



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;
* $consentCode **string** - &lt;p&gt;Optional consent code, otherwise code from token is used.&lt;/p&gt;



### __construct

    mixed Gems_Tracker_Source_SourceInterface::__construct(array $sourceData, \Zend_Db_Adapter_Abstract $gemsDb)

Standard constructor for sources



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $sourceData **array** - &lt;p&gt;The information from gems__sources for this source.&lt;/p&gt;
* $gemsDb **Zend_Db_Adapter_Abstract** - &lt;p&gt;Do not want to copy db using registry because that is public and this should be private&lt;/p&gt;



### _getGemsSurveysForSynchronisation

    array Gems_Tracker_Source_SourceAbstract::_getGemsSurveysForSynchronisation()

Returns all surveys for synchronization



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)




### _getTokenFromSqlWhere

    string Gems_Tracker_Source_SourceAbstract::_getTokenFromSqlWhere(string $from, string $fieldName)

Creates a where filter statement for tokens that do not
have a correct name and are in a tokens table



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $from **string** - &lt;p&gt;The tokens that should not occur&lt;/p&gt;
* $fieldName **string** - &lt;p&gt;Name of database field to use&lt;/p&gt;



### _getTokenFromToSql

    string Gems_Tracker_Source_SourceAbstract::_getTokenFromToSql(string $from, string $to, string $fieldName)

Creates a SQL update statement for tokens that do not
have a correct name and are in a tokens table.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $from **string** - &lt;p&gt;The tokens that should not occur&lt;/p&gt;
* $to **string** - &lt;p&gt;The tokens that replace them&lt;/p&gt;
* $fieldName **string** - &lt;p&gt;Name of database field to use&lt;/p&gt;



### _updateGemsSurveyExists

    array Gems_Tracker_Source_SourceAbstract::_updateGemsSurveyExists(array $surveyorSids, integer $userId)

This helper function updates the surveys in the gems_surveys table that
no longer exist in in the source and returns a list of their names.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $surveyorSids **array** - &lt;p&gt;The gsu_surveyor_id&#039;s that ARE in the source&lt;/p&gt;
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### _updateSource

    integer Gems_Tracker_Source_SourceAbstract::_updateSource(array $values, integer $userId)

Updates this source, both in the database and in memory.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $values **array** - &lt;p&gt;The values that this source should be set to&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### addDatabasePrefix

    string Gems_Tracker_Source_SourceAbstract::addDatabasePrefix(\return $tableName, boolean $addDatabaseName)

Adds database (if needed) and tablename prefix to the table name



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $tableName **return**
* $addDatabaseName **boolean** - &lt;p&gt;Optional, when true (= default) and there is a database name then it is prepended to the name.&lt;/p&gt;



### filterLimitOffset

    mixed Gems_Tracker_Source_SourceAbstract::filterLimitOffset(array $filter, \Zend_Db_Select $select)

Extract limit and offset from the filter and add it to a select



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $filter **array**
* $select **Zend_Db_Select**



### getBaseUrl

    string Gems_Tracker_Source_SourceAbstract::getBaseUrl()





* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)




### getId

    integer Gems_Tracker_Source_SourceInterface::getId()





* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)




### getSourceDatabase

    \Zend_Db_Adapter_Abstract Gems_Tracker_Source_SourceInterface::getSourceDatabase()

Get the db adapter for this source



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)




### getSurveyData

    array Gems_Tracker_Source_SourceAbstract::getSurveyData(integer $surveyId, string $field)

Returns all info from the Gems surveys table for a givens Gems Survey Id

Uses internal caching to prevent multiple db lookups during a program run (so no caching
beyond page generation time)

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $surveyId **integer**
* $field **string** - &lt;p&gt;Optional field to retrieve data for&lt;/p&gt;



### synchronizeSurveyBatch

    array Gems_Tracker_Source_SourceInterface::synchronizeSurveyBatch(\Gems_Task_TaskRunnerBatch $batch, integer $userId)

Updates the gems database with the latest information about the surveys in this source adapter



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### updateTokens

    integer Gems_Tracker_Source_SourceAbstract::updateTokens(integer $userId, $updateTokens)

Updates the gems__tokens table so all tokens stick to the (possibly) new token name rules.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;
* $updateTokens **mixed**


