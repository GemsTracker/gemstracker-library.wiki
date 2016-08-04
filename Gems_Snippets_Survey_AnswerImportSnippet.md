Gems_Snippets_Survey_AnswerImportSnippet
===============






* Class name: Gems_Snippets_Survey_AnswerImportSnippet
* Namespace: 
* Parent class: [Gems\Snippets\ModelImportSnippet](Gems-Snippets-ModelImportSnippet.md)





Properties
----------


### $_survey

    protected \Gems_Tracker_Survey $_survey





* Visibility: **protected**


### $importLoader

    protected \Gems_Import_ImportLoader $importLoader





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**


Methods
-------


### addNextButton

    mixed Gems_Snippets_Survey_AnswerImportSnippet::addNextButton()

Add the next button



* Visibility: **protected**




### addStep1

    mixed Gems_Snippets_Survey_AnswerImportSnippet::addStep1(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### createModel

    void Gems_Snippets_Survey_AnswerImportSnippet::createModel()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **protected**




### getFormFor

    \Zend_Form Gems_Snippets_Survey_AnswerImportSnippet::getFormFor(integer $step)

Creates from the model a \Zend_Form using createForm and adds elements
using addFormElements().



* Visibility: **protected**


#### Arguments
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### getImportTranslator

    \MUtil_Model_ModelTranslatorInterface Gems_Snippets_Survey_AnswerImportSnippet::getImportTranslator()

Try to get the current translator



* Visibility: **protected**




### loadFormData

    mixed Gems_Snippets_Survey_AnswerImportSnippet::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**




### afterImport

    string Gems\Snippets\ModelImportSnippet::afterImport(\MUtil_Task_TaskBatch $batch, \MUtil_Form_Element_Html $element)

Hook for after save



* Visibility: **public**
* This method is defined by [Gems\Snippets\ModelImportSnippet](Gems-Snippets-ModelImportSnippet.md)


#### Arguments
* $batch **MUtil_Task_TaskBatch** - &lt;p&gt;that was just executed&lt;/p&gt;
* $element **MUtil_Form_Element_Html** - &lt;p&gt;Tetx element for display of messages&lt;/p&gt;


