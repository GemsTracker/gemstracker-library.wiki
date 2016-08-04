Gems_Menu_MenuList
===============






* Class name: Gems_Menu_MenuList
* Namespace: 
* Parent class: MUtil_ArrayString
* This class implements: MUtil_Html_HtmlInterface


Constants
----------


### KEY_DISABLED

    const KEY_DISABLED = 'key_disabled'





Properties
----------


### $altLabels

    protected array $altLabels





* Visibility: **protected**


### $linkFunction

    protected string $linkFunction = 'toActionLink'





* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $sources

    protected array $sources = array(self::KEY_DISABLED => false)

The first 'disabled' item sets the default value of



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Menu_MenuList::__construct(\Gems_Menu $menu, string $glue)





* Visibility: **public**


#### Arguments
* $menu **[Gems_Menu](Gems_Menu.md)**
* $glue **string** - &lt;p&gt;Optional, text to put between link items&lt;/p&gt;



### _getKey

    string Gems_Menu_MenuList::_getKey(string $controller, string $action)

Generates the key name



* Visibility: **protected**


#### Arguments
* $controller **string** - &lt;p&gt;Controller name&lt;/p&gt;
* $action **string** - &lt;p&gt;Action name&lt;/p&gt;



### addByController

    \Gems_Menu_MenuList Gems_Menu_MenuList::addByController(string $controller, string $action, string $label)

Add a menu item by specifying the controller



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Controller name&lt;/p&gt;
* $action **string** - &lt;p&gt;Action name&lt;/p&gt;
* $label **string** - &lt;p&gt;Optional alternative label&lt;/p&gt;



### addCurrentChildren

    \Gems_Menu_MenuList Gems_Menu_MenuList::addCurrentChildren()

Adds the children of the current menu item to this list



* Visibility: **public**




### addCurrentGrandParent

    \Gems_Menu_MenuList Gems_Menu_MenuList::addCurrentGrandParent(string $label)

Adds the parent of parent of the current menu item

Does nothing when the parent is a top level item (has no
controllor or is the \Gems_menu itself).

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Optional alternative label&lt;/p&gt;



### addCurrentParent

    \Gems_Menu_MenuList Gems_Menu_MenuList::addCurrentParent(string $label)

Adds the parent of the current menu item

Does nothing when the parent is a top level item (has no
controllor or is the \Gems_menu itself).

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Optional alternative label&lt;/p&gt;



### addCurrentSiblings

    \Gems_Menu_MenuList Gems_Menu_MenuList::addCurrentSiblings(boolean $anyParameters, $includeCurrent)

Adds the siblings (= other children of the parent) of the current menu item to this list



* Visibility: **public**


#### Arguments
* $anyParameters **boolean** - &lt;p&gt;When false, siblings must have the same parameter set as the current menu item&lt;/p&gt;
* $includeCurrent **mixed**



### addMenuItem

    \Gems_Menu_MenuList Gems_Menu_MenuList::addMenuItem(\Gems_Menu_SubMenuItem $menuItem, string $label)

Add a menu item to this list



* Visibility: **public**


#### Arguments
* $menuItem **[Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)**
* $label **string** - &lt;p&gt;Optional alternative label&lt;/p&gt;



### addParameterSources

    \Gems_Menu_MenuList Gems_Menu_MenuList::addParameterSources($source_1, $source_2)





* Visibility: **public**


#### Arguments
* $source_1 **mixed**
* $source_2 **mixed**



### getActionLink

    \MUtil_Html_HtmlElement Gems_Menu_MenuList::getActionLink(string $controller, string $action, boolean $remove)

Get the action link for a specific item.



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Controller name&lt;/p&gt;
* $action **string** - &lt;p&gt;Action name&lt;/p&gt;
* $remove **boolean** - &lt;p&gt;Optional, set to true to remove the item from this list.&lt;/p&gt;



### getActionLinks

    \MUtil_Html_Sequence Gems_Menu_MenuList::getActionLinks(boolean $remove, string $contr1, string $action1, $contr2, $action2)

Get the action links for the specified items.



* Visibility: **public**


#### Arguments
* $remove **boolean** - &lt;p&gt;Optional, set to true to remove the item from this list.&lt;/p&gt;
* $contr1 **string** - &lt;p&gt;Controller name&lt;/p&gt;
* $action1 **string** - &lt;p&gt;Action name, continues in pairs&lt;/p&gt;
* $contr2 **mixed**
* $action2 **mixed**



### getFirstAction

    \MUtil_Html_HtmlElement Gems_Menu_MenuList::getFirstAction(boolean $remove)

Get the action link for a specific item.



* Visibility: **public**


#### Arguments
* $remove **boolean** - &lt;p&gt;Optional, set to true to remove the item from this list.&lt;/p&gt;



### render

    string Gems_Menu_MenuList::render(\Zend_View_Abstract $view)

Renders the element into a html string

The $view is used to correctly encode and escape the output

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract**



### setLabel

    \Gems_Menu_MenuList Gems_Menu_MenuList::setLabel(string $controller, string $action, string $label)

Changes the label for a specific menu item



* Visibility: **public**


#### Arguments
* $controller **string** - &lt;p&gt;Controller name&lt;/p&gt;
* $action **string** - &lt;p&gt;Action name&lt;/p&gt;
* $label **string** - &lt;p&gt;Alternative label&lt;/p&gt;



### setLowerCase

    \Gems_Menu_MenuList Gems_Menu_MenuList::setLowerCase(boolean $value)

Switches between lowercase links or normal case



* Visibility: **public**


#### Arguments
* $value **boolean**



### showDisabled

    \Gems_Menu_MenuList Gems_Menu_MenuList::showDisabled(boolean $value)

Switches showing disabled menu items on or off (= default)



* Visibility: **public**


#### Arguments
* $value **boolean**



### toActionLink

    \MUtil_Html_HtmlElement Gems_Menu_MenuList::toActionLink(string $key)





* Visibility: **protected**


#### Arguments
* $key **string**


