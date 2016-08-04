Gems_Model_Translator_AnswerTranslatorAbstract
===============

Make sure a \Gems_Form is used for validation




* Class name: Gems_Model_Translator_AnswerTranslatorAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: [Gems_Model_ModelTranslatorAbstract](Gems_Model_ModelTranslatorAbstract.md)



Constants
----------


### TOKEN_DOUBLE

    const TOKEN_DOUBLE = 'double'





### TOKEN_ERROR

    const TOKEN_ERROR = 'error'





### TOKEN_OVERWRITE

    const TOKEN_OVERWRITE = 'overwrite'





### TOKEN_SKIP

    const TOKEN_SKIP = 'skip'





Properties
----------


### $_noToken

    protected string $_noToken = self::TOKEN_ERROR

One of the TOKEN_ constants telling what to do when no token exists



* Visibility: **protected**


### $_skipUnknownPatients

    protected boolean $_skipUnknownPatients = false





* Visibility: **protected**


### $_surveyId

    protected integer $_surveyId

The Gems id of the survey to import to



* Visibility: **protected**


### $_tokenCompleted

    protected string $_tokenCompleted = self::TOKEN_ERROR

One of the TOKEN_ constants telling what to do when the token is completed



* Visibility: **protected**


### $_trackId

    protected integer $_trackId

The id of the track to import to or null



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $orgIdField

    protected string $orgIdField = 'organization_id'

The name of the field to (temporarily) store the organization id in



* Visibility: **protected**


### $orgTranslations

    protected array $orgTranslations

Extra values the origanization id field accepts



* Visibility: **protected**


### $patientNrField

    protected string $patientNrField = 'patient_id'

The name of the field to (temporarily) store the patient nr in



* Visibility: **protected**


### $saveTask

    protected string $saveTask = 'Import_SaveAnswerTask'

The task used for import



* Visibility: **protected**


Methods
-------


### addSaveTask

    \MUtil_Model_ModelTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::addSaveTask(\MUtil_Task_TaskBatch $importBatch, string $key, array $row)

Add the current row to a (possibly separate) batch that does the importing.



* Visibility: **public**


#### Arguments
* $importBatch **MUtil_Task_TaskBatch** - &lt;p&gt;The import batch to impor this row into&lt;/p&gt;
* $key **string** - &lt;p&gt;The current iterator key&lt;/p&gt;
* $row **array** - &lt;p&gt;translated and validated row&lt;/p&gt;



### afterRegistry

    void Gems_Model_Translator_AnswerTranslatorAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### checkPatient

    boolean Gems_Model_Translator_AnswerTranslatorAbstract::checkPatient(string $patientNr, integer $orgId)

Check should a patient be imported



* Visibility: **protected**


#### Arguments
* $patientNr **string**
* $orgId **integer**



### checkRegistryRequestsAnswers

    boolean Gems_Model_Translator_AnswerTranslatorAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### findRespondentTrackFor

    integer|null Gems_Model_Translator_AnswerTranslatorAbstract::findRespondentTrackFor(array $row)

If the token can be created find the respondent track for the token



* Visibility: **protected**
* This method is **abstract**.


#### Arguments
* $row **array**



### findTokenFor

    string|null Gems_Model_Translator_AnswerTranslatorAbstract::findTokenFor(array $row)

Find the token id using the passed row data and
the other translator parameters.



* Visibility: **protected**
* This method is **abstract**.


#### Arguments
* $row **array**



### getFieldsTranslations

    array Gems_Model_Translator_AnswerTranslatorAbstract::getFieldsTranslations()

Get information on the field translations



* Visibility: **public**




### getNoToken

    string Gems_Model_Translator_AnswerTranslatorAbstract::getNoToken()

Get the treatment when no token exists



* Visibility: **public**




### getNoTokenError

    string Gems_Model_Translator_AnswerTranslatorAbstract::getNoTokenError(array $row, $key)

Get the error message for when no token exists



* Visibility: **public**


#### Arguments
* $row **array**
* $key **mixed**



### getSurveyId

    integer Gems_Model_Translator_AnswerTranslatorAbstract::getSurveyId()

Get the id of the survey to import to



* Visibility: **public**




### getTokenCompleted

    string Gems_Model_Translator_AnswerTranslatorAbstract::getTokenCompleted()

Get the treatment for completed tokens



* Visibility: **public**




### getTrackId

    integer Gems_Model_Translator_AnswerTranslatorAbstract::getTrackId()

Get the id of the track to import to or null



* Visibility: **public**




### setNoToken

    \Gems_Model_Translator_AnswerTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::setNoToken(string $noToken)

Get the treatment when no token exists



* Visibility: **public**


#### Arguments
* $noToken **string** - &lt;p&gt;One of the TOKEN_ constants, but not TOKEN_OVERWRITE.&lt;/p&gt;



### setSkipUnknownPatients

    \Gems_Model_Translator_AnswerTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::setSkipUnknownPatients(boolean $skip)

Get the treatment when no token exists



* Visibility: **public**


#### Arguments
* $skip **boolean**



### setSurveyId

    \Gems_Model_Translator_AnswerTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::setSurveyId(integer $surveyId)

Set the id of the survey to import to



* Visibility: **public**


#### Arguments
* $surveyId **integer**



### setTokenCompleted

    \Gems_Model_Translator_AnswerTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::setTokenCompleted(string $tokenCompleted)

Set the treatment for answered or double tokens



* Visibility: **public**


#### Arguments
* $tokenCompleted **string** - &lt;p&gt;One f the TOKEN_ constants.&lt;/p&gt;



### setTrackId

    \Gems_Model_Translator_AnswerTranslatorAbstract Gems_Model_Translator_AnswerTranslatorAbstract::setTrackId(integer $trackId)

Set the id of the track to import to or null



* Visibility: **public**


#### Arguments
* $trackId **integer**



### translateRowValues

    mixed Gems_Model_Translator_AnswerTranslatorAbstract::translateRowValues(mixed $row, scalar $key)

Perform any translations necessary for the code to work



* Visibility: **public**


#### Arguments
* $row **mixed** - &lt;p&gt;array or \Traversable row&lt;/p&gt;
* $key **scalar**



### validateRowValues

    mixed Gems_Model_Translator_AnswerTranslatorAbstract::validateRowValues(array $row, scalar $key)

Validate the data against the target form



* Visibility: **public**


#### Arguments
* $row **array**
* $key **scalar**



### _createTargetForm

    \MUtil_Form Gems_Model_ModelTranslatorAbstract::_createTargetForm()

Create an empty form for filtering and validation



* Visibility: **protected**
* This method is defined by [Gems_Model_ModelTranslatorAbstract](Gems_Model_ModelTranslatorAbstract.md)



