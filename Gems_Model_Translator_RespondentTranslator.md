Gems_Model_Translator_RespondentTranslator
===============

Make sure a \Gems_Form is used for validation




* Class name: Gems_Model_Translator_RespondentTranslator
* Namespace: 
* Parent class: [Gems_Model_Translator_StraightTranslator](Gems_Model_Translator_StraightTranslator.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $saveTask

    protected string $saveTask = 'Import_SaveRespondentTask'

The task used for import



* Visibility: **protected**


### $orgIdField

    protected string $orgIdField = 'gr2o_id_organization'

The name of the field to store the organization id in



* Visibility: **protected**


### $orgTranslations

    protected array $orgTranslations

Extra values the origanization id field accepts



* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Model_Translator_StraightTranslator::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Model_Translator_StraightTranslator](Gems_Model_Translator_StraightTranslator.md)




### getFieldsTranslations

    array Gems_Model_Translator_RespondentTranslator::getFieldsTranslations()

Get information on the field translations



* Visibility: **public**




### startImport

    \MUtil_Model_ModelTranslatorAbstract Gems_Model_Translator_RespondentTranslator::startImport()

Prepare for the import.



* Visibility: **public**




### translateRowValues

    mixed Gems_Model_Translator_StraightTranslator::translateRowValues(mixed $row, scalar $key)

Perform any translations necessary for the code to work



* Visibility: **public**
* This method is defined by [Gems_Model_Translator_StraightTranslator](Gems_Model_Translator_StraightTranslator.md)


#### Arguments
* $row **mixed** - &lt;p&gt;array or \Traversable row&lt;/p&gt;
* $key **scalar**



### _createTargetForm

    \MUtil_Form Gems_Model_Translator_StraightTranslator::_createTargetForm()

Create an empty form for filtering and validation



* Visibility: **protected**
* This method is defined by [Gems_Model_Translator_StraightTranslator](Gems_Model_Translator_StraightTranslator.md)




### afterRegistry

    void Gems_Model_Translator_StraightTranslator::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Model_Translator_StraightTranslator](Gems_Model_Translator_StraightTranslator.md)



