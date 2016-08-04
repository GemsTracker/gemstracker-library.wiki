Gems_Menu
===============

This is the generic Menu class to be extended by the project

It loads the menu in two stages:

1. $this->loadDefaultMenu()
Normally you should not touch this to make upgrading easier

2. $this->loadProjectMenu()
This is where you can reorder, add or disable menu items, specific to your projects needs. Be aware that just using
different rights in the <project>Roles.php can also do the trick of hiding menu options.


* Class name: Gems_Menu
* Namespace: 
* Parent class: [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)
* This class implements: MUtil_Html_HtmlInterface




Properties
----------


### $_currentMenuItem

    private \Gems_Menu_SubMenuItem $_currentMenuItem





* Visibility: **private**


### $_hiddenPrivileges

    private mixed $_hiddenPrivileges = array()





* Visibility: **private**


### $_menuUlClass

    protected mixed $_menuUlClass = 'navigation nav nav-stacked'





* Visibility: **protected**


### $_onlyActiveBranchVisible

    private mixed $_onlyActiveBranchVisible = false





* Visibility: **private**


### $_menuParameters

    private \Gems_Menu_ParameterSource $_menuParameters





* Visibility: **private**


### $_visible

    private mixed $_visible = true





* Visibility: **private**


### $verbose

    public boolean $verbose = false

Set output echo on for debugging



* Visibility: **public**
* This property is **static**.


### $_subItems

    protected mixed $_subItems = array()





* Visibility: **protected**


### $escort

    public \GemsEscort $escort





* Visibility: **public**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


### $user

    protected \Gems_User_User $user





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Menu_MenuAbstract::__construct(\GemsEscort $escort)





* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $escort **[GemsEscort](GemsEscort.md)**



### _findPath

    mixed Gems_Menu::_findPath($request)





* Visibility: **private**


#### Arguments
* $request **mixed**



### addAskPage

    mixed Gems_Menu::addAskPage(string $label)

Shortcut function to create a ask menu, with hidden options.

This function is in \Gems_Menu instead of AbstractMenu because
you should ALWAYS put this menu in the root menu.

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the whole menu&lt;/p&gt;



### addContactPage

    \Gems_Menu_MenuAbstract Gems_Menu::addContactPage(string $label)

Shortcut function to create a contact container.

This function is in \Gems_Menu instead of AbstractMenu because
you should ALWAYS put this menu in the root menu.

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the whole menu&lt;/p&gt;



### addGemsSetupContainer

    mixed Gems_Menu::addGemsSetupContainer(string $label)

Shortcut function to create a setup container.

This function is in \Gems_Menu instead of AbstractMenu because
you should ALWAYS put this menu in the root menu.

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the whole menu&lt;/p&gt;



### addHiddenPrivilege

    \Gems_Menu Gems_Menu::addHiddenPrivilege(string $privilege, string $label)

Use this to add a privilege that is not associated with a menu item.



* Visibility: **public**


#### Arguments
* $privilege **string**
* $label **string**



### addLogonOffToken

    mixed Gems_Menu::addLogonOffToken()





* Visibility: **public**




### addOpenRosaContainer

    mixed Gems_Menu::addOpenRosaContainer(string $label, $parent)

Shortcut function to add all items needed for OpenRosa

Should be enabled in application.ini by using useOpenRosa = 1

* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;
* $parent **mixed**



### addRespondentPage

    \Gems_Menu_MenuAbstract Gems_Menu::addRespondentPage(string $label)

Shortcut function to create the respondent page.



* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;



### find

    \Gems_Menu_SubMenuItem|null Gems_Menu::find(\Zend_Controller_Request_Abstract|array $request)





* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract|array**



### findAllowedController

    \Gems_SubMenuItem Gems_Menu::findAllowedController(string $controller, string $action)

Find a menu item through specifying the controller and action



* Visibility: **public**


#### Arguments
* $controller **string**
* $action **string**



### findAll

    mixed Gems_Menu::findAll($request)





* Visibility: **public**


#### Arguments
* $request **mixed**



### findController

    \Gems_SubMenuItem Gems_Menu::findController(string $controller, string $action)

Find a menu item through specifying the controller and action



* Visibility: **public**


#### Arguments
* $controller **string**
* $action **string**



### findFirst

    mixed Gems_Menu::findFirst($request)





* Visibility: **public**


#### Arguments
* $request **mixed**



### getActivePath

    mixed Gems_Menu::getActivePath(\Zend_Controller_Request_Abstract $request)





* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### getCurrent

    \Gems_Menu_SubMenuItem Gems_Menu::getCurrent()





* Visibility: **public**




### getCurrentChildren

    mixed Gems_Menu::getCurrentChildren()





* Visibility: **public**




