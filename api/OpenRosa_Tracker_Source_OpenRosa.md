OpenRosa_Tracker_Source_OpenRosa
===============

Abstract implementation of SourceInterface containing basic utilities and logical
separation between the Gems database and the Source database




* Class name: OpenRosa_Tracker_Source_OpenRosa
* Namespace: 
* Parent class: [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)





Properties
----------


### $formDir

    protected string $formDir

This holds the path to the location where the form definitions will be stored.



* Visibility: **protected**


### $baseDir

    protected string $baseDir

This holds the path to the location where OpenRosa will store it's files.

Will be set on init to: GEMS_ROOT_DIR . '/var/uploads/openrosa/';

* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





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


### __construct

    mixed Gems_Tracker_Source_SourceInterface::__construct(array $sourceData, \Zend_Db_Adapter_Abstract $gemsDb)

Standard constructor for sources



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $sourceData **array** - &lt;p&gt;The information from gems__sources for this source.&lt;/p&gt;
* $gemsDb **Zend_Db_Adapter_Abstract** - &lt;p&gt;Do not want to copy db using registry because that is public and this should be private&lt;/p&gt;



### _checkDir

    \Directory OpenRosa_Tracker_Source_OpenRosa::_checkDir(\type $directory)

Open the dir, suppressing possible errors and try to
create when it does not exist



* Visibility: **protected**


#### Arguments
* $directory **type**



### _getSid

    \type OpenRosa_Tracker_Source_OpenRosa::_getSid(\type $surveyId)

Returns the source surveyId for a given Gems survey Id



* Visibility: **private**


#### Arguments
* $surveyId **type**



### _getSourceSurveysForSynchronisation

    array Gems_Tracker_Source_SourceAbstract::_getSourceSurveysForSynchronisation()

Returns all surveys for synchronization



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Source_SourceAbstract](Gems_Tracker_Source_SourceAbstract.md)




### _scanForms

    mixed OpenRosa_Tracker_Source_OpenRosa::_scanForms()





* Visibility: **protected**




### checkSourceActive

    boolean Gems_Tracker_Source_SourceInterface::checkSourceActive(integer $userId)

Checks wether this particular source is active or not and should handle updating the gems-db
with the right information about this source



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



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

    \Zend_Db_Select OpenRosa_Tracker_Source_OpenRosa::getRawTokenAnswerRowsSelect(array $filter, \type $surveyId, \type $sourceSurveyId)

Get the select object to use for RawTokenAnswerRows



* Visibility: **public**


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



### getSurvey

    \OpenRosa_Tracker_Source_OpenRosa_Form OpenRosa_Tracker_Source_OpenRosa::getSurvey(\type $surveyId, \type $sourceSurveyId)





* Visibility: **public**


#### Arguments
* $surveyId **type**
* $sourceSurveyId **type**



### getSurveyInfo

    array OpenRosa_Tracker_Source_OpenRosa::getSurveyInfo(integer $sourceSurveyId)

Return info about the survey (row from gems__openrosaforms)



* Visibility: **public**


#### Arguments
* $sourceSurveyId **integer**



### getSurveyAnswerModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Source_SourceInterface::getSurveyAnswerModel(\Gems_Tracker_Survey $survey, string $language, string $sourceSurveyId)

Returns a model for the survey answers



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $language **string** - &lt;p&gt;Optional (ISO) language string&lt;/p&gt;
* $sourceSurveyId **string** - &lt;p&gt;Optional Survey Id used by source&lt;/p&gt;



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



### checkSurvey

    mixed Gems_Tracker_Source_SourceInterface::checkSurvey(string $sourceSurveyId, integer $surveyId, integer $userId)

Survey source synchronization check function



* Visibility: **public**
* This method is defined by [Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)


#### Arguments
* $sourceSurveyId **string**
* $surveyId **integer**
* $userId **integer**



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


