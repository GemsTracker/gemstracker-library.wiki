Gems_Snippets_Group_GroupFormSnippet
===============

Displays an edit form based on the model the model set through the $model snippet parameter.

This class is not in the standard snippet loading directories and does not follow
their naming conventions, but exists only to make it simple to extend this class
for a specific implementation.


* Class name: Gems_Snippets_Group_GroupFormSnippet
* Namespace: 
* Parent class: [Gems_Snippets_ModelFormSnippetGeneric](Gems_Snippets_ModelFormSnippetGeneric.md)





Properties
----------


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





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


### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_ModelFormSnippetGeneric::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetGeneric](Gems_Snippets_ModelFormSnippetGeneric.md)




### hasHtmlOutput

    boolean Gems_Snippets_Group_GroupFormSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### loadFormData

    mixed Gems_Snippets_Group_GroupFormSnippet::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**




### loadStaffRespondent

    \MUtil_Date|\Zend_Db_Expr|string Gems_Snippets_Group_GroupFormSnippet::loadStaffRespondent(mixed $value, boolean $isNew, string $name, array $context, boolean $isPost)

A ModelAbstract->setOnLoad() function that takes care of transforming a
dateformat read from the database to a \Zend_Date format

If empty or \Zend_Db_Expression (after save) it will return just the value
currently there are no checks for a valid date format.

* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;
* $isPost **boolean** - &lt;p&gt;True when passing on post data&lt;/p&gt;



### saveIsRespondent

    \Zend_Date Gems_Snippets_Group_GroupFormSnippet::saveIsRespondent(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### saveIsStaff

    \Zend_Date Gems_Snippets_Group_GroupFormSnippet::saveIsStaff(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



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



### setAfterSaveRoute

    \Gems_Snippets_ModelFormSnippetAbstract Gems_Snippets_ModelFormSnippetAbstract::setAfterSaveRoute()

If menu item does not exist or is not allowed, redirect to index



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)



