Gems_Snippets_ModelFormSnippetAbstract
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


* Class name: Gems_Snippets_ModelFormSnippetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Snippets_ModelFormSnippetAbstract





Properties
----------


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


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


### $useTabbedForm

    protected boolean $useTabbedForm = false

When true a tabbed form is used.



* Visibility: **protected**


Methods
-------


### addFormElements

    mixed Gems_Snippets_ModelFormSnippetAbstract::addFormElements(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Adds elements from the model to the bridge that creates the form.

Overrule this function to add different elements to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addSaveButton

    mixed Gems_Snippets_ModelFormSnippetAbstract::addSaveButton()

Simple default function for making sure there is a $this->_saveButton.

As the save button is not part of the model - but of the interface - it
does deserve it's own function.

* Visibility: **protected**




### afterRegistry

    void Gems_Snippets_ModelFormSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### afterSave

    mixed Gems_Snippets_ModelFormSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### beforeDisplay

    \Zend_Form Gems_Snippets_ModelFormSnippetAbstract::beforeDisplay()

Perform some actions on the form, right before it is displayed but already populated

Here we add the table display to the form.

* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems_Snippets_ModelFormSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### createForm

    \Zend_Form Gems_Snippets_ModelFormSnippetAbstract::createForm(mixed $options)

Creates an empty form. Allows overruling in sub-classes.



* Visibility: **protected**


#### Arguments
* $options **mixed**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelFormSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getMenuList

    \Gems_Menu_MenuList Gems_Snippets_ModelFormSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**




### getTitle

    string Gems_Snippets_ModelFormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**




### getTopic

    \$string Gems_Snippets_ModelFormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**


#### Arguments
* $count **integer**



### setAfterSaveRoute

    \Gems_Snippets_ModelFormSnippetAbstract Gems_Snippets_ModelFormSnippetAbstract::setAfterSaveRoute()

If menu item does not exist or is not allowed, redirect to index



* Visibility: **protected**



