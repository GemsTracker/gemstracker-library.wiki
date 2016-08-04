Gems_Menu_MenuAbstract
===============

Base class for building a menu / button structure where the display of items is dependent
on both privileges and the availability of parameter information,
e.g. data to fill an &#039;id&#039; parameter.




* Class name: Gems_Menu_MenuAbstract
* Namespace: 
* This is an **abstract** class





Properties
----------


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


### _

    string Gems_Menu_MenuAbstract::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### __construct

    mixed Gems_Menu_MenuAbstract::__construct(\GemsEscort $escort)





* Visibility: **public**


#### Arguments
* $escort **[GemsEscort](GemsEscort.md)**



### _addUsedPrivileges

    mixed Gems_Menu_MenuAbstract::_addUsedPrivileges(array $privileges, $label)

Adds privileges that are used in this menu item to the array



* Visibility: **protected**


#### Arguments
* $privileges **array**
* $label **mixed**



### _getOriginalRequest

    \Zend_Controller_Request_Abstract Gems_Menu_MenuAbstract::_getOriginalRequest()

Get tge request to use for menu building



* Visibility: **protected**




### _toNavigationArray

    array Gems_Menu_MenuAbstract::_toNavigationArray(\Gems_Menu_ParameterCollector $source)

Returns a \Zend_Navigation creation array for this menu item, with
sub menu items in 'pages'



* Visibility: **protected**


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


#### Arguments
* $args_array **array** - &lt;p&gt;\MUtil_Ra::args array with defaults &#039;visible&#039; and &#039;allowed&#039; true.&lt;/p&gt;



### addAgendaSetupMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addAgendaSetupMenu(string $label)

Add a agenda setup menu tree to the menu



* Visibility: **public**


#### Arguments
* $label **string**



### addAgendaSetupPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addAgendaSetupPage(string $label, string $privilege, string $controller, array $other)

Add a browse / ceate / edit / show / / sleanup etc.

. menu item

* Visibility: **public**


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


#### Arguments
* $label **string**
* $privilege **string**
* $controller **string**
* $other **array**



### addButtonOnly

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addButtonOnly(string $label, string $privilege, string $controller, string $action, array $other)

Add a menu item that is never added to the navigation tree and only shows up as a button.



* Visibility: **public**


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


#### Arguments
* $label **string**



### addCommSetupMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addCommSetupMenu(string $label)

Add a Mail menu tree to the menu



* Visibility: **public**


#### Arguments
* $label **string**



### addContainer

    mixed Gems_Menu_MenuAbstract::addContainer($label, $privilege, array $other)





* Visibility: **public**


#### Arguments
* $label **mixed**
* $privilege **mixed**
* $other **array**



### addExportContainer

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::addExportContainer(string $label)

Shortcut function to create the export container.



* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;



### addFilePage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addFilePage(string $label, string $privilege, string $controller, array $other)

Add a file upload/download page to the menu



* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item, null for access without display&lt;/p&gt;
* $privilege **string** - &lt;p&gt;The privilege for the item, null is always, &#039;pr.islogin&#039; must be logged in, &#039;pr.nologin&#039; only when not logged in.&lt;/p&gt;
* $controller **string** - &lt;p&gt;What controller to use&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addGroupsPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addGroupsPage(string $label, array $other)

Add a roles browse edit page to the menu,



* Visibility: **public**


#### Arguments
* $label **string**
* $other **array**



### addImportContainer

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::addImportContainer(string $label)

Shortcut function to create the import container.



* Visibility: **public**


#### Arguments
* $label **string** - &lt;p&gt;Label for the container&lt;/p&gt;



### addLogControllers

    mixed Gems_Menu_MenuAbstract::addLogControllers()

Add the log menu items



* Visibility: **public**




### addPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addPage(string $label, string $privilege, string $controller, string $action, array $other)

Add a page to the menu



* Visibility: **public**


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


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item, null for access without display&lt;/p&gt;



### addProjectInfoPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addProjectInfoPage(string $label)

Add pages that show the user technical information about the installation
in the project.



* Visibility: **public**


#### Arguments
* $label **string**



### addProjectPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addProjectPage(string $label)

Add pages that show the user an overview of the tracks / surveys used
in the project.



* Visibility: **public**


#### Arguments
* $label **string**



### addStaffPage

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addStaffPage(string $label, array $other)

Add a staff browse edit page to the menu,



* Visibility: **public**


#### Arguments
* $label **string**
* $other **array**



### addTrackBuilderMenu

    \Gems_Menu_SubMenuItem Gems_Menu_MenuAbstract::addTrackBuilderMenu(string $label, array $other)

Add a Trackbuilder menu tree to the menu



* Visibility: **public**


#### Arguments
* $label **string**
* $other **array**



### applyAcl

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::applyAcl(\Zend_Acl $acl, string $userRole)

Set the visibility of the menu item and any sub items in accordance
with the specified user role.



* Visibility: **protected**


#### Arguments
* $acl **Zend_Acl**
* $userRole **string**



### findItem

    \Gems_Menu_SubMenuItem|null Gems_Menu_MenuAbstract::findItem(\<type> $options, \<type> $findDeep)





* Visibility: **protected**


#### Arguments
* $options **&lt;type&gt;**
* $findDeep **&lt;type&gt;**



### findItemPath

    mixed Gems_Menu_MenuAbstract::findItemPath($options)





* Visibility: **protected**


#### Arguments
* $options **mixed**



### findItems

    mixed Gems_Menu_MenuAbstract::findItems($options, array $results)





* Visibility: **protected**


#### Arguments
* $options **mixed**
* $results **array**



### getChildren

    array Gems_Menu_MenuAbstract::getChildren()





* Visibility: **public**




### hasChildren

    mixed Gems_Menu_MenuAbstract::hasChildren()





* Visibility: **public**




### isTopLevel

    mixed Gems_Menu_MenuAbstract::isTopLevel()





* Visibility: **public**
* This method is **abstract**.




### isVisible

    mixed Gems_Menu_MenuAbstract::isVisible()





* Visibility: **public**
* This method is **abstract**.




### plural

    string Gems_Menu_MenuAbstract::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**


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


#### Arguments
* $activeBranch **array** - &lt;p&gt;Of \Gems_Menu_Menu Abstract items&lt;/p&gt;



### setForChildren

    mixed Gems_Menu_MenuAbstract::setForChildren($key, $value)





* Visibility: **protected**


#### Arguments
* $key **mixed**
* $value **mixed**



### sortByOrder

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::sortByOrder()

Sorts the childeren on their order attribute (instead of the order the were added)



* Visibility: **public**




### sortOrder

    integer Gems_Menu_MenuAbstract::sortOrder(self $aItem, self $bItem)

uasort() function for sortByOrder()



* Visibility: **public**
* This method is **static**.


#### Arguments
* $aItem **self**
* $bItem **self**


