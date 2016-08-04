Gems_Snippets_ModelItemTableSnippetAbstract
===============

Displays each fields of a single item in a model in a row in a Html table
the model set through the $model snippet parameter.




* Class name: Gems_Snippets_ModelItemTableSnippetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Snippets_ModelVerticalTableSnippetAbstract





Properties
----------


### $addOnclickEdit

    protected boolean $addOnclickEdit = true

Edit the item when it is clicked (provided the user has the right)



* Visibility: **protected**


### $class

    protected string $class = 'displayer table'

Shortfix to add class attribute



* Visibility: **protected**


### $displayMenu

    protected boolean $displayMenu = true

When true the menu is displayed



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


### $menuList

    protected \Gems_Menu_MenuList $menuList = null

An optional list menu items



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


Methods
-------


### addShowTableRows

    void Gems_Snippets_ModelItemTableSnippetAbstract::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemTableSnippetAbstract::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**


#### Arguments
* $controller **string**
* $action **string**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemTableSnippetAbstract::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelItemTableSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems_Snippets_ModelItemTableSnippetAbstract::getTitle()

An optional title for the head of the page.



* Visibility: **protected**




### setShowTableFooter

    void Gems_Snippets_ModelItemTableSnippetAbstract::setShowTableFooter(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Set the footer of the browse table.

Overrule this function to set the header differently, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**


