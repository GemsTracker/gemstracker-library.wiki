Gems_Tracker_Source_LimeSurvey1m9FieldMap
===============

A fieldmap object adds LS source code knowledge and interpretation to the database data
about a survey. This enables the code to work with the survey object.




* Class name: Gems_Tracker_Source_LimeSurvey1m9FieldMap
* Namespace: 



Constants
----------


### ANSWERS_TABLE

    const ANSWERS_TABLE = 'answers'





### ATTRIBUTES_TABLE

    const ATTRIBUTES_TABLE = 'question_attributes'





### GROUPS_TABLE

    const GROUPS_TABLE = 'groups'





### QUESTIONS_TABLE

    const QUESTIONS_TABLE = 'questions'





### INTERNAL

    const INTERNAL = 'stamp'





Properties
----------


### $_answers

    protected mixed $_answers





* Visibility: **protected**


### $_attributes

    protected mixed $_attributes





* Visibility: **protected**


### $_fieldMap

    protected mixed $_fieldMap





* Visibility: **protected**


### $_hardAnswers

    protected mixed $_hardAnswers





* Visibility: **protected**


### $_titlesMap

    protected mixed $_titlesMap





* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $language

    protected string $language

The language of this fieldmap



* Visibility: **protected**


### $ldDb

    protected \Zend_Db_Adapter_Abstract $ldDb

Limesurvey database adapter



* Visibility: **protected**


### $tableMetaData

    protected mixed $tableMetaData





* Visibility: **protected**


### $tablePrefix

    protected string $tablePrefix

Prefix to add to standard table name



* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $sourceSurveyId

    protected integer $sourceSurveyId

The Lime Survey survey Id



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::__construct(integer $sourceSurveyId, string $language, \Zend_Db_Adapter_Abstract $lsDb, \Zend_Translate $translate, \type $tablePrefix)

Construct a fieldmap object to add LS source code knowledge and interpretation to the database data about a survey.



* Visibility: **public**


#### Arguments
* $sourceSurveyId **integer** - &lt;p&gt;Survey ID&lt;/p&gt;
* $language **string** - &lt;p&gt;(ISO) Language&lt;/p&gt;
* $lsDb **Zend_Db_Adapter_Abstract** - &lt;p&gt;The Lime Survey database connection&lt;/p&gt;
* $translate **Zend_Translate** - &lt;p&gt;A translate object&lt;/p&gt;
* $tablePrefix **type** - &lt;p&gt;The prefix to use for all LS tables (in this installation)&lt;/p&gt;



### _getAnswersTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getAnswersTableName()

The answers table contains code => answer sets per question/language/scale_id



* Visibility: **protected**




### _getGroupsTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getGroupsTableName()

The groups table contains group texts per group id / language



* Visibility: **protected**




### _getFixedAnswers

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getFixedAnswers($type)





* Visibility: **private**


#### Arguments
* $type **mixed**



### _getHardAnswers

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getHardAnswers(integer $qid, integer $scale_id)

Returns the answers for a matrix or list type question from the answers table

Uses 1 query to retrieve all answers and serves them as needed

* Visibility: **private**


#### Arguments
* $qid **integer** - &lt;p&gt;Question ID&lt;/p&gt;
* $scale_id **integer** - &lt;p&gt;Scale ID&lt;/p&gt;



### _getMap

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getMap()





* Visibility: **protected**




### _getMultiOptions

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getMultiOptions($field)

Return an array with all possible answers for a given sid/field combination



* Visibility: **protected**


#### Arguments
* $field **mixed** - &lt;p&gt;Field from getFieldMap function&lt;/p&gt;



### _getPossibleAnswers

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getPossibleAnswers($field)

Return an array with all possible answers for a given sid/field combination



* Visibility: **private**


#### Arguments
* $field **mixed** - &lt;p&gt;Field from getFieldMap function&lt;/p&gt;



### _getQuestionAttribute

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getQuestionAttribute(string $qid, string $subId, \mxied $default)

Return a certain question attribute or the default value if it does not exist.



* Visibility: **protected**


#### Arguments
* $qid **string**
* $subId **string**
* $default **mxied**



### _getQuestionAttributesTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getQuestionAttributesTableName()

The question attributes table contains all non-translateable settings for a question, e.g. 'page_break'



* Visibility: **protected**




### _getQuestionsTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getQuestionsTableName()

The question table contains one row per language per question per survey in LS.

All non-text data is replicated over all the question/language rows.

* Visibility: **protected**




### _getSurveysTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getSurveysTableName()

The survey table contains one row per each survey in LS



* Visibility: **protected**




### _getSurveyTableName

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getSurveyTableName()

There exists a survey table for each active survey. The table contains the answers to the survey



* Visibility: **protected**




### _getTitlesMap

    array Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getTitlesMap()

Returns a map of databasecode => questioncode



* Visibility: **private**




### _getType

    integer Gems_Tracker_Source_LimeSurvey1m9FieldMap::_getType($field)

Returns



* Visibility: **protected**


#### Arguments
* $field **mixed** - &lt;p&gt;Field from _getMap function&lt;/p&gt;



### applyToModel

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::applyToModel(\MUtil_Model_ModelAbstract $model)

Applies the fieldmap data to the model



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### getDateFormats

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::getDateFormats($fieldname, $type)





* Visibility: **protected**


#### Arguments
* $fieldname **mixed**
* $type **mixed**



### getFieldTableDataType

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::getFieldTableDataType($fieldname)





* Visibility: **protected**


#### Arguments
* $fieldname **mixed**



### getFullQuestionList

    array Gems_Tracker_Source_LimeSurvey1m9FieldMap::getFullQuestionList(string $forType)

Returns an array containing fieldname => label for dropdown list etc.

.

* Visibility: **public**


#### Arguments
* $forType **string** - &lt;p&gt;Optional type filter&lt;/p&gt;



### getQuestionInformation

    array Gems_Tracker_Source_LimeSurvey1m9FieldMap::getQuestionInformation()

Returns an array of array with the structure:
     question => string,
     class    => question|question_sub
     group    => is for grouping
     type     => (optional) source specific type
     answers  => string for single types,
                 array for selection of,
                 nothing for no answer



* Visibility: **public**




### getQuestionList

    array Gems_Tracker_Source_LimeSurvey1m9FieldMap::getQuestionList(string $forType)

Returns an array containing fieldname => label for dropdown list etc.

.

* Visibility: **public**


#### Arguments
* $forType **string** - &lt;p&gt;Optional type filter&lt;/p&gt;



### loadTableMetaData

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::loadTableMetaData()





* Visibility: **protected**




### mapKeysToTitles

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::mapKeysToTitles(array $values)

Changes the keys of the values array to the more readable titles
also available in LimeSurvey



* Visibility: **public**


#### Arguments
* $values **array**



### mapTitlesToKeys

    mixed Gems_Tracker_Source_LimeSurvey1m9FieldMap::mapTitlesToKeys(array $values)

Changes the keys of the values array to the more readable titles
also available in LimeSurvey



* Visibility: **public**


#### Arguments
* $values **array**



### removeMarkup

    string Gems_Tracker_Source_LimeSurvey1m9FieldMap::removeMarkup(string $text)

Removes all markup from input



* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Input possibly containing html&lt;/p&gt;


