Gems_Snippets_Respondent_TrafficLightTokenSnippet
===============

Show the track in a different way, ordered by round and group showing
traffic light color indicating the status of a token and uses inline
answer display.

Adds columns to the model and adds extra logic for calc_used_date sorting.


* Class name: Gems_Snippets_Respondent_TrafficLightTokenSnippet
* Namespace: 
* Parent class: [Gems_Snippets_RespondentTokenSnippet](Gems_Snippets_RespondentTokenSnippet.md)





Properties
----------


### $browse

    public boolean $browse = true

Sets pagination on or off.



* Visibility: **public**


### $creator

    public \MUtil_Html_Creator $creator = null





* Visibility: **public**


### $_fixedSort

    protected array $_fixedSort = array('calc_used_date' => SORT_ASC, 'gtr_track_name' => SORT_ASC, 'gto_round_order' => SORT_ASC, 'gto_created' => SORT_ASC)

Set a fixed model sort.

Leading _ means not overwritten by sources.

* Visibility: **protected**


### $_fixedFilter

    protected mixed $_fixedFilter = array()





* Visibility: **protected**


### $_completed

    protected mixed $_completed





* Visibility: **protected**


### $_open

    protected mixed $_open





* Visibility: **protected**


### $_missed

    protected mixed $_missed





* Visibility: **protected**


### $_future

    protected mixed $_future





* Visibility: **protected**


### $_track_completed

    protected mixed $_track_completed





* Visibility: **protected**


### $_track_open

    protected mixed $_track_open





* Visibility: **protected**


### $_track_missed

    protected mixed $_track_missed





* Visibility: **protected**


### $_track_future

    protected mixed $_track_future





* Visibility: **protected**


### $_dateFormat

    protected string $_dateFormat

The display format for the date



* Visibility: **protected**


### $_surveyAnswer

    protected \Gems_Menu_SubMenuItem $_surveyAnswer





* Visibility: **protected**


### $_trackAnswer

    protected \Gems_Menu_SubMenuItem $_trackAnswer





* Visibility: **protected**


### $_trackDelete

    protected \Gems_Menu_SubMenuItem $_trackDelete





* Visibility: **protected**


### $_trackEdit

    protected \Gems_Menu_SubMenuItem $_trackEdit





* Visibility: **protected**


### $_takeSurvey

    protected \Gems_Menu_SubMenuItem $_takeSurvey





* Visibility: **protected**


### $forOtherOrgs

    protected mixed $forOtherOrgs = false

When true: show tokens for all organisations, false: only current organisation, array => those organisations



* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model

A model, not necessarily the token model



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

Required



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Require



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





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


### _initView

    mixed Gems_Snippets_Respondent_TrafficLightTokenSnippet::_initView(\Zend_View $view)

Initialize the view

Make sure the needed javascript is loaded

* Visibility: **protected**


#### Arguments
* $view **Zend_View**



### _isCompleted

    boolean Gems_Snippets_Respondent_TrafficLightTokenSnippet::_isCompleted(array $tokenData)

Copied from \Gems_Token, to save overhead of loading a token just for this check



* Visibility: **protected**


#### Arguments
* $tokenData **array**



### _isMissed

    boolean Gems_Snippets_Respondent_TrafficLightTokenSnippet::_isMissed(array $tokenData)

Are we past the valid until date



* Visibility: **protected**


#### Arguments
* $tokenData **array**



### addToken

    mixed Gems_Snippets_Respondent_TrafficLightTokenSnippet::addToken($tokenData)





* Visibility: **public**


#### Arguments
* $tokenData **mixed**



### afterRegistry

    void Gems_Snippets_ModelTableSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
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



### createModel

    \MUtil_Model_ModelAbstract Gems_Snippets_TokenModelSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_ModelTableSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### finishGroup

    mixed Gems_Snippets_Respondent_TrafficLightTokenSnippet::finishGroup($progressDiv)





* Visibility: **protected**


#### Arguments
* $progressDiv **mixed**



### finishTrack

    mixed Gems_Snippets_Respondent_TrafficLightTokenSnippet::finishTrack($progressDiv)





* Visibility: **protected**


#### Arguments
* $progressDiv **mixed**



### hasHtmlOutput

    boolean Gems_Snippets_RespondentTokenSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Snippets_RespondentTokenSnippet](Gems_Snippets_RespondentTokenSnippet.md)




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



### processFilterAndSort

    mixed Gems_Snippets_RespondentTokenSnippet::processFilterAndSort(\MUtil_Model_ModelAbstract $model)

Overrule to implement snippet specific filtering and sorting.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_RespondentTokenSnippet](Gems_Snippets_RespondentTokenSnippet.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### addTokenLinks

    mixed Gems_Snippets_TokenModelSnippetAbstract::addTokenLinks(\MUtil_Model_Bridge_TableBridge $bridge)





* Visibility: **protected**
* This method is defined by [Gems_Snippets_TokenModelSnippetAbstract](Gems_Snippets_TokenModelSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**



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



### applyTextMarker

    void Gems_Snippets_ModelTableSnippetAbstract::applyTextMarker()

Make sure generic search text results are marked



* Visibility: **protected**
* This method is defined by [Gems_Snippets_ModelTableSnippetAbstract](Gems_Snippets_ModelTableSnippetAbstract.md)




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



