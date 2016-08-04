Gems_Default_TrackMaintenanceAction
===============

Class contains Gems specific adaptations to parent class.




* Class name: Gems_Default_TrackMaintenanceAction
* Namespace: 
* Parent class: [Gems_Default_TrackMaintenanceWithEngineActionAbstract](Gems_Default_TrackMaintenanceWithEngineActionAbstract.md)





Properties
----------


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $autofilterParameters

    protected array $autofilterParameters = array('extraSort' => array('gtr_track_name' => SORT_ASC), 'trackEngine' => null, 'trackId' => null)

The parameters used for the autofilter action.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $cacheTags

    public array $cacheTags = array('track', 'tracks')

Variable to set tags for cache cleanup after changes



* Visibility: **public**


### $createParameters

    protected array $createParameters = array('trackEngine' => null)

The parameters used for the edit actions, overrules any values in
$this->createEditParameters.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $currentUser

    public \Gems_User_User $currentUser





* Visibility: **public**


### $exportParameters

    protected array $exportParameters = array()

The parameters used for the export action

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $exportSnippets

    protected mixed $exportSnippets = 'Tracker\Export\ExportTrackSnippetGeneric'

The snippets used for the export action



* Visibility: **protected**


### $importParameters

    protected array $importParameters = array('trackEngine' => null, 'trackId' => null)

The parameters used for the import action

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $importSnippets

    protected mixed $importSnippets = 'Tracker\\Import\\ImportTrackSnippetGeneric'

The snippets used for the import action



* Visibility: **protected**


### $indexStartSnippets

    protected mixed $indexStartSnippets = array('Generic\\ContentTitleSnippet', 'AutosearchFormSnippet')

The snippets used for the index action, before those in autofilter



* Visibility: **protected**


### $showSnippets

    protected mixed $showSnippets = array('Generic\\ContentTitleSnippet', 'ModelItemTableSnippetGeneric')

The snippets used for the show action



* Visibility: **protected**


### $summarizedActions

    public array $summarizedActions = array('index', 'autofilter', 'check-all', 'recalc-all-fields')

Array of the actions that use a summarized version of the model.

This determines the value of $detailed in createAction(). As it is usually
less of a problem to use a $detailed model with an action that should use
a summarized model and I guess there will usually be more detailed actions
than summarized ones it seems less work to specify these.

* Visibility: **public**


### $defaultParameters

    protected array $defaultParameters = array('trackEngine' => 'getTrackEngine', 'trackId' => '_getIdParam')

Model level parameters used for all actions, overruled by any values set in any other
parameters array except the private $_defaultParamters values in this module.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine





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


### $indexStopSnippets

    protected mixed $indexStopSnippets = 'Generic\\CurrentSiblingsButtonRowSnippet'

The snippets used for the index action, after those in autofilter



* Visibility: **protected**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### copyAction

    mixed Gems_Default_TrackMaintenanceAction::copyAction()

Action for making a copy of a track



* Visibility: **public**




### checkAllAction

    mixed Gems_Default_TrackMaintenanceAction::checkAllAction()

Action for checking all assigned rounds using a batch



* Visibility: **public**




### checkTrackAction

    mixed Gems_Default_TrackMaintenanceAction::checkTrackAction()

Action for checking all assigned rounds for a single track using a batch



* Visibility: **public**




### createAction

    mixed Gems_Controller_ModelSnippetActionAbstract::createAction()

Action for showing a create new item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### createModel

    \Gems_Model_TrackModel Gems_Default_TrackMaintenanceAction::createModel(boolean $detailed, string $action)

Creates a model for getModel(). Called only for each new $action.

The parameters allow you to easily adapt the model to the current action. The $detailed
parameter was added, because the most common use of action is a split between detailed
and summarized actions.

* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;True when the current action is not in $summarizedActions.&lt;/p&gt;
* $action **string** - &lt;p&gt;The current action.&lt;/p&gt;



### editAction

    mixed Gems_Controller_ModelSnippetActionAbstract::editAction()

Action for showing a edit item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### exportAction

    mixed Gems_Controller_ModelSnippetActionAbstract::exportAction()

Export model data



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getSearchFilter

    array Gems_Default_TrackMaintenanceAction::getSearchFilter(boolean $useRequest)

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



### recalcAllFieldsAction

    mixed Gems_Default_TrackMaintenanceAction::recalcAllFieldsAction()

Action for checking all assigned rounds using a batch



* Visibility: **public**




### recalcFieldsAction

    mixed Gems_Default_TrackMaintenanceAction::recalcFieldsAction()

Action for checking all assigned rounds for a single track using a batch



* Visibility: **public**




### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Default_TrackMaintenanceWithEngineActionAbstract::getTrackEngine()





* Visibility: **protected**
* This method is defined by [Gems_Default_TrackMaintenanceWithEngineActionAbstract](Gems_Default_TrackMaintenanceWithEngineActionAbstract.md)




### autofilterAction

    mixed Gems_Controller_ModelSnippetActionAbstract::autofilterAction($resetMvc)

The automatically filtered result



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $resetMvc **mixed** - &lt;p&gt;When true only the filtered resulsts&lt;/p&gt;



### deactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deactivateAction()

Action for showing a deactivate item page with extra titles



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### deleteAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deleteAction()

Action for showing a delete item page with extra titles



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




### getIndexTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getIndexTitle()

Helper function to get the title for the index action.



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




### indexAction

    mixed Gems_Controller_ModelSnippetActionAbstract::indexAction()

Action for showing a browse page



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



