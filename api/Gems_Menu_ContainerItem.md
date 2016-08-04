Gems_Menu_ContainerItem
===============

A container item is one that gathers multiple sub menu
items, but does not have it&#039;s own controller/action pair
but selects the first sub item instead.

Sub menu items "masks" three type of items:
 - plain simple menu items with an controller/action.
 - container items without controller/action taking
   those from their first active child.
- button items with a controller/action

Menu items are displayed when:
- the current user has the correct privilige
- the parameters needed for display are given
- the parameter filter is true or show disabled is on

The parameter values must be supplied when requesting to
draw a menu item. Valid sources for parameter values are:
- \Gems_Menu_ParameterSourceInterface objects
- \Zend_Controller_Request_Abstract objects
- \MUtil_Lazy_RepeatableInterface objects
- array's

Button items are only displayed through toActionLink()


* Class name: Gems_Menu_ContainerItem
* Namespace: 
* Parent class: [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)





Properties
----------


### $_sessionStore

    private \Zend_Session_Namespace $_sessionStore





* Visibility: **private**
* This property is **static**.


### $_hiddenOrgId

    private mixed $_hiddenOrgId





* Visibility: **private**


### $_hiddenParameters

    private mixed $_hiddenParameters





* Visibility: **private**


### $_itemOptions

    private mixed $_itemOptions





* Visibility: **private**


### $_parameters

    private mixed $_parameters = true





* Visibility: **private**


### $_parameterFilter

    private mixed $_parameterFilter





* Visibility: **private**


### $_parent

    private mixed $_parent





* Visibility: **private**


### $_requiredParameters

    private mixed $_requiredParameters





* Visibility: **private**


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


### _getSessionStore

    \Zend_Session_Namespace Gems_Menu_ContainerItem::_getSessionStore($label)





* Visibility: **private**
* This method is **static**.


#### Arguments
* $label **mixed**



### _toNavigationArray

    array Gems_Menu_MenuAbstract::_toNavigationArray(\Gems_Menu_ParameterCollector $source)

Returns a \Zend_Navigation creation array for this menu item, with
sub menu items in 'pages'



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**



### applyAcl

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::applyAcl(\Zend_Acl $acl, string $userRole)

Set the visibility of the menu item and any sub items in accordance
with the specified user role.



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $acl **Zend_Acl**
* $userRole **string**



### setBranchVisible

    \Gems_Menu_MenuAbstract Gems_Menu_MenuAbstract::setBranchVisible(array $activeBranch)

Make sure only the active branch is visible



* Visibility: **protected**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $activeBranch **array** - &lt;p&gt;Of \Gems_Menu_Menu Abstract items&lt;/p&gt;



### __construct

    mixed Gems_Menu_MenuAbstract::__construct(\GemsEscort $escort)





* Visibility: **public**
* This method is defined by [Gems_Menu_MenuAbstract](Gems_Menu_MenuAbstract.md)


#### Arguments
* $escort **[GemsEscort](GemsEscort.md)**



### __toString

    mixed Gems_Menu_SubMenuItem::__toString()





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### _applyParameterFilter

    boolean Gems_Menu_SubMenuItem::_applyParameterFilter(\Gems_Menu_ParameterCollector $source, boolean $raiseConditions, mixed $condition)

Return true when then $source does NOT contain all items in the parameterFilter



* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**
* $raiseConditions **boolean**
* $condition **mixed**



### _applyParameterSource

    mixed Gems_Menu_SubMenuItem::_applyParameterSource(\Gems_Menu_ParameterCollector $source, array $parameters)





* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**
* $parameters **array**



### _applyParameterSources

    boolean Gems_Menu_SubMenuItem::_applyParameterSources(\Gems_Menu_ParameterCollector $source, array $parameters, boolean $raiseConditions)

A function that determines the parameters that this menu item should have using these paramter
sources.



* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)** - &lt;p&gt;A source of parameter values&lt;/p&gt;
* $parameters **array** - &lt;p&gt;A usually empty array of parameters that is filled from the sources&lt;/p&gt;
* $raiseConditions **boolean** - &lt;p&gt;When true, no lazyness is returned&lt;/p&gt;



### _toHRef

    \MUtil_Html_HrefArrayAttribute Gems_Menu_SubMenuItem::_toHRef(\Gems_Menu_ParameterCollector $source, boolean $condition)

Generate a hrf attribute using these sources



* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)** - &lt;p&gt;A parameter source collection&lt;/p&gt;
* $condition **boolean** - &lt;p&gt;When true the system may create a Lazy condition for the url&lt;/p&gt;



### _toLi

    mixed Gems_Menu_SubMenuItem::_toLi(\Gems_Menu_ParameterCollector $source)





* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**



### _toRouteArray

    mixed Gems_Menu_SubMenuItem::_toRouteArray(\Gems_Menu_ParameterCollector $source)





* Visibility: **protected**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $source **[Gems_Menu_ParameterCollector](Gems_Menu_ParameterCollector.md)**



### addAction

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addAction(string $label, string $privilege, string $action, array $other)

Add an action to the current subMenuItem



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item&lt;/p&gt;
* $privilege **string** - &lt;p&gt;The privilege for the item&lt;/p&gt;
* $action **string** - &lt;p&gt;The name of the action&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addActionButton

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addActionButton(string $label, string $privilege, string $action, array $other)

Add a button only action to the current subMenuItem



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $label **string** - &lt;p&gt;The label to display for the menu item&lt;/p&gt;
* $privilege **string** - &lt;p&gt;The privilege for the item&lt;/p&gt;
* $action **string** - &lt;p&gt;The name of the action&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addAutofilterAction

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addAutofilterAction()

Add invisible autofilet action to the current subMenuItem



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### addCreateAction

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addCreateAction(string $privilege, array $other)

Add an "Create new" action to the current subMenuItem



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $privilege **string** - &lt;p&gt;The privilege for the item, defaults to parent + .create when not specified&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addDeReactivateAction

    array Gems_Menu_SubMenuItem::addDeReactivateAction(string $checkField, string $deactivateOn, string $reactivateOn, array $otherDeact, array $otherReact)

Add a standard deactivate action and optional reactivate action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $checkField **string** - &lt;p&gt;The name of the field to filter on for deactivation&lt;/p&gt;
* $deactivateOn **string** - &lt;p&gt;The value to check against for deactivation, no menu item when null&lt;/p&gt;
* $reactivateOn **string** - &lt;p&gt;The value to check against for reactivation, no menu item when null&lt;/p&gt;
* $otherDeact **array** - &lt;p&gt;Array of extra options for deactivate item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;,
&#039;icon&#039;, &#039;privilege&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;.&lt;/p&gt;
* $otherReact **array** - &lt;p&gt;Array of extra options for reactivate item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;,
&#039;icon&#039;, &#039;privilege&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;.&lt;/p&gt;



### addDeleteAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addDeleteAction(string $privilege, array $other)

Add a standard delete action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $privilege **string** - &lt;p&gt;A privilege name, defaults to parent + .delete when not specified&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;,
target&#039;, &#039;type&#039;, &#039;button_only&#039;.&lt;/p&gt;



### addEditAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addEditAction(string $privilege, array $other)

Add a standard edit action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $privilege **string** - &lt;p&gt;A privilege name, defaults to parent + .edit when not specified&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addExcelAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addExcelAction()

Add a standard edit action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### addExportAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addExportAction()

Add a standard edit action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### addHiddenParameter

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addHiddenParameter(string $name, mixed $value)

Add parameter values that should not show in the url but that
must be added to the request when this menu item is current.



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of parameter&lt;/p&gt;
* $value **mixed**



### addImportAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addImportAction(string $privilege, array $other)

Add a standard import action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $privilege **string** - &lt;p&gt;A privilege name, defaults to parent + .import  when not specified&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### addNamedParameters

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::addNamedParameters(mixed $arrayOrKey1, $altName1)

Add required parameters - shown in the url - for this
menu item.

Numeric array keys are changed into the same string as the
array value.

* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed** - &lt;p&gt;\MUtil_Ra::pairs named array&lt;/p&gt;
* $altName1 **mixed**



### addOptionalParameters

    mixed Gems_Menu_SubMenuItem::addOptionalParameters($arrayOrKey1, $altName1)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed**
* $altName1 **mixed**



### addParameterFilter

    mixed Gems_Menu_SubMenuItem::addParameterFilter($arrayOrKey1, $value1)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed**
* $value1 **mixed**



### addParameters

    mixed Gems_Menu_SubMenuItem::addParameters($arrayOrKey1, $key2)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed**
* $key2 **mixed**



### addPdfButton

    mixed Gems_Menu_SubMenuItem::addPdfButton($label, $privilege, $controller, $action, array $other)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $label **mixed**
* $privilege **mixed**
* $controller **mixed**
* $action **mixed**
* $other **array**



