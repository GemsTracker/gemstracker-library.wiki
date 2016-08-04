Gems_Default_RespondentNewAction
===============

Class contains Gems specific adaptations to parent class.




* Class name: Gems_Default_RespondentNewAction
* Namespace: 
* This is an **abstract** class
* Parent class: [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)





Properties
----------


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $autofilterParameters

    protected mixed $autofilterParameters = array('columns' => 'getBrowseColumns', 'extraSort' => array('gr2o_opened' => SORT_DESC), 'respondent' => null)

The snippets used for the autofilter action.



* Visibility: **protected**


### $autofilterSnippets

    protected mixed $autofilterSnippets = 'ModelTableSnippetGeneric'

The snippets used for the autofilter action.



* Visibility: **protected**


### $createEditParameters

    protected array $createEditParameters = array('resetRoute' => true, 'useTabbedForm' => true)

The parameters used for the create and edit actions.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $createEditSnippets

    protected mixed $createEditSnippets = 'ModelFormSnippetGeneric'

The snippets used for the create and edit actions.



* Visibility: **protected**


### $currentOrganization

    public \Gems_User_Organization $currentOrganization





* Visibility: **public**


### $currentUser

    public \Gems_User_User $currentUser





* Visibility: **public**


### $defaultSearchData

    protected \array() $defaultSearchData = array('grc_success' => 1)

The default search data to use.



* Visibility: **protected**


### $deleteParameters

    protected array $deleteParameters = array('baseUrl' => 'getItemUrlArray', 'forOtherOrgs' => 'getOtherOrgs', 'onclick' => 'getEditLink', 'showButtons' => false)

The parameters used for the delete action.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $deleteSnippets

    protected mixed $deleteSnippets = 'ModelItemYesNoDeleteSnippetGeneric'

The snippets used for the delete action.



* Visibility: **protected**


### $exportSnippets

    public mixed $exportSnippets = array('Respondent\\RespondentDetailsSnippet')

The snippets used for the export action.



* Visibility: **public**


### $indexStartSnippets

    protected mixed $indexStartSnippets = array('Generic\\ContentTitleSnippet', 'AutosearchFormSnippet')

The snippets used for the index action, before those in autofilter



* Visibility: **protected**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $showParameters

    protected array $showParameters = array('baseUrl' => 'getItemUrlArray', 'forOtherOrgs' => 'getOtherOrgs', 'onclick' => 'getEditLink', '-run-once' => 'openedRespondent')

The parameters used for the show action

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $showSnippets

    protected mixed $showSnippets = array('Generic\\ContentTitleSnippet', 'ModelItemTableSnippetGeneric')

The snippets used for the show action



* Visibility: **protected**


### $_respondent

    private \Gems_Tracker_Respondent $_respondent





* Visibility: **private**


### $defaultParameters

    protected array $defaultParameters = array('multiTracks' => 'isMultiTracks', 'respondent' => 'getRespondent')

Model level parameters used for all actions, overruled by any values set in any other
parameters array except the private $_defaultParamters values in this module.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $importParameters

    protected array $importParameters = array('respondent' => null)

The parameters used for the import action

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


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


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $indexStopSnippets

    protected mixed $indexStopSnippets = 'Generic\\CurrentSiblingsButtonRowSnippet'

The snippets used for the index action, after those in autofilter



* Visibility: **protected**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### createModel

    \MUtil_Model_ModelAbstract Gems_Default_RespondentNewAction::createModel(boolean $detailed, string $action)

Creates a model for getModel(). Called only for each new $action.

The parameters allow you to easily adapt the model to the current action. The $detailed
parameter was added, because the most common use of action is a split between detailed
and summarized actions.

* Visibility: **protected**


#### Arguments
* $detailed **boolean** - &lt;p&gt;True when the current action is not in $summarizedActions.&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action.&lt;/p&gt;



### deleteAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deleteAction()

Action for showing a delete item page with extra titles



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### exportArchiveAction

    mixed Gems_Default_RespondentNewAction::exportArchiveAction()

Action for dossier export



* Visibility: **public**




### getEditLink

    \MUtil_Html_HrefArrayAttribute Gems_Default_RespondentNewAction::getEditLink()

Get the link to edit respondent



* Visibility: **public**




### getIndexTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getIndexTitle()

Helper function to get the title for the index action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getItemUrlArray

    array Gems_Default_RespondentNewAction::getItemUrlArray()

Return the array with items that should be used to find this item



* Visibility: **public**




### getOtherOrgs

    boolean|array Gems_Default_RespondentNewAction::getOtherOrgs()

The organisations whose tokens are shown.

When true: show tokens for all organisations, false: only current organisation, array => those organisations

* Visibility: **public**




### getRespondentData

    array Gems_Default_RespondentNewAction::getRespondentData()

