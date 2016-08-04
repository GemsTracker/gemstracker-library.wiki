Gems\Snippets\Tracker\InsertSurveySnippet
===============

Adds Gems specific display details and helper functions:

Items set are:
= Default route: 'show'
- Display class: 'formTable'
- \Gems_Form use: createForm()
- Table display: beforeDispay()

Extra helpers are:
- Form title:   getTitle()
- Menu helpers: $this->menu, beforeDispay() & getMenuList()


* Class name: InsertSurveySnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)





Properties
----------


### $createData

    protected boolean $createData = true

True when the form should edit a new model item.



* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $defaultRound

    protected integer $defaultRound = 10





* Visibility: **protected**


### $formItems

    protected array $formItems = array('gto_id_respondent', 'gr2o_patient_nr', 'respondent_name', 'gto_id_organization', 'gto_id_survey', 'ggp_name', 'gto_id_relationfield', 'gto_id_track', 'gto_round_order', 'gto_valid_from_manual', 'gto_valid_from', 'gto_valid_until_manual', 'gto_valid_until', 'gto_comment')

The items on the form - in the order of display



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $respondentTrack

    protected \Gems_Tracker_RespondentTrack $respondentTrack

Required



* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


### $survey

    protected \Gems_Tracker_Survey $survey





* Visibility: **protected**


### $surveyList

    protected array $surveyList





* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

The newly create token



* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**


### $class

    protected string $class = 'formTable'

Shortfix to add class attribute



* Visibility: **protected**


### $formTitle

    protected string $formTitle

An optional title for the form. replacing the current generic form title.



* Visibility: **protected**


### $topicCallable

    protected callable $topicCallable

When set getTopic uses this function instead of parent class.



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $menuShowChildren

    protected boolean $menuShowChildren = false





* Visibility: **protected**


### $menuShowSiblings

    protected boolean $menuShowSiblings = false





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $useTabbedForm

    protected boolean $useTabbedForm = false

When true a tabbed form is used.



* Visibility: **protected**


Methods
-------


### addMessageInvalid

    \Gems\Snippets\Tracker\InsertSurveySnippet Gems\Snippets\Tracker\InsertSurveySnippet::addMessageInvalid(mixed $message_args)

Adds one or more messages to the session based message store.



* Visibility: **public**


#### Arguments
* $message_args **mixed** - &lt;p&gt;Can be an array or multiple argemuents. Each sub element is a single message string&lt;/p&gt;



### afterRegistry

    void Gems_Snippets_ModelFormSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### createModel

    \MUtil_Model_ModelAbstract Gems\Snippets\Tracker\InsertSurveySnippet::createModel()

Creates the model



* Visibility: **protected**




### getRoundSelect

    \Zend_Db_Select Gems\Snippets\Tracker\InsertSurveySnippet::getRoundSelect()

Get a select with the fields:
 - round_order: The gto_round_order to use for this round
 - has_group: True when has surveys for same group as current survey
 - group_answered: True when has answers for same group as current survey
 - any_answered: True when has answers for any survey
 - round_description: The gto_round_description for the round



* Visibility: **protected**




### getRoundsListAndSetDefault

    array Gems\Snippets\Tracker\InsertSurveySnippet::getRoundsListAndSetDefault()

Get the list of rounds and set the default



* Visibility: **protected**




### initItems

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::initItems()

Initialize the _items variable to hold all items from the model



* Visibility: **protected**




### loadFormData

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**




### loadRoundSettings

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::loadRoundSettings()

Load the settings for the round



* Visibility: **protected**




### loadSurvey

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::loadSurvey()

Load the survey object and use it



* Visibility: **protected**




### loadTrackSettings

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::loadTrackSettings()

Load the settings for the survey



* Visibility: **protected**




### saveData

    mixed Gems\Snippets\Tracker\InsertSurveySnippet::saveData()

Hook containing the actual save code.

Call's afterSave() for user interaction.

* Visibility: **protected**




### setAfterSaveRoute

    \Gems_Snippets_ModelFormSnippetAbstract Gems_Snippets_ModelFormSnippetAbstract::setAfterSaveRoute()

If menu item does not exist or is not allowed, redirect to index



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### addFormElements

    mixed Gems_Snippets_ModelFormSnippetAbstract::addFormElements(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Adds elements from the model to the bridge that creates the form.

Overrule this function to add different elements to the browse table, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addSaveButton

    mixed Gems_Snippets_ModelFormSnippetAbstract::addSaveButton()

Simple default function for making sure there is a $this->_saveButton.

As the save button is not part of the model - but of the interface - it
does deserve it's own function.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### afterSave

    mixed Gems_Snippets_ModelFormSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### beforeDisplay

    \Zend_Form Gems_Snippets_ModelFormSnippetAbstract::beforeDisplay()

Perform some actions on the form, right before it is displayed but already populated

Here we add the table display to the form.

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### checkRegistryRequestsAnswers

    boolean Gems_Snippets_ModelFormSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### createForm

    \Zend_Form Gems_Snippets_ModelFormSnippetAbstract::createForm(mixed $options)

Creates an empty form. Allows overruling in sub-classes.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $options **mixed**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelFormSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getMenuList

    \Gems_Menu_MenuList Gems_Snippets_ModelFormSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### getTitle

    string Gems_Snippets_ModelFormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### getTopic

    \$string Gems_Snippets_ModelFormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $count **integer**


