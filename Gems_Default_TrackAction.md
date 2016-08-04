Gems_Default_TrackAction
===============

Controller for editing respondent tracks, including their tokens




* Class name: Gems_Default_TrackAction
* Namespace: 
* Parent class: [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)





Properties
----------


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $answerExportParameters

    protected array $answerExportParameters = array('formTitle' => 'getTokenTitle', 'hideGroup' => true)

The parameters used for the answer export action.



* Visibility: **protected**


### $answerExportSnippets

    protected mixed $answerExportSnippets = array('Export\\RespondentExportSnippet')

This snippets for answer export



* Visibility: **protected**


### $answerParameters

    protected mixed $answerParameters = array()

The parameters used for the answers action.

Currently filled from $defaultTokenParameters

* Visibility: **protected**


### $autofilterParameters

    protected array $autofilterParameters = array('extraFilter' => 'getRespondentFilter', 'menuEditActions' => array('edit-track'), 'menuShowActions' => array('show-track'))

The parameters used for the autofilter action.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $autofilterSnippets

    protected mixed $autofilterSnippets = 'ModelTableSnippetGeneric'

The snippets used for the autofilter action.



* Visibility: **protected**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $createParameters

    protected array $createParameters = array('createData' => true, 'formTitle' => 'getCreateTrackTitle', 'multiTracks' => 'isMultiTracks', 'trackEngine' => 'getTrackEngine')

The parameters used for the edit actions, overrules any values in
$this->createEditParameters.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $createSnippets

    protected mixed $createSnippets = array('Tracker\\TrackUsageOverviewSnippet', 'Tracker\\TrackUsageTextDetailsSnippet', 'Tracker\\EditTrackSnippet', 'Tracker\\TrackSurveyOverviewSnippet')

This action uses a different snippet order during create



* Visibility: **protected**


### $currentUser

    public \Gems_User_User $currentUser





* Visibility: **public**


### $defaultTokenParameters

    protected array $defaultTokenParameters = array('model' => null, 'respondent' => null, 'token' => 'getToken', 'tokenId' => 'getTokenId')

The default parameters used for any token action like answers or sho0w

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $deleteParameters

    protected array $deleteParameters = array('formTitle' => null, 'topicCallable' => 'getTokenTopicCallable')

The parameters used for the delete action.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $deleteTrackParameters

    protected array $deleteTrackParameters = array('formTitle' => null, 'multiTracks' => 'isMultiTracks', 'respondentTrack' => 'getRespondentTrack', 'respondentTrackId' => 'getRespondentTrackId', 'topicCallable' => 'getTopicCallable', 'trackEngine' => 'getTrackEngine', 'trackId' => 'getTrackId')

The parameters used for the edit track action.



* Visibility: **protected**


### $deleteTrackSnippets

    protected mixed $deleteTrackSnippets = array('Tracker\\DeleteTrackSnippet', 'Tracker\\TrackTokenOverviewSnippet', 'Tracker\\TrackUsageOverviewSnippet')

Snippets for deleting tracks



* Visibility: **protected**


### $editTrackParameters

    protected array $editTrackParameters = array('createData' => false, 'formTitle' => 'getTrackTitle', 'multiTracks' => 'isMultiTracks', 'respondentTrack' => 'getRespondentTrack', 'respondentTrackId' => 'getRespondentTrackId', 'trackEngine' => 'getTrackEngine', 'trackId' => 'getTrackId')

The parameters used for the edit track action.



* Visibility: **protected**


### $editTrackSnippets

    protected mixed $editTrackSnippets = array('Tracker\\EditTrackSnippet', 'Tracker\\TrackUsageTextDetailsSnippet', 'Tracker\\TrackTokenOverviewSnippet', 'Tracker\\TrackUsageOverviewSnippet')

Snippets for editing tracks



* Visibility: **protected**


### $emailParameters

    protected mixed $emailParameters = array('formTitle' => 'getEmailTokenTitle', 'identifier' => '_getIdParam', 'mailTarget' => 'token', 'routeAction' => 'show', 'templateOnly' => 'isTemplateOnly', 'view' => 'getView')

