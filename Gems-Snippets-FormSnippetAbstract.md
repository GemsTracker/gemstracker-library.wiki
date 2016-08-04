Gems\Snippets\FormSnippetAbstract
===============






* Class name: FormSnippetAbstract
* Namespace: Gems\Snippets
* This is an **abstract** class
* Parent class: MUtil\Snippets\FormSnippetAbstract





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


### $menuShowChildren

    protected boolean $menuShowChildren = false





* Visibility: **protected**


### $menuShowSiblings

    protected boolean $menuShowSiblings = false





* Visibility: **protected**


### $topicCallable

    protected callable $topicCallable

When set getTopic uses this function instead of parent class.



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


Methods
-------


### createForm

    \Zend_Form Gems\Snippets\FormSnippetAbstract::createForm(mixed $options)

Creates an empty form. Allows overruling in sub-classes.



* Visibility: **protected**


#### Arguments
* $options **mixed**



### afterRegistry

    void Gems\Snippets\FormSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### afterSave

    mixed Gems\Snippets\FormSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### beforeDisplay

    \Zend_Form Gems\Snippets\FormSnippetAbstract::beforeDisplay()

Perform some actions on the form, right before it is displayed but already populated

Here we add the table display to the form.

* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems\Snippets\FormSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\FormSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getMenuList

    \Gems_Menu_MenuList Gems\Snippets\FormSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**




### getTitle

    string Gems\Snippets\FormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**




### getTopic

    \Gems\Snippets\$string Gems\Snippets\FormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**


#### Arguments
* $count **integer**


