Gems_Tracker_Source_SourceInterface
===============

Interface description of SourceInterface for (external) survey sources.




* Interface name: Gems_Tracker_Source_SourceInterface
* Namespace: 
* This is an **interface**
* This interface extends: MUtil_Registry_TargetInterface





Methods
-------


### __construct

    mixed Gems_Tracker_Source_SourceInterface::__construct(array $sourceData, \Zend_Db_Adapter_Abstract $gemsDb)

Standard constructor for sources



* Visibility: **public**


#### Arguments
* $sourceData **array** - &lt;p&gt;The information from gems__sources for this source.&lt;/p&gt;
* $gemsDb **Zend_Db_Adapter_Abstract** - &lt;p&gt;Do not want to copy db using registry because that is public and this should be private&lt;/p&gt;



### checkSourceActive

    boolean Gems_Tracker_Source_SourceInterface::checkSourceActive(integer $userId)

Checks wether this particular source is active or not and should handle updating the gems-db
with the right information about this source



* Visibility: **public**


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### checkSurvey

    mixed Gems_Tracker_Source_SourceInterface::checkSurvey(string $sourceSurveyId, integer $surveyId, integer $userId)

Survey source synchronization check function



* Visibility: **public**


#### Arguments
* $sourceSurveyId **string**
* $surveyId **integer**
* $userId **integer**



### copyTokenToSource

    integer Gems_Tracker_Source_SourceInterface::copyTokenToSource(\Gems_Tracker_Token $token, string $language, integer $surveyId, string $sourceSurveyId)

Inserts the token in the source (if needed) and sets those attributes the source wants to set.



* Visibility: **public**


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


#### Arguments
* $fieldName **string** - &lt;p&gt;Name of answer field&lt;/p&gt;
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getCompletionTime

    \MUtil_Date Gems_Tracker_Source_SourceInterface::getCompletionTime(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Gets the time the survey was completed according to the source

A source always return null when it does not know this time (or does not know
it well enough). In the case \Gems_Tracker_Token will do it's best to keep
track by itself.

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getDatesList

    array Gems_Tracker_Source_SourceInterface::getDatesList(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array containing fieldname => label for each date field in the survey.

Used in dropdown list etc..

* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getId

    integer Gems_Tracker_Source_SourceInterface::getId()





* Visibility: **public**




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


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getQuestionList

    array Gems_Tracker_Source_SourceInterface::getQuestionList(string $language, integer $surveyId, string $sourceSurveyId)

Returns an array containing fieldname => label for dropdown list etc.

.

* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;(ISO) language string&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRow

    array Gems_Tracker_Source_SourceInterface::getRawTokenAnswerRow(string $tokenId, integer $surveyId, string $sourceSurveyId)

Returns the answers in simple raw array format, without value processing etc.

Function may return more fields than just the answers.

* Visibility: **public**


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


#### Arguments
* $filter **array** - &lt;p&gt;filter array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getRawTokenAnswerRowsCount

    integer Gems_Tracker_Source_SourceInterface::getRawTokenAnswerRowsCount(array $filter, integer $surveyId, string $sourceSurveyId)

Returns the recordcount for a given filter



* Visibility: **public**


#### Arguments
* $filter **array** - &lt;p&gt;filter array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getSourceDatabase

    \Zend_Db_Adapter_Abstract Gems_Tracker_Source_SourceInterface::getSourceDatabase()

Get the db adapter for this source



* Visibility: **public**




### getStartTime

    \MUtil_Date Gems_Tracker_Source_SourceInterface::getStartTime(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Gets the time the survey was started according to the source.

A source always return null when it does not know this time (or does not know
it well enough). In the case \Gems_Tracker_Token will do it's best to keep
track by itself.

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getSurveyAnswerModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Source_SourceInterface::getSurveyAnswerModel(\Gems_Tracker_Survey $survey, string $language, string $sourceSurveyId)

Returns a model for the survey answers



* Visibility: **public**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $language **string** - &lt;p&gt;Optional (ISO) language string&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### getTokenUrl

    string Gems_Tracker_Source_SourceInterface::getTokenUrl(\Gems_Tracker_Token $token, string $language, integer $surveyId, string $sourceSurveyId)

Returns the url that (should) start the survey for this token



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $language **string**
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### inSource

    boolean Gems_Tracker_Source_SourceInterface::inSource(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Returns true if a batch is set



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### isCompleted

    boolean Gems_Tracker_Source_SourceInterface::isCompleted(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId)

Returns true if the survey was completed according to the source



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### setRawTokenAnswers

    true Gems_Tracker_Source_SourceInterface::setRawTokenAnswers(\Gems_Tracker_Token $token, $answers, integer $surveyId, string $sourceSurveyId)

Set the batch to be used by this source

Use $this->hasBatch to check for existence

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $answers **mixed** - &lt;p&gt;array Field =&gt; Value array&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### setTokenCompletionTime

    mixed Gems_Tracker_Source_SourceInterface::setTokenCompletionTime(\Gems_Tracker_Token $token, \Zend_Date|null $completionTime, integer $surveyId, string $sourceSurveyId)

Sets the completion time.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;
* $completionTime **Zend_Date|null** - &lt;p&gt;\Zend_Date or null&lt;/p&gt;
* $surveyId **integer** - &lt;p&gt;Gems Survey Id (actually required)&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



### synchronizeSurveyBatch

    array Gems_Tracker_Source_SourceInterface::synchronizeSurveyBatch(\Gems_Task_TaskRunnerBatch $batch, integer $userId)

Updates the gems database with the latest information about the surveys in this source adapter



* Visibility: **public**


#### Arguments
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### updateConsent

    array Gems_Tracker_Source_SourceInterface::updateConsent(\Gems_Tracker_Token $token, integer $surveyId, string $sourceSurveyId, string $consentCode)

Updates the gems database with the latest information about the surveys in this source adapter



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $surveyId **integer** - &lt;p&gt;Gems Survey Id&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;
* $consentCode **string** - &lt;p&gt;Optional consent code, otherwise code from token is used.&lt;/p&gt;


