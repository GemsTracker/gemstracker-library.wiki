Gems\Snippets\Tracker\Buttons\TrackActionButtonRow
===============

Displays the parent menu item (if existing) plus any current
level buttons that are visible




* Class name: TrackActionButtonRow
* Namespace: Gems\Snippets\Tracker\Buttons
* Parent class: [Gems\Snippets\Generic\CurrentButtonRowSnippet](Gems-Snippets-Generic-CurrentButtonRowSnippet.md)





Properties
----------


### $addCurrentChildren

    protected boolean $addCurrentChildren = false

Add the children of the current menu item



* Visibility: **protected**


### $addCurrentParent

    protected boolean $addCurrentParent = false

Add the parent of the current menu item



* Visibility: **protected**


### $addCurrentSiblings

    protected boolean $addCurrentSiblings = false

Add the siblings of the current menu item



* Visibility: **protected**


### $anyParameterSiblings

    protected boolean $anyParameterSiblings = false

Add siblings of the current menu item with any paramters.

Add only those with the same when false.

* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


Methods
-------


### addButtons

    mixed Gems\Snippets\Generic\ButtonRowSnippet::addButtons(\Gems_Menu_MenuList $menuList)

Set the menu items (allows for overruling in subclasses)



* Visibility: **protected**
* This method is defined by [Gems\Snippets\Generic\ButtonRowSnippet](Gems-Snippets-Generic-ButtonRowSnippet.md)


#### Arguments
* $menuList **[Gems_Menu_MenuList](Gems_Menu_MenuList.md)**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Generic\ButtonRowSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems\Snippets\Generic\ButtonRowSnippet](Gems-Snippets-Generic-ButtonRowSnippet.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


