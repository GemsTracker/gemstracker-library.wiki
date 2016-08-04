Gems\Snippets\ModelConfirmDataChangeSnippet
===============






* Class name: ModelConfirmDataChangeSnippet
* Namespace: Gems\Snippets
* Parent class: MUtil\Snippets\ModelConfirmDataChangeSnippetAbstract





Properties
----------


### $class

    protected string $class = 'displayer'

Shortfix to add class attribute



* Visibility: **protected**


### $displayTitle

    protected string $displayTitle

Optional title to display at the head of this page.



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


Methods
-------


### addShowTableRows

    void Gems\Snippets\ModelConfirmDataChangeSnippet::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems\Snippets\ModelConfirmDataChangeSnippet::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**


#### Arguments
* $controller **string**
* $action **string**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems\Snippets\ModelConfirmDataChangeSnippet::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**




### createModel

    \MUtil_Model_ModelAbstract Gems\Snippets\ModelConfirmDataChangeSnippet::createModel()

Creates the model



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\ModelConfirmDataChangeSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems\Snippets\ModelConfirmDataChangeSnippet::getTitle()

An optional title for the head of the page.



* Visibility: **protected**




### setShowTableFooter

    void Gems\Snippets\ModelConfirmDataChangeSnippet::setShowTableFooter(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Set the footer of the browse table.

Overrule this function to set the header differently, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**