### addShowAction

    \Gems_Menu_SubmenuItem Gems_Menu_SubMenuItem::addShowAction(string $privilege, array $other)

Add a standard show action to the current menu item



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $privilege **string** - &lt;p&gt;A privilege name, defaults to parent + .show when not specified&lt;/p&gt;
* $other **array** - &lt;p&gt;Array of extra options for this item, e.g. &#039;visible&#039;, &#039;allowed&#039;, &#039;class&#039;, &#039;icon&#039;, &#039;target&#039;, &#039;type&#039;, &#039;button_only&#039;&lt;/p&gt;



### applyHiddenParameters

    mixed Gems_Menu_SubMenuItem::applyHiddenParameters(\Zend_Controller_Request_Abstract $request, \Gems_Menu_ParameterSource $source)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### applyToRequest

    mixed Gems_Menu_SubMenuItem::applyToRequest(\Zend_Controller_Request_Abstract $request)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### check

    mixed Gems_Menu_SubMenuItem::check(array $options)





* Visibility: **private**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $options **array**



### checkParameterFilter

    boolean Gems_Menu_SubMenuItem::checkParameterFilter(mixed $arrayOrKey1, mixed $value1)

Check if a menu item contains these parameter settings



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed** - &lt;p&gt;\MUtil_Ra:pairs() name =&gt; value argument pairs&lt;/p&gt;
* $value1 **mixed** - &lt;p&gt;The value should be identical or when null, should not exist or be null&lt;/p&gt;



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



### get

    mixed Gems_Menu_SubMenuItem::get($key, $default)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $key **mixed**
* $default **mixed**



### getParameters

    mixed Gems_Menu_SubMenuItem::getParameters()





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### getParent

    \Gems_Menu_MenuAbstract Gems_Menu_SubMenuItem::getParent()





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### has

    boolean Gems_Menu_SubMenuItem::has(string $key)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $key **string**



### is

    mixed Gems_Menu_SubMenuItem::is($key, $value)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $key **mixed**
* $value **mixed**



### isAllowed

    boolean Gems_Menu_SubMenuItem::isAllowed()

True when allowed



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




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




### notSet

    mixed Gems_Menu_SubMenuItem::notSet($key_args)





* Visibility: **protected**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $key_args **mixed**



### removeParameters

    mixed Gems_Menu_SubMenuItem::removeParameters()





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)




### set

    mixed Gems_Menu_SubMenuItem::set($key, $value)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $key **mixed**
* $value **mixed**



### setHiddenOrgId

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::setHiddenOrgId(\type $orgId)

Set the organization id of the org parameter that can remain hidden.



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $orgId **type**



### setModelParameters

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::setModelParameters(integer $idCount)

Defines the number of named parameters using the model naming
convention: id=x or id1=x id2=y



* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $idCount **integer** - &lt;p&gt;The number of parameters to define&lt;/p&gt;



### setNamedParameters

    \Gems_Menu_SubMenuItem Gems_Menu_SubMenuItem::setNamedParameters(mixed $arrayOrKey1, mixed $key2)

Set the required parameters - shown in the url - for this
menu item.

Numeric array keys are changed into the same string as the
array value.

* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed** - &lt;p&gt;\MUtil_Ra::pairs named array&lt;/p&gt;
* $key2 **mixed**



### setParameterFilter

    mixed Gems_Menu_SubMenuItem::setParameterFilter($arrayOrKey1, $value1)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $arrayOrKey1 **mixed**
* $value1 **mixed**



### toActionLink

    \MUtil_Html_AElement Gems_Menu_SubMenuItem::toActionLink($parameterOrLabelSources_args)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $parameterOrLabelSources_args **mixed**



### toActionLinkLower

    \MUtil_Html_AElement Gems_Menu_SubMenuItem::toActionLinkLower(mixed $parameterSources_args)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $parameterSources_args **mixed**



### toHRefAttribute

    \MUtil_Html_HrefArrayAttribute Gems_Menu_SubMenuItem::toHRefAttribute(mixed $parameterSources_args)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $parameterSources_args **mixed**



### toRouteUrl

    mixed Gems_Menu_SubMenuItem::toRouteUrl($parameterSources_args)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
* $parameterSources_args **mixed**



### toUl

    mixed Gems_Menu_SubMenuItem::toUl($actionController)





* Visibility: **public**
* This method is defined by [Gems_Menu_SubMenuItem](Gems_Menu_SubMenuItem.md)


#### Arguments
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


