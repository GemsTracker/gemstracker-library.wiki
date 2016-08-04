Gems\Snippets\Tracker\SingleSurveyAvailableTracksSnippet
===============

Adds Gems specific display details and helper functions:

Items set are:
- Display class: 'browser'

Extra helpers are:
- Keyboard access: $this->keyboard & getHtmlOutput()
- Menu helpers:    $this->menu, findMenuItem()
- Sort parameters: $sortParamAsc & $sortParamDesc


* Class name: SingleSurveyAvailableTracksSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: [Gems\Snippets\Tracker\AvailableTracksSnippet](Gems-Snippets-Tracker-AvailableTracksSnippet.md)





Properties
----------


### $multiTracks

    protected boolean $multiTracks = true

Are we working in a multi tracks environment?



* Visibility: **protected**


### $respondentTrack

    protected \Gems_Tracker_RespondentTrack $respondentTrack

The respondent2track



* Visibility: **protected**


### $_fixedFilter

    protected array $_fixedFilter = array('gtr_active' => 1, 'gtr_date_start <= CURRENT_DATE', '(gtr_date_until IS NULL OR gtr_date_until >= CURRENT_DATE)')

Set a fixed model filter.

Leading _ means not overwritten by sources.

* Visibility: **protected**


### $_fixedSort

    protected array $_fixedSort = array('gtr_track_name' => SORT_ASC, 'gtr_date_start' => SORT_ASC)

Set a fixed model sort.

Leading _ means not overwritten by sources.

* Visibility: **protected**


### $browse

    public boolean $browse = false

Sets pagination on or off.



* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

The respondent



* Visibility: **protected**


### $util

    protected \Gems_Util $util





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


### createModel

    \MUtil_Model_ModelAbstract Gems\Snippets\Tracker\AvailableTracksSnippet::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems\Snippets\Tracker\AvailableTracksSnippet](Gems-Snippets-Tracker-AvailableTracksSnippet.md)




### hasHtmlOutput

    boolean Gems\Snippets\Tracker\SingleSurveyAvailableTracksSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### afterRegistry

    void Gems_Snippets_ModelTableSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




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




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelTableSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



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



