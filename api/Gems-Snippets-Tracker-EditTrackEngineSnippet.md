Gems\Snippets\Tracker\EditTrackEngineSnippet
===============

Default snippet for editing track engines instances

Items set are:
= Default route: 'show'
- Display class: 'formTable'
- \Gems_Form use: createForm()
- Table display: beforeDispay()

Extra helpers are:
- Form title:   getTitle()
- Menu helpers: $this->menu, beforeDispay() & getMenuList()


* Class name: EditTrackEngineSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: [Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric](Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric.md)
* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.





Properties
----------


### $_oldClassName

    protected string $_oldClassName = 'old__gtr_track_class'





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine

Optional, required when creating or $trackId should be set



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $trackId

    protected integer $trackId

Optional, required when creating or $engine should be set



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $util

    protected \Gems_Util $util





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $class

    protected string $class = 'formTable'

Shortfix to add class attribute



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $formTitle

    protected string $formTitle

An optional title for the form. replacing the current generic form title.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $topicCallable

    protected callable $topicCallable

When set getTopic uses this function instead of parent class.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $menuShowChildren

    protected boolean $menuShowChildren = false





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $menuShowSiblings

    protected boolean $menuShowSiblings = false





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


### $useTabbedForm

    protected boolean $useTabbedForm = false

When true a tabbed form is used.



* Visibility: **protected**
* **Warning:** this property is **deprecated**. This means that this property will likely be removed in a future version.


Methods
-------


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



### checkRegistryRequestsAnswers

    boolean Gems_Snippets_ModelFormSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### createModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric](Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric.md)




### getTopic

    \$string Gems_Snippets_ModelFormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)


#### Arguments
* $count **integer**



### getTitle

    string Gems_Snippets_ModelFormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)




### hasHtmlOutput

    boolean Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric](Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric.md)




### loadFormData

    mixed Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric](Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric.md)




### saveData

    mixed Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric::saveData()

Hook containing the actual save code.

Call's afterSave() for user interaction.

* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric](Gems_Tracker_Snippets_EditTrackEngineSnippetGeneric.md)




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




### setAfterSaveRoute

    \Gems_Snippets_ModelFormSnippetAbstract Gems_Snippets_ModelFormSnippetAbstract::setAfterSaveRoute()

If menu item does not exist or is not allowed, redirect to index



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelFormSnippetAbstract](Gems_Snippets_ModelFormSnippetAbstract.md)



