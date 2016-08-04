Gems\Snippets\Respondent\DeleteRespondentSnippet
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


* Class name: DeleteRespondentSnippet
* Namespace: Gems\Snippets\Respondent
* Parent class: [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)





Properties
----------


### $editItems

    protected array $editItems = array()

Array of items that should be shown to the user



* Visibility: **protected**


### $exhibitItems

    protected array $exhibitItems = array()

Array of items that should be shown to the user



* Visibility: **protected**


### $hiddenItems

    protected array $hiddenItems = array()

Array of items that should be kept, but as hidden



* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


### $receptionCodeItem

    protected string $receptionCodeItem = ''

The item containing the reception code field



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent





* Visibility: **protected**


### $unDeleteRight

    protected string $unDeleteRight

Optional right to check for undeleting



* Visibility: **protected**


### $fixedReceptionCode

    protected string $fixedReceptionCode = null

When a fixed reception code is specified, then no choice list is presented to the user



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


### $unDelete

    protected boolean $unDelete = false

Marker that the snippet is in undelete mode (for subclasses)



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


### afterSave

    mixed Gems_Snippets_ModelFormSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### createModel

    \MUtil_Model_ModelAbstract Gems\Snippets\Respondent\DeleteRespondentSnippet::createModel()

Creates the model



* Visibility: **protected**




### getReceptionCodes

    array Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::getReceptionCodes()

Called after loadFormData() and isUndeleting() but before the form is created



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)




### loadFormData

    mixed Gems\Snippets\Respondent\DeleteRespondentSnippet::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**




### isUndeleting

    boolean Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::isUndeleting()

Called after loadFormData() in loadForm() before the form is created



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)




### setReceptionCode

    \Gems\Snippets\ReceptionCode\$changed Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::setReceptionCode(string $newCode, integer $userId)

Hook performing actual save



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)


#### Arguments
* $newCode **string**
* $userId **integer**



### getTitle

    string Gems_Snippets_ModelFormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### initItems

    mixed Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::initItems()

Initialize the _items variable to hold all items from the model



* Visibility: **protected**
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)




### loadForm

    mixed Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::loadForm()

Makes sure there is a form.



* Visibility: **protected**
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)




### saveData

    mixed Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract::saveData()

Hook containing the actual save code.

Call's afterSave() for user interaction.

* Visibility: **protected**
* This method is defined by [Gems\Snippets\ReceptionCode\ChangeReceptionCodeSnippetAbstract](Gems-Snippets-ReceptionCode-ChangeReceptionCodeSnippetAbstract.md)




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




### afterRegistry

    void Gems_Snippets_ModelFormSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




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




### getTopic

    \$string Gems_Snippets_ModelFormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $count **integer**



### setAfterSaveRoute

    \Gems_Snippets_ModelFormSnippetAbstract Gems_Snippets_ModelFormSnippetAbstract::setAfterSaveRoute()

If menu item does not exist or is not allowed, redirect to index



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)



