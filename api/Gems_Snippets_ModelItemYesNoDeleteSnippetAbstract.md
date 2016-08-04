Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract
===============

Ask Yes/No conformation for deletion and deletes item when confirmed.

Can be used for other uses than delete by overriding performAction().


* Class name: Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Snippets_ModelYesNoDeleteSnippetAbstract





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


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


Methods
-------


### addShowTableRows

    void Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**


#### Arguments
* $controller **string**
* $action **string**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getTitle()

An optional title for the head of the page.



* Visibility: **protected**




### setShowTableFooter

    void Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::setShowTableFooter(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Set the footer of the browse table.

Overrule this function to set the header differently, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**