The parameters used for the email action.

Currently mostly filled from $defaultTokenParameters

* Visibility: **protected**


### $emailSnippets

    protected mixed $emailSnippets = array('Mail_TokenMailFormSnippet')

Snippets used for emailing



* Visibility: **protected**


### $exportTrackParameters

    protected array $exportTrackParameters = array('formTitle' => 'getTrackTitle', 'respondentTrack' => 'getRespondentTrack')

The parameters used for the export track action.



* Visibility: **protected**


### $exportTrackSnippets

    protected mixed $exportTrackSnippets = array('Export\\RespondentExportSnippet')

This snippets for track export



* Visibility: **protected**


### $insertParameters

    protected array $insertParameters = array('createData' => true, 'formTitle' => 'getInsertInTrackTitle', 'model' => null, 'surveyId' => 'getSurveyId')

The parameters used for the insert action.



* Visibility: **protected**


### $insertSnippets

    protected mixed $insertSnippets = array('Tracker\\InsertSurveySnippet')

Snippets used for inserting a survey



* Visibility: **protected**


### $questionsParameters

    protected mixed $questionsParameters = array('surveyId' => 'getSurveyId')

The parameters used for the questions action.

Currently mostly filled from $defaultTokenParameters

* Visibility: **protected**


### $questionsSnippets

    protected mixed $questionsSnippets = array('Survey\\SurveyQuestionsSnippet', 'Tracker\\Buttons\\TokenActionButtonRow')

Snippets used for showing survey questions



* Visibility: **protected**


### $showTrackParameters

    protected array $showTrackParameters = array('contentTitle' => 'getTrackTitle', 'multiTracks' => 'isMultiTracks', 'respondentTrack' => 'getRespondentTrack', 'respondentTrackId' => 'getRespondentTrackId', 'displayMenu' => false, 'trackEngine' => 'getTrackEngine', 'trackId' => 'getTrackId')

The parameters used for the edit track action.



* Visibility: **protected**


### $showTrackSnippets

    protected mixed $showTrackSnippets = array('Generic\\ContentTitleSnippet', 'Tracker\\SingleSurveyAvailableTracksSnippet', 'ModelItemTableSnippetGeneric', 'Tracker\\Buttons\\TrackActionButtonRow', 'Tracker\\TrackUsageTextDetailsSnippet', 'Tracker\\TrackTokenOverviewSnippet', 'Tracker\\TrackUsageOverviewSnippet')

This action uses a different snippet order during create



* Visibility: **protected**


### $summarizedActions

    public array $summarizedActions = array('index', 'autofilter', 'create', 'view', 'view-survey')

Array of the actions that use a summarized version of the model.

This determines the value of $detailed in createAction(). As it is usually
less of a problem to use a $detailed model with an action that should use
a summarized model and I guess there will usually be more detailed actions
than summarized ones it seems less work to specify these.

* Visibility: **public**


### $tokenReturnActions

    protected array $tokenReturnActions = array('index', 'show', 'show-track')

The actions that should result in the survey return being set.



* Visibility: **protected**


### $viewParameters

    protected array $viewParameters = array('contentTitle' => 'getViewTrackTitle', 'multiTracks' => 'isMultiTracks', 'trackEngine' => 'getTrackEngine', 'trackId' => 'getTrackId')

The parameters used for the edit actions, overrules any values in
$this->createEditParameters.

When the value is a function name of that object, then that functions is executed
with the array key as single parameter and the return value is set as the used value
- unless the key is an integer in which case the code is executed but the return value
is not stored.

* Visibility: **protected**


### $viewSnippets

    protected mixed $viewSnippets = array('Tracker\\TrackUsageTextDetailsSnippet', 'Generic\\ContentTitleSnippet', 'Tracker\\TrackUsageOverviewSnippet', 'Tracker\\Buttons\\TrackActionButtonRow', 'Tracker\\TrackSurveyOverviewSnippet')

This action uses a different snippet order during create



* Visibility: **protected**


