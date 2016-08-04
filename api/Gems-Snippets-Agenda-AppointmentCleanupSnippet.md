Gems\Snippets\Agenda\AppointmentCleanupSnippet
===============

Displays each fields of a single item in a model in a row in a Html table
the model set through the $model snippet parameter.

If you want to use this class "as is" use the 'Generic_ModelItemTableSnippet' snippet.

This class is not in the standard snippet loading directories and does not follow
their naming conventions, but exists only to make it simple to extend this class
for a specific implementation.


* Class name: AppointmentCleanupSnippet
* Namespace: Gems\Snippets\Agenda
* Parent class: [Gems_Snippets_ModelItemTableSnippetGeneric](Gems_Snippets_ModelItemTableSnippetGeneric.md)





Properties
----------


### $abortAction

    protected string $abortAction = 'show'

The action to go to when the user clicks 'No'.

If you want to change to another controller you'll have to code it.

* Visibility: **protected**


### $afterSaveRouteUrl

    protected mixed $afterSaveRouteUrl





* Visibility: **protected**


### $bridgeMode

    protected integer $bridgeMode = \MUtil_Model_Bridge_BridgeAbstract::MODE_SINGLE_ROW

One of the \MUtil_Model_Bridge_BridgeAbstract MODE constants



* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $class

    protected string $class = 'displayer table'

Shortfix to add class attribute



* Visibility: **protected**


### $cleanupAction

    protected string $cleanupAction = 'show'

The action to go to when the user clicks 'Yes' and the data is deleted.

If you want to change to another controller you'll have to code it.

* Visibility: **protected**


### $confirmParameter

    protected string $confirmParameter = 'confirmed'

The request parameter used to store the confirmation



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $filterOn

    protected string $filterOn





* Visibility: **protected**


### $filterWhen

    protected string $filterWhen





* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


### $addOnclickEdit

    protected boolean $addOnclickEdit = true

Edit the item when it is clicked (provided the user has the right)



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


### getRedirectRoute

    mixed Gems\Snippets\Agenda\AppointmentCleanupSnippet::getRedirectRoute()

When hasHtmlOutput() is false a snippet user should check
for a redirectRoute.

When hasHtmlOutput() is true this functions should not be called.

* Visibility: **public**




### getWhere

    string Gems\Snippets\Agenda\AppointmentCleanupSnippet::getWhere()

Get the appointment where for this snippet



* Visibility: **protected**




### hasHtmlOutput

    boolean Gems\Snippets\Agenda\AppointmentCleanupSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### performAction

    mixed Gems\Snippets\Agenda\AppointmentCleanupSnippet::performAction()

Overrule this function if you want to perform a different
action than deleting when the user choose 'yes'.



* Visibility: **protected**




### setAfterCleanupRoute

    mixed Gems\Snippets\Agenda\AppointmentCleanupSnippet::setAfterCleanupRoute()

Set what to do when the form is 'finished'.



* Visibility: **protected**




### setShowTableFooter

    void Gems_Snippets_ModelItemTableSnippetAbstract::setShowTableFooter(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Set the footer of the browse table.

Overrule this function to set the header differently, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_ModelItemTableSnippetGeneric::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetGeneric](Gems_Snippets_ModelItemTableSnippetGeneric.md)




### addShowTableRows

    void Gems_Snippets_ModelItemTableSnippetAbstract::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemTableSnippetAbstract::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)


#### Arguments
* $controller **string**
* $action **string**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemTableSnippetAbstract::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelItemTableSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems_Snippets_ModelItemTableSnippetAbstract::getTitle()

An optional title for the head of the page.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemTableSnippetAbstract](Gems_Snippets_ModelItemTableSnippetAbstract.md)



