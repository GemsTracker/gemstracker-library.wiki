Gems_Validate_ValidateSurveyExportCode
===============






* Class name: Gems_Validate_ValidateSurveyExportCode
* Namespace: 
* Parent class: Zend_Validate_Db_Abstract





Properties
----------


### $_surveyId

    private integer $_surveyId

Survey id



* Visibility: **private**


### $_tested

    private array $_tested





* Visibility: **private**


### $_messageTemplates

    protected array $_messageTemplates = array(self::ERROR_NO_RECORD_FOUND => 'No record matching %value% was found.', self::ERROR_RECORD_FOUND => 'A duplicate export code matching \'%value%\' was found.')





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Validate_ValidateSurveyExportCode::__construct(integer $surveyId, \Zend_Db_Adapter_Abstract $adapter)

Provides basic configuration for use with \Zend_Validate_Db Validators
Setting $exclude allows a single record to be excluded from matching.

The KeyFields are fields that occur as names in the context of the form and that
identify the current row - that can have the value.
A database adapter may optionally be supplied to avoid using the registered default adapter.

* Visibility: **public**


#### Arguments
* $surveyId **integer** - &lt;p&gt;Survey id for the current survey&lt;/p&gt;
* $adapter **Zend_Db_Adapter_Abstract** - &lt;p&gt;An optional database adapter to use.&lt;/p&gt;



### getSelect

    \Zend_Db_Select Gems_Validate_ValidateSurveyExportCode::getSelect()

Gets the select object to be used by the validator.

If no select object was supplied to the constructor,
then it will auto-generate one from the given table,
schema, field, and adapter options.

* Visibility: **public**




### isValid

    boolean Gems_Validate_ValidateSurveyExportCode::isValid(mixed $value, array $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **array**