### $viewSurveyParameters

    protected mixed $viewSurveyParameters = array('surveyId' => 'getSurveyId')

The parameters used for the viewSurveys action.



* Visibility: **protected**


### $viewSurveySnippets

    protected mixed $viewSurveySnippets = array('Survey\\SurveyQuestionsSnippet')

Snippets used for showing survey questions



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


### $indexStartSnippets

    protected mixed $indexStartSnippets = array('Generic\\ContentTitleSnippet', 'AutosearchFormSnippet')

The snippets used for the index action, before those in autofilter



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


### $showSnippets

    protected mixed $showSnippets = array('Generic\\ContentTitleSnippet', 'ModelItemTableSnippetGeneric')

The snippets used for the show action



* Visibility: **protected**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### answerAction

    mixed Gems_Default_TrackAction::answerAction()

Pops the answers to a survey in a separate window



* Visibility: **public**




### answerExportAction

    mixed Gems_Default_TrackAction::answerExportAction()

Export a single token



* Visibility: **public**




### checkAllAnswersAction

    mixed Gems_Default_TrackAction::checkAllAnswersAction()

Check the tokens for a single respondent



* Visibility: **public**




### checkAllTracksAction

    mixed Gems_Default_TrackAction::checkAllTracksAction()

Action for checking all assigned rounds for this respondent using a batch



* Visibility: **public**




### checkTokenAnswersAction

    mixed Gems_Default_TrackAction::checkTokenAnswersAction()

Check the tokens for a single token



* Visibility: **public**




### checkTrackAction

    mixed Gems_Default_TrackAction::checkTrackAction()

Action for checking all assigned rounds for a single respondent track using a batch



* Visibility: **public**




### checkTrackAnswersAction

    mixed Gems_Default_TrackAction::checkTrackAnswersAction()

Check the tokens for a single track



* Visibility: **public**




### createAction

    mixed Gems_Controller_ModelSnippetActionAbstract::createAction()

Action for showing a create new item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### createModel

    \MUtil_Model_ModelAbstract Gems_Default_TrackAction::createModel(boolean $detailed, string $action)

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




### deleteTrackAction

    mixed Gems_Default_TrackAction::deleteTrackAction()

Delete a track



* Visibility: **public**




### editAction

    mixed Gems_Controller_ModelSnippetActionAbstract::editAction()

Action for showing a edit item page with extra title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### editTrackAction

    mixed Gems_Default_TrackAction::editTrackAction()

Edit the respondent track data



* Visibility: **public**




### emailAction

    mixed Gems_Default_TrackAction::emailAction()

Email the user



* Visibility: **public**




### exportTrackAction

    mixed Gems_Default_TrackAction::exportTrackAction()

Export a single track



* Visibility: **public**




### getCreateTrackTitle

    string Gems_Default_TrackAction::getCreateTrackTitle()

Get the title for creating a track



* Visibility: **protected**




### getTrackTitle

    string Gems_Default_TrackAction::getTrackTitle()

Get the title describing the track



* Visibility: **protected**




### getTokenTitle

    string Gems_Default_TrackAction::getTokenTitle()

Get the title describing the token



* Visibility: **protected**




### getEmailTokenTitle

    string Gems_Default_TrackAction::getEmailTokenTitle()

Get the title for editing a track



* Visibility: **protected**




### getIndexTitle

    \$string Gems_Controller_ModelSnippetActionAbstract::getIndexTitle()

Helper function to get the title for the index action.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### getInsertInTrackTitle

    string Gems_Default_TrackAction::getInsertInTrackTitle()

Get the title for creating a track



* Visibility: **protected**




### getRespondentFilter

    array Gems_Default_TrackAction::getRespondentFilter()

Get filter for current respondent



* Visibility: **public**




### getRespondentTrack

    \Gems_Tracker_RespondentTrack Gems_Default_TrackAction::getRespondentTrack()