### getCurrentMenuList

    \Gems_Menu_MenuList Gems_Menu::getCurrentMenuList(\Zend_Controller_Request_Abstract $request, $parentLabel)

Menulist populated with current items



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $parentLabel **mixed**



### getCurrentParent

    \Gems_Menu_SubMenuItem Gems_Menu::getCurrentParent()





* Visibility: **public**




### getMenuList

    \Gems_Menu_MenuList Gems_Menu::getMenuList()





* Visibility: **public**




### getParameterSource

    \Gems_Menu_ParameterSource Gems_Menu::getParameterSource()

Use to set parameters that will be used when
drawing the navigation menu.



* Visibility: **public**




### getUsedPrivileges

    array Gems_Menu::getUsedPrivileges()

Returns a (unique) list of privileges that are used in the menu



* Visibility: **public**




### isTopLevel

    mixed Gems_Menu_MenuAbstract::isTopLevel()





* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### isVisible

    mixed Gems_Menu_MenuAbstract::isVisible()





* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### loadDefaultMenu

    mixed Gems_Menu::loadDefaultMenu()

This is where we load the default menu, be very careful to overload this function
as it makes upgrading a lot more difficult



* Visibility: **public**




### loadProjectMenu

    mixed Gems_Menu::loadProjectMenu()

Plug your project menu into this function call



* Visibility: **public**




### render

    string Gems_Menu::render(\Zend_View_Abstract $view)

Renders the element into a html string

The $view is used to correctly encode and escape the output

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract**



### renderFirst

    \MUtil_Html_ListElement Gems_Menu::renderFirst()

Helper function to create main menu html element.

Allows overloading by sub classes.

* Visibility: **protected**




### renderItems

    mixed Gems_Menu::renderItems(\MUtil_Html_ListElement $ul, array $items, boolean $cascade)

Helper function to load the menu items to the html element.

Allows overloading by sub classes.

* Visibility: **protected**


#### Arguments
* $ul **MUtil_Html_ListElement**
* $items **array**
* $cascade **boolean** - &lt;p&gt;render nested items&lt;/p&gt;



### request2find

    mixed Gems_Menu::request2find($request)





* Visibility: **protected**


#### Arguments
* $request **mixed**



### setCurrent

    mixed Gems_Menu::setCurrent(\Gems_Menu_SubMenuItem $item)





* Visibility: **public**


#### Arguments
* $item **[Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)**



