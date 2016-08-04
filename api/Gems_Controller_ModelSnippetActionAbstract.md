Gems_Controller_ModelSnippetActionAbstract
===============

Class contains Gems specific adaptations to parent class.




* Class name: Gems_Controller_ModelSnippetActionAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Controller_ModelSnippetActionAbstract





Properties
----------


### $_autofilterExtraParameters

    private array $_autofilterExtraParameters = array('browse' => true, 'containingId' => 'autofilter_target', 'keyboard' => true, 'onEmpty' => 'getOnEmptyText', 'sortParamAsc' => 'asrt', 'sortParamDesc' => 'dsrt')

Gems only parameters used for the autofilter action. Can be overruled
by setting $this->autofilterParameters



* Visibility: **private**


### $_createExtraParameters

    private array $_createExtraParameters = array('formTitle' => 'getCreateTitle', 'topicCallable' => 'getTopicCallable')

Gems only parameters used for the create action. Can be overruled
by setting $this->createParameters or $this->createEditParameters



* Visibility: **private**


### $_deactivateExtraParameters

    private array $_deactivateExtraParameters = array('confirmQuestion' => 'getDeactivateQuestion', 'displayTitle' => 'getDeactivateTitle', 'formTitle' => 'getDeactivateTitle', 'topicCallable' => 'getTopicCallable')

Gems only parameters used for the deactivate action. Can be overruled
by setting $this->deactivateParameters



* Visibility: **private**


### $_deleteExtraParameters

    private array $_deleteExtraParameters = array('deleteQuestion' => 'getDeleteQuestion', 'displayTitle' => 'getDeleteTitle', 'formTitle' => 'getDeleteTitle', 'topicCallable' => 'getTopicCallable')

Gems only parameters used for the delete action. Can be overruled
by setting $this->deleteParameters



* Visibility: **private**


### $_editExtraParameters

    private array $_editExtraParameters = array('formTitle' => 'getEditTitle', 'topicCallable' => 'getTopicCallable')

Gems only parameters used for the edit action. Can be overruled
by setting $this->editParameters or $this->createEditParameters



* Visibility: **private**


### $_importExtraParameters

    private array $_importExtraParameters = array('formatBoxClass' => 'browser table', 'importer' => 'getImporter', 'tempDirectory' => 'getImportTempDirectory', 'topicCallable' => 'getTopic')

Gems only parameters used for the import action. Can be overruled
by setting $this->inmportParameters



* Visibility: **private**


### $_reactivateExtraParameters

    private array $_reactivateExtraParameters = array('confirmQuestion' => 'getReactivateQuestion', 'displayTitle' => 'getReactivateTitle', 'formTitle' => 'getReactivateTitle', 'topicCallable' => 'getTopicCallable')

Gems only parameters used for the deactivate action. Can be overruled
by setting $this->deactivateParameters



* Visibility: **private**


### $autofilterSnippets

    protected mixed $autofilterSnippets = 'ModelTableSnippetGeneric'

The snippets used for the autofilter action.



* Visibility: **protected**


### $createEditSnippets

    protected mixed $createEditSnippets = 'ModelFormSnippetGeneric'

The snippets used for the create and edit actions.



* Visibility: **protected**


### $deleteSnippets

    protected mixed $deleteSnippets = 'ModelItemYesNoDeleteSnippetGeneric'

The snippets used for the delete action.



* Visibility: **protected**


### $escort

    public \GemsEscort $escort





* Visibility: **public**


### $exportFormSnippets

    protected mixed $exportFormSnippets = 'Export\\ExportFormSnippet'





* Visibility: **protected**


### $formatExcelData

    public boolean $formatExcelData = true

Should Excel output contain formatted data (date fields, select lists)



* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $indexStartSnippets

    protected mixed $indexStartSnippets = array('Generic\\ContentTitleSnippet', 'AutosearchFormSnippet')

The snippets used for the index action, before those in autofilter



* Visibility: **protected**


### $indexStopSnippets

    protected mixed $indexStopSnippets = 'Generic\\CurrentSiblingsButtonRowSnippet'

The snippets used for the index action, after those in autofilter



* Visibility: **protected**


### $showSnippets

    protected mixed $showSnippets = array('Generic\\ContentTitleSnippet', 'ModelItemTableSnippetGeneric')

The snippets used for the show action



* Visibility: **protected**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### autofilterAction

    mixed Gems_Controller_ModelSnippetActionAbstract::autofilterAction($resetMvc)

The automatically filtered result



* Visibility: **public**


#### Arguments
* $resetMvc **mixed** - &lt;p&gt;When true only the filtered resulsts&lt;/p&gt;



### createAction

    mixed Gems_Controller_ModelSnippetActionAbstract::createAction()

Action for showing a create new item page with extra title



* Visibility: **public**




### deactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deactivateAction()

Action for showing a deactivate item page with extra titles



* Visibility: **public**




### deleteAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deleteAction()

Action for showing a delete item page with extra titles