Retrieve the respondent data in advance
(So we don't need to repeat that for every snippet.)



* Visibility: **public**




### getRespondentId

    integer Gems_Default_RespondentChildActionAbstract::getRespondentId()

Retrieve the respondent id
(So we don't need to repeat that for every snippet.)



* Visibility: **public**
* This method is defined by [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)




### getSearchData

    array Gems_Default_RespondentNewAction::getSearchData(boolean $useRequest)

Get the data to use for searching: the values passed in the request + any defaults
used in the search form (or any other search request mechanism).

It does not return the actual filter used in the query.

* Visibility: **public**


#### Arguments
* $useRequest **boolean** - &lt;p&gt;Use the request as source (when false, the session is used)&lt;/p&gt;



### getSearchDefaults

    array Gems_Default_RespondentNewAction::getSearchDefaults()

Function to allow the creation of search defaults in code



* Visibility: **public**




### getSearchFilter

    array Gems_Default_RespondentNewAction::getSearchFilter(boolean $useRequest)

Get the filter to use with the model for searching including model sorts, etc.

.

* Visibility: **public**


#### Arguments
* $useRequest **boolean** - &lt;p&gt;Use the request as source (when false, the session is used)&lt;/p&gt;



### getTopic

    \$string Gems_Controller_ModelSnippetActionAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $count **integer**



### indexAction

    mixed Gems_Controller_ModelSnippetActionAbstract::indexAction()

Action for showing a browse page



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### init

    void Gems_Default_RespondentNewAction::init()

Initialize translate and html objects

Called from \__construct() as final step of object instantiation.

* Visibility: **public**




### openedRespondent

    \Gems_Default_RespondentNewAction Gems_Default_RespondentNewAction::openedRespondent()





* Visibility: **protected**




### undeleteAction

    mixed Gems_Default_RespondentNewAction::undeleteAction()

Action for showing a delete item page



* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Default_RespondentChildActionAbstract::getRespondent()

Get the respondent object



* Visibility: **protected**
* This method is defined by [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)




### isMultiTracks

    boolean Gems_Default_RespondentChildActionAbstract::isMultiTracks()





* Visibility: **protected**
* This method is defined by [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)




### autofilterAction

    mixed Gems_Controller_ModelSnippetActionAbstract::autofilterAction($resetMvc)

The automatically filtered result



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $resetMvc **mixed** - &lt;p&gt;When true only the filtered resulsts&lt;/p&gt;



### createAction

    mixed Gems_Controller_ModelSnippetActionAbstract::createAction()

Action for showing a create new item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### deactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deactivateAction()

Action for showing a deactivate item page with extra titles



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### editAction

    mixed Gems_Controller_ModelSnippetActionAbstract::editAction()

Action for showing a edit item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### excelAction

    mixed Gems_Controller_ModelSnippetActionAbstract::excelAction()

Outputs the model to excel, applying all filters and searches needed

When you want to change the output, there are two places to check:

1. $this->addExcelColumns($model), where the model can be changed to have labels for columns you
need exported

2. $this->getExcelData($data, $model) where the supplied data and model are merged to get output
(by default all fields from the model that have a label)

* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### exportAction

    mixed Gems_Controller_ModelSnippetActionAbstract::exportAction()

Export model data



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### firstAllowedMenuItem

    \Gems_Menu_SubMenuItem Gems_Controller_ModelSnippetActionAbstract::firstAllowedMenuItem(string $action, string $action2)

Finds the first item with one of the actions specified as parameter and using the current controller



* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $action **string**
* $action2 **string**



### getCreateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getCreateTitle()

Helper function to get the title for the create action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getDefaultImportTranslator

    string Gems_Controller_ModelSnippetActionAbstract::getDefaultImportTranslator()

Name of the default import translator



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getDeactivateQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeactivateQuestion()

Helper function to get the question for the deactivate action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getDeactivateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeactivateTitle()

Helper function to get the title for the deactivate action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getDeleteQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeleteQuestion()

Helper function to get the question for the delete action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getDeleteTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getDeleteTitle()

Helper function to get the title for the delete action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getEditTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getEditTitle()

Helper function to get the title for the edit action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getExcelData

    array Gems_Controller_ModelSnippetActionAbstract::getExcelData(array $data, \MUtil_Model_ModelAbstract $model)

Returns an array with all columns from the model that have a label



* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $data **array**
* $model **MUtil_Model_ModelAbstract**



### getExportModel

     Gems_Controller_ModelSnippetActionAbstract::getExportModel()

Get the model for export and have the option to change it before using for export



* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getImporter

    \MUtil_Model_Importer Gems_Controller_ModelSnippetActionAbstract::getImporter()

Get an Importer object for this actions



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getImportTempDirectory

    string Gems_Controller_ModelSnippetActionAbstract::getImportTempDirectory()

The directory to use for temporary storage



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getImportTranslators

    array Gems_Controller_ModelSnippetActionAbstract::getImportTranslators()

Get the possible translators for the import snippet.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getInstanceId

    mixed Gems_Controller_ModelSnippetActionAbstract::getInstanceId()

Return the current request ID, if any.

Overrule this function if the last item in the page title
should be something other than te value of
\MUtil_Model::REQUEST_ID.

* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getOnEmptyText

    string Gems_Controller_ModelSnippetActionAbstract::getOnEmptyText()

Returns the on empty texts for the autofilter snippets



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getReactivateQuestion

    \$string Gems_Controller_ModelSnippetActionAbstract::getReactivateQuestion()

Helper function to get the question for the reactivate action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getReactivateTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getReactivateTitle()

Helper function to get the title for the reactivate action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getShowTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getShowTitle()

Helper function to get the title for the show action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getTitle

    string Gems_Controller_ModelSnippetActionAbstract::getTitle(string $separator)

Returns the current html/head/title for this page.

If the title is an array the seperator concatenates the parts.

* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $separator **string**



### getTopicCallable

    callable Gems_Controller_ModelSnippetActionAbstract::getTopicCallable()

Get a callable for the gettopic function



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### importAction

    mixed Gems_Controller_ModelSnippetActionAbstract::importAction()

Generic model based import action



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### initHtml

    void Gems_Controller_ModelSnippetActionAbstract::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Controller_ModelSnippetActionAbstract::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### reactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::reactivateAction()

Action for showing a reactivate item page with extra titles



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### showAction

    mixed Gems_Controller_ModelSnippetActionAbstract::showAction()

Action for showing an item page with title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)



