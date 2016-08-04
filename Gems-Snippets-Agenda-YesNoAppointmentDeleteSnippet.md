Gems\Snippets\Agenda\YesNoAppointmentDeleteSnippet
===============

Ask Yes/No conformation for deletion and deletes item when confirmed.

Can be used for other uses than delete by overriding performAction().

This class is not in the standard snippet loading directories and does not follow
their naming conventions, but exists only to make it simple to extend this class
for a specific implementation.


* Class name: YesNoAppointmentDeleteSnippet
* Namespace: Gems\Snippets\Agenda
* Parent class: [Gems_Snippets_ModelItemYesNoDeleteSnippetGeneric](Gems_Snippets_ModelItemYesNoDeleteSnippetGeneric.md)





Properties
----------


### $deleteAction

    protected string $deleteAction = 'show'

The action to go to when the user clicks 'Yes' and the data is deleted.

If you want to change to another controller you'll have to code it.

* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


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


### setAfterDeleteRoute

    \MUtil_Snippets_ModelYesNoDeleteSnippetAbstract Gems\Snippets\Agenda\YesNoAppointmentDeleteSnippet::setAfterDeleteRoute()

Set what to do when the form is 'finished'.



* Visibility: **protected**




### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_ModelItemYesNoDeleteSnippetGeneric::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetGeneric](Gems_Snippets_ModelItemYesNoDeleteSnippetGeneric.md)




### addShowTableRows

    void Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::findMenuItem(string $controller, string $action)

Finds a specific active menu item



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)


#### Arguments
* $controller **string**
* $action **string**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::getTitle()

An optional title for the head of the page.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)




### setShowTableFooter

    void Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract::setShowTableFooter(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Set the footer of the browse table.

Overrule this function to set the header differently, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract](Gems_Snippets_ModelItemYesNoDeleteSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**