### setOnlyActiveBranchVisible

    mixed Gems_Menu::setOnlyActiveBranchVisible($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### setVisible

    mixed Gems_Menu::setVisible($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### toActiveBranchElement

    \MUtil_Html_HtmlElement Gems_Menu::toActiveBranchElement()

Renders the top level menu items into a html element



* Visibility: **public**




### toTopLevelElement

    \MUtil_Html_HtmlElement Gems_Menu::toTopLevelElement()

Renders the top level menu items into a html element



* Visibility: **public**




### toZendNavigation

    \Zend_Navigation Gems_Menu::toZendNavigation(\Zend_Controller_Request_Abstract $request, mixed $actionController)

Generates a \Zend_Navigation object from the current menu



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $actionController **mixed**



### _

    string Gems_Menu_MenuAbstract::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _addUsedPrivileges

    mixed Gems_Menu_MenuAbstract::_addUsedPrivileges(array $privileges, $label)

Adds privileges that are used in this menu item to the array



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $privileges **array**
* $label **mixed**



### _getOriginalRequest

    \Zend_Controller_Request_Abstract Gems_Menu_MenuAbstract::_getOriginalRequest()

Get tge request to use for menu building



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### _toNavigationArray

    array Gems_Menu_MenuAbstract::_toNavigationArray(\Gems_Menu_ParameterCollector $source)

Returns a \Zend_Navigation creation array for this menu item, with
sub menu items in 'pages'



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**



### add

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::add(array $args_array)

Add a sub item to this item.

The argumenets can be any of those used for \Zend_Navigation_Page as well as some Gems specials.<ul>
<li>'action' The name of the action.</li>
<li>'allowed' Is the user allowed to access this menu item. Is checked against ACL using 'privilige'.</li>
<li>'button_only' Never in the menu, only shown as a button by the program.</li>
<li>'class' Display class for the menu link.</li>
<li>'controller' What controller to use.</li>
<li>'icon' Icon to display with the label.</li>
<li>'label' The label to display for the menu item.</li>
<li>'privilege' The privilege needed to choose the item.</li>
<li>'target' Optional target attribute for the link.</li>
<li>'type' Optional content type for the link</li>
<li>'visible' Is the item visible. Is checked against ACL using 'privilige'.</li>
</ul>

* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $args_array **array** - &lt;p&gt;\MUtil_Ra::args array with defaults &#039;visible&#039; and &#039;allowed&#039; true.&lt;/p&gt;



### addAgendaSetupMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addAgendaSetupMenu(string $label)

Add a agenda setup menu tree to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**



### addAgendaSetupPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addAgendaSetupPage(string $label, string $privilege, string $controller, array $other)

Add a browse / ceate / edit / show / / sleanup etc.

. menu item

* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $privilege **string**
* $controller **string**
* $other **array**



### addBrowsePage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addBrowsePage(string $label, string $privilege, string $controller, array $other)

Add a browse / ceate / edit / show / etc.

. menu item

* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $privilege **string**
* $controller **string**
* $other **array**



### addButtonOnly

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addButtonOnly(string $label, string $privilege, string $controller, string $action, array $other)

Add a menu item that is never added to the navigation tree and only shows up as a button.



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $privilege **string**
* $controller **string**
* $action **string**
* $other **array**



### addCalendarPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addCalendarPage(string $label)

Add a calendar page to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**



### addCommSetupMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addCommSetupMenu(string $label)

Add a Mail menu tree to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**



### addContainer

    mixed Gems_Menu_MenuAbstract::addContainer($label, $privilege, array $other)





* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **mixed**
* $privilege **mixed**
* $other **array**



### addExportContainer

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::addExportContainer(string $label)

Shortcut function to create the export container.



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;



### addFilePage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addFilePage(string $label, string $privilege, string $controller, array $other)

Add a file upload/download page to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item, null for access without display&lt;/p&gt;
* $privilege **string** - &lt;p&gt;The privilege for the item, null is always, &#039;pr.islogin&#039; must be logged in, &#039;pr.nologin&#039; only when not logged in.&lt;/p&gt;
* $controller **string** - &lt;p&gt;What controller to use&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addGroupsPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addGroupsPage(string $label, array $other)

Add a roles browse edit page to the menu,



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $other **array**



### addImportContainer

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::addImportContainer(string $label)

Shortcut function to create the import container.



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;



### addLogControllers

    mixed Gems_Menu_MenuAbstract::addLogControllers()

Add the log menu items



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### addPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addPage(string $label, string $privilege, string $controller, string $action, array $other)

Add a page to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item, null for access without display&lt;/p&gt;
* $privilege **string** - &lt;p&gt;The privilege for the item, null is always, &#039;pr.islogin&#039; must be logged in, &#039;pr.nologin&#039; only when not logged in.&lt;/p&gt;
* $controller **string** - &lt;p&gt;What controller to use&lt;/p&gt;
* $action **string** - &lt;p&gt;The name of the action&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addPlanPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addPlanPage(string $label)

Add a list of report pages



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item, null for access without display&lt;/p&gt;



### addProjectInfoPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addProjectInfoPage(string $label)

Add pages that show the user technical information about the installation
in the project.



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**



### addProjectPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addProjectPage(string $label)

Add pages that show the user an overview of the tracks / surveys used
in the project.



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**



### addStaffPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addStaffPage(string $label, array $other)

Add a staff browse edit page to the menu,



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $other **array**



### addTrackBuilderMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addTrackBuilderMenu(string $label, array $other)

Add a Trackbuilder menu tree to the menu



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $label **string**
* $other **array**



### applyAcl

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::applyAcl(\Zend_Acl $acl, string $userRole)

Set the visibility of the menu item and any sub items in accordance
with the specified user role.



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $acl **Zend_Acl**
* $userRole **string**



### findItem

    \Gems_Menu_SubMenuItem|null Gems_Menu_MenuAbstract::findItem(\<type> $options, \<type> $findDeep)





* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $options **&lt;type&gt;**
* $findDeep **&lt;type&gt;**



### findItemPath

    mixed Gems_Menu_MenuAbstract::findItemPath($options)





* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $options **mixed**



### findItems

    mixed Gems_Menu_MenuAbstract::findItems($options, array $results)





* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $options **mixed**
* $results **array**



### getChildren

    array Gems_Menu_MenuAbstract::getChildren()





* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### hasChildren

    mixed Gems_Menu_MenuAbstract::hasChildren()





* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### plural

    string Gems_Menu_MenuAbstract::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### setBranchVisible

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::setBranchVisible(array $activeBranch)

Make sure only the active branch is visible



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $activeBranch **array** - &lt;p&gt;Of \Gems_Menu_Menu Abstract items&lt;/p&gt;



### setForChildren

    mixed Gems_Menu_MenuAbstract::setForChildren($key, $value)





* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $key **mixed**
* $value **mixed**



### sortByOrder

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::sortByOrder()

Sorts the childeren on their order attribute (instead of the order the were added)



* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)




### sortOrder

    integer Gems_Menu_MenuAbstract::sortOrder(self $aItem, self $bItem)

uasort() function for sortByOrder()



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $aItem **self**
* $bItem **self**