Retrieve the respondent track
(So we don't need to repeat that for every snippet.)



* Visibility: **public**




### getRespondentTrackId

    integer Gems_Default_TrackAction::getRespondentTrackId()

Retrieve the respondent track ID
(So we don't need to repeat that for every snippet.)



* Visibility: **public**




### getSurveyId

    integer Gems_Default_TrackAction::getSurveyId()

Retrieve the survey ID



* Visibility: **public**




### getToken

    \Gems_Tracker_Token Gems_Default_TrackAction::getToken()

Retrieve the token



* Visibility: **public**




### getTokenId

    string Gems_Default_TrackAction::getTokenId()

Retrieve the token ID



* Visibility: **public**




### getTokenTopic

    \$string Gems_Default_TrackAction::getTokenTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**


#### Arguments
* $count **integer**



### getTokenTopicCallable

    callable Gems_Default_TrackAction::getTokenTopicCallable()





* Visibility: **public**




### getTopic

    \$string Gems_Controller_ModelSnippetActionAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)


#### Arguments
* $count **integer**



### getTrackEngine

    \Gems_Tracker_Engine_TrackEngineInterface Gems_Default_TrackAction::getTrackEngine()

Retrieve the track engine



* Visibility: **public**




### getTrackId

    integer Gems_Default_TrackAction::getTrackId()

Retrieve the track ID



* Visibility: **public**




### getView

    \Zend_View_Interface Gems_Default_TrackAction::getView()

Get the view



* Visibility: **protected**




### getViewTrackTitle

    string Gems_Default_TrackAction::getViewTrackTitle()

Get the title for viewing track usage



* Visibility: **protected**




### init

    void Gems_Default_TrackAction::init()

Initialize translate and html objects

Called from \__construct() as final step of object instantiation.

* Visibility: **public**




### insertAction

    mixed Gems_Default_TrackAction::insertAction()

Insert a single survey into a track



* Visibility: **public**




### isTemplateOnly

    boolean Gems_Default_TrackAction::isTemplateOnly()





* Visibility: **protected**




### pdfAction

    mixed Gems_Default_TrackAction::pdfAction()

Pops a PDF - if it exists



* Visibility: **public**




### questionsAction

    mixed Gems_Default_TrackAction::questionsAction()

Shows the questions in a survey



* Visibility: **public**




### recalcAllFieldsAction

    mixed Gems_Default_TrackAction::recalcAllFieldsAction()

Action for checking all assigned rounds using a batch



* Visibility: **public**




### recalcFieldsAction

    mixed Gems_Default_TrackAction::recalcFieldsAction()

Action for checking all assigned rounds for a single track using a batch



* Visibility: **public**




### showAction

    mixed Gems_Controller_ModelSnippetActionAbstract::showAction()

Action for showing an item page with title



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelSnippetActionAbstract](Gems_Controller_ModelSnippetActionAbstract.md)




### showTrackAction

    mixed Gems_Default_TrackAction::showTrackAction()

Show information on a single track assigned to a respondent



* Visibility: **public**




### undeleteAction

    mixed Gems_Default_TrackAction::undeleteAction()

Delete a single token



* Visibility: **public**




### undeleteTrackAction

    mixed Gems_Default_TrackAction::undeleteTrackAction()

Undelete a track



* Visibility: **public**




### viewAction

    mixed Gems_Default_TrackAction::viewAction()

Show information on a single track type assigned to a respondent



* Visibility: **public**




### viewSurveyAction

    mixed Gems_Default_TrackAction::viewSurveyAction()

Used in AddTracksSnippet to show a preview for an insertable survey



* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Default_RespondentChildActionAbstract::getRespondent()

Get the respondent object



* Visibility: **protected**
* This method is defined by [Gems_Default_RespondentChildActionAbstract](Gems_Default_RespondentChildActionAbstract.md)




### getRespondentId

    integer Gems_Default_RespondentChildActionAbstract::getRespondentId()

Retrieve the respondent id
(So we don't need to repeat that for every snippet.)



* Visibility: **public**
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



### deactivateAction

    mixed Gems_Controller_ModelSnippetActionAbstract::deactivateAction()

Action for showing a deactivate item page with extra titles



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