* Visibility: **public**




### editAction

    mixed Gems_Controller_ModelSnippetActionAbstract::editAction()

Action for showing a edit item page with extra title



* Visibility: **public**




### excelAction

    mixed Gems_Controller_ModelSnippetActionAbstract::excelAction()

Outputs the model to excel, applying all filters and searches needed

When you want to change the output, there are two places to check:

1. $this->addExcelColumns($model), where the model can be changed to have labels for columns you
need exported

2. $this->getExcelData($data, $model) where the supplied data and model are merged to get output
(by default all fields from the model that have a label)

* Visibility: **public**




### exportAction

    mixed Gems_Controller_ModelSnippetActionAbstract::exportAction()

Export model data



* Visibility: **public**




### firstAllowedMenuItem

    \Gems_Menu_SubMenuItem Gems_Controller_ModelSnippetActionAbstract::firstAllowedMenuItem(string $action, string $action2)

Finds the first item with one of the actions specified as parameter and using the current controller



* Visibility: **protected**


#### Arguments
* $action **string**
* $action2 **string**



### getCreateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getCreateTitle()

Helper function to get the title for the create action.



* Visibility: **public**




### getDefaultImportTranslator

    string Gems_Controller_ModelSnippetActionAbstract::getDefaultImportTranslator()

Name of the default import translator



* Visibility: **public**




### getDeactivateQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeactivateQuestion()

Helper function to get the question for the deactivate action.



* Visibility: **public**




### getDeactivateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeactivateTitle()

Helper function to get the title for the deactivate action.



* Visibility: **public**




### getDeleteQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeleteQuestion()

Helper function to get the question for the delete action.



* Visibility: **public**




### getDeleteTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeleteTitle()

Helper function to get the title for the delete action.



* Visibility: **public**




### getEditTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getEditTitle()

Helper function to get the title for the edit action.



* Visibility: **public**




### getExcelData

    array Gems_Controller_ModelSnippetActionAbstract::getExcelData(array $data, \MUtil_Model_ModelAbstract $model)

Returns an array with all columns from the model that have a label



* Visibility: **protected**


#### Arguments
* $data **array**
* $model **MUtil_Model_ModelAbstract**



### getExportModel

     Gems_Controller_ModelSnippetActionAbstract::getExportModel()

Get the model for export and have the option to change it before using for export



* Visibility: **protected**




### getImporter

    \MUtil_Model_Importer Gems_Controller_ModelSnippetActionAbstract::getImporter()

Get an Importer object for this actions



* Visibility: **public**




### getImportTempDirectory

    string Gems_Controller_ModelSnippetActionAbstract::getImportTempDirectory()

The directory to use for temporary storage



* Visibility: **public**




### getImportTranslators

    array Gems_Controller_ModelSnippetActionAbstract::getImportTranslators()

Get the possible translators for the import snippet.



* Visibility: **public**




### getIndexTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getIndexTitle()

Helper function to get the title for the index action.



* Visibility: **public**




### getInstanceId

    mixed Gems_Controller_ModelSnippetActionAbstract::getInstanceId()

Return the current request ID, if any.

Overrule this function if the last item in the page title
should be something other than te value of
\MUtil_Model::REQUEST_ID.

* Visibility: **public**




### getOnEmptyText

    string Gems_Controller_ModelSnippetActionAbstract::getOnEmptyText()

Returns the on empty texts for the autofilter snippets



* Visibility: **public**




### getReactivateQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getReactivateQuestion()

Helper function to get the question for the reactivate action.



* Visibility: **public**




### getReactivateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getReactivateTitle()

Helper function to get the title for the reactivate action.



* Visibility: **public**




### getShowTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getShowTitle()

Helper function to get the title for the show action.



* Visibility: **public**




### getTitle

    string Gems_Controller_ModelSnippetActionAbstract::getTitle(string $separator)

Returns the current html/head/title for this page.

If the title is an array the seperator concatenates the parts.

* Visibility: **public**


#### Arguments
* $separator **string**



### getTopic

    \$string Gems_Controller_ModelSnippetActionAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**


#### Arguments
* $count **integer**



### getTopicCallable

    callable Gems_Controller_ModelSnippetActionAbstract::getTopicCallable()

Get a callable for the gettopic function



* Visibility: **public**




### importAction

    mixed Gems_Controller_ModelSnippetActionAbstract::importAction()

Generic model based import action



* Visibility: **public**




### indexAction

    mixed Gems_Controller_ModelSnippetActionAbstract::indexAction()

Action for showing a browse page



* Visibility: **public**




### initHtml

    void Gems_Controller_ModelSnippetActionAbstract::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Controller_ModelSnippetActionAbstract::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**




### reactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::reactivateAction()

Action for showing a reactivate item page with extra titles



* Visibility: **public**




### showAction

    mixed Gems_Controller_ModelSnippetActionAbstract::showAction()

Action for showing an item page with title



* Visibility: **public**



