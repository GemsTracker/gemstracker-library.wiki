Gems\Snippets\Tracker\TrackTokenOverviewSnippet
===============

Snippet for showing the all tokens for a single track for a single patient

A snippet is a piece of html output that is reused on multiple places in the code.

Variables are intialized using the \MUtil_Registry_TargetInterface mechanism.


* Class name: TrackTokenOverviewSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)





Properties
----------


### $_fixedFilter

    protected array $_fixedFilter = array('gro_active = 1 OR gro_active IS NULL', 'gsu_active' => 1)

Set a fixed model sort.

Leading _ means not overwritten by sources.

* Visibility: **protected**


### $_fixedSort

    protected array $_fixedSort = array('gto_round_order' => SORT_ASC, 'gto_created' => SORT_ASC)

Set a fixed model sort.

Leading _ means not overwritten by sources.

* Visibility: **protected**


### $respondentTrackId

    protected integer $respondentTrackId

The respondent2track ID



* Visibility: **protected**


### $trackData

    protected array $trackData

Optional: the display data of the track shown



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model

A model, not necessarily the token model



* Visibility: **protected**


### $class

    protected string $class = 'browser table'

Shortfix to add class attribute



* Visibility: **protected**


### $containingId

    protected string $containingId





* Visibility: **protected**


### $defaultSearchData

    protected \array() $defaultSearchData = array()

The default search data to use.



* Visibility: **protected**


### $keyboard

    public boolean $keyboard = false

Use keyboard to select row



* Visibility: **public**


### $keyboardUsed

    public boolean $keyboardUsed = false

Make sure the keyboard id is used only once



* Visibility: **public**
* This property is **static**.


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $menuActionController

    public array $menuActionController = null

The default controller for menu actions, if null the current controller is used.



* Visibility: **public**


### $menuEditActions

    public array $menuEditActions = array('edit')

Menu actions to show in Edit box.

If controller is numeric $menuActionController is used, otherwise
the key specifies the controller.

* Visibility: **public**


### $menuShowActions

    public array $menuShowActions = array('show')

Menu actions to show in Show box.

If controller is numeric $menuActionController is used, otherwise
the key specifies the controller.

* Visibility: **public**


### $showMenu

    protected boolean $showMenu = true

Option to manually diasable the menu



* Visibility: **protected**


### $sortParamAsc

    protected string $sortParamAsc = 'asrt'

The $request param that stores the ascending sort



* Visibility: **protected**


### $sortParamDesc

    protected string $sortParamDesc = 'dsrt'

The $request param that stores the descending sort



* Visibility: **protected**


Methods
-------


### addBrowseTableColumns

    void Gems_Snippets_ModelTableSnippetAbstract::addBrowseTableColumns(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds columns from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $model **MUtil_Model_ModelAbstract**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelTableSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Tracker\TrackTokenOverviewSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### processFilterAndSort

    mixed Gems\Snippets\Tracker\TrackTokenOverviewSnippet::processFilterAndSort(\MUtil_Model_ModelAbstract $model)

Overrule to implement snippet specific filtering and sorting.



* Visibility: **protected**


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### addTokenLinks

    mixed Gems_Snippets_TokenModelSnippetAbstract::addTokenLinks(\MUtil_Model_Bridge_TableBridge $bridge)





* Visibility: **protected**
* This method is defined by [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**



### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_TokenModelSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)




### sortCalcDateCheck

    mixed Gems_Snippets_TokenModelSnippetAbstract::sortCalcDateCheck(\MUtil_Model_ModelAbstract $model)

calc_used_date has special sort, see bugs 108 and 127



* Visibility: **protected**
* This method is defined by [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### addPaginator

    mixed Gems_Snippets_ModelTableSnippetAbstract::addPaginator(\MUtil_Html_TableElement $table, \Zend_Paginator $paginator)

Add the paginator panel to the table.

Only called when $this->browse is true. Overrule this function
to define your own method.

$param \Zend_Paginator $paginator

* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $table **MUtil_Html_TableElement**
* $paginator **Zend_Paginator**



### afterRegistry

    void Gems_Snippets_ModelTableSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




### applyTextMarker

    void Gems_Snippets_ModelTableSnippetAbstract::applyTextMarker()

Make sure generic search text results are marked



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




### createMenuLink

    \MUtil_Html_AElement Gems_Snippets_ModelTableSnippetAbstract::createMenuLink(mixed $parameterSource, string $controller, string $action, string $label)





* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $parameterSource **mixed**
* $controller **string**
* $action **string**
* $label **string**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelTableSnippetAbstract::findMenuItem(string $defaultController, string|array $actions)

Finds a specific active menu item



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $defaultController **string**
* $actions **string|array**



### findMenuItems

    array Gems_Snippets_ModelTableSnippetAbstract::findMenuItems(string $defaultController, string|array $actions)

Finds a specific active menu item



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $defaultController **string**
* $actions **string|array**



### getEditMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelTableSnippetAbstract::getEditMenuItem()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




### getEditMenuItems

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelTableSnippetAbstract::getEditMenuItems()

Returns an edit menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




### getShowMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelTableSnippetAbstract::getShowMenuItem()

Returns a show menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




### getShowMenuItems

    \Gems_Menu_SubMenuItem Gems_Snippets_ModelTableSnippetAbstract::getShowMenuItems()

Returns a show menu item, if access is allowed by privileges



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)



