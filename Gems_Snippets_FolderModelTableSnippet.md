Gems_Snippets_FolderModelTableSnippet
===============

Adds Gems specific display details and helper functions plus fule buttons:

Items set are:
- Display class: 'browser'

Extra helpers are:
- Keyboard access: $this->keyboard & getHtmlOutput()
- Menu helpers:    $this->menu, findMenuItem()
- Sort parameters: $sortParamAsc & $sortParamDesc


* Class name: Gems_Snippets_FolderModelTableSnippet
* Namespace: 
* Parent class: MUtil_Snippets_ModelTableSnippetAbstract





Properties
----------


### $class

    protected string $class = 'browser'

Shortfix to add class attribute



* Visibility: **protected**


### $containingId

    protected string $containingId





* Visibility: **protected**


### $keyboard

    public boolean $keyboard = false

Use keyboard to select row



* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


### $sortParamAsc

    protected string $sortParamAsc = 'asrt'

The $request param that stores the ascending sort



* Visibility: **protected**


### $sortParamDesc

    protected string $sortParamDesc = 'dsrt'

The $request param that stores the descending sort



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### addBrowseTableColumns

    void Gems_Snippets_FolderModelTableSnippet::addBrowseTableColumns(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds columns from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $model **MUtil_Model_ModelAbstract**



### addFileImage

    void Gems_Snippets_FolderModelTableSnippet::addFileImage(\MUtil_Html_HtmlElement $td, \MUtil_Model_Bridge_TableBridge $bridge, string $icon, \Gems_Menu_SubMenuItem $menuItem, mixed $options)





* Visibility: **protected**


#### Arguments
* $td **MUtil_Html_HtmlElement** - &lt;p&gt;The element / cell to add the conditional link&lt;/p&gt;
* $bridge **MUtil_Model_Bridge_TableBridge**
* $icon **string** - &lt;p&gt;Name of icon file&lt;/p&gt;
* $menuItem **[Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)** - &lt;p&gt;The menu item to add&lt;/p&gt;
* $options **mixed** - &lt;p&gt;Other values for for link (not used for blank)&lt;/p&gt;



### addPaginator

    mixed Gems_Snippets_FolderModelTableSnippet::addPaginator(\MUtil_Html_TableElement $table, \Zend_Paginator $paginator)

Add the paginator panel to the table.

Only called when $this->browse is true. Overrule this function
to define your own method.

$param \Zend_Paginator $paginator

* Visibility: **protected**


#### Arguments
* $table **MUtil_Html_TableElement**
* $paginator **Zend_Paginator**



### applyTextMarker

    void Gems_Snippets_FolderModelTableSnippet::applyTextMarker()

Make sure generic search text results are marked



* Visibility: **protected**




### createMenuLink

    \MUtil_Html_AElement Gems_Snippets_FolderModelTableSnippet::createMenuLink(mixed $parameterSource, string $controller, string $action, string $label)





* Visibility: **public**


#### Arguments
* $parameterSource **mixed**
* $controller **string**
* $action **string**
* $label **string**



### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_FolderModelTableSnippet::createModel()

Creates the model



* Visibility: **protected**




### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_FolderModelTableSnippet::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**


#### Arguments
* $controller **string**
* $action **string**



### getFileIcons

    array Gems_Snippets_FolderModelTableSnippet::getFileIcons(\MUtil_Model_Bridge_TableBridge $bridge)

Get the file icons



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_FolderModelTableSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


