Gems\Snippets\Token\OverviewSearchSnippet
===============

Display a search form that selects on typed text only




* Class name: OverviewSearchSnippet
* Namespace: Gems\Snippets\Token
* Parent class: [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)



Constants
----------


### PERIOD_DATE_USED

    const PERIOD_DATE_USED = 'dateused'





Properties
----------


### $periodSelector

    protected boolean $periodSelector = true

Display the period selector



* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $multiTracks

    protected boolean $multiTracks = true





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $defaultSearchData

    protected \array() $defaultSearchData = array()

The default search data to use.



* Visibility: **protected**


### $containingId

    protected string $containingId





* Visibility: **protected**


### $dateFormat

    protected string $dateFormat

Optional string format for date



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


### $requestCache

    public \Gems_Util_RequestCache $requestCache

Optional, otherwise created from $util



* Visibility: **public**


### $searchData

    protected array $searchData = false





* Visibility: **protected**


### $searchButtonId

    protected string $searchButtonId = 'AUTO_SEARCH_TEXT_BUTTON'





* Visibility: **protected**


Methods
-------


### getAutoSearchElements

    array Gems_Snippets_AutosearchFormSnippet::getAutoSearchElements(array $data)

Returns a text element for autosearch. Can be overruled.

The form / html elements to search on. Elements can be grouped by inserting null's between them.
That creates a distinct group of elements

* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAllCreators

    mixed Gems\Snippets\Token\PlanSearchSnippet::getAllCreators(array $allowedOrgs, array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $allowedOrgs **array**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAllGroups

    mixed Gems\Snippets\Token\PlanSearchSnippet::getAllGroups(string $orgWhere, array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $orgWhere **string**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAllTrackRounds

    mixed Gems\Snippets\Token\PlanSearchSnippet::getAllTrackRounds(string $orgWhere, array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $orgWhere **string**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAllTrackTypes

    mixed Gems\Snippets\Token\PlanSearchSnippet::getAllTrackTypes(string $orgWhere, array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $orgWhere **string**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAllSurveys

    mixed Gems\Snippets\Token\PlanSearchSnippet::getAllSurveys(string $orgWhere, array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $orgWhere **string**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getOrganizationList

    array Gems\Snippets\Token\PlanSearchSnippet::getOrganizationList(array $data)





* Visibility: **protected**
* This method is defined by [Gems\Snippets\Token\PlanSearchSnippet](Gems-Snippets-Token-PlanSearchSnippet.md)


#### Arguments
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### _addPeriodSelectors

    mixed Gems_Snippets_AutosearchFormSnippet::_addPeriodSelectors(array $elements, mixed $dates, string $defaultDate, integer $switchToSelect)

Generate two date selectors and - depending on the number of $dates passed -
either a hidden element containing the field name or an radio button or
dropdown selector for the type of date to use.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $elements **array** - &lt;p&gt;Search element array to which the element are added.&lt;/p&gt;
* $dates **mixed** - &lt;p&gt;A string fieldName to use or an array of fieldName =&gt; Label&lt;/p&gt;
* $defaultDate **string** - &lt;p&gt;Optional element, otherwise first is used.&lt;/p&gt;
* $switchToSelect **integer** - &lt;p&gt;The number of dates where this function should switch to select display&lt;/p&gt;



### _createCheckboxElement

    \Zend_Form_Element_Checkbox Gems_Snippets_AutosearchFormSnippet::_createCheckboxElement(string $name, string $label)

Creates a \Zend_Form_Element_Select

If $options is a string it is assumed to contain an SQL statement.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of the element&lt;/p&gt;
* $label **string** - &lt;p&gt;Label for element&lt;/p&gt;



### _createMultiElement

    \Zend_Form_Element_Multi Gems_Snippets_AutosearchFormSnippet::_createMultiElement(string $class, string $name, string|array $options, string $empty)

Creates a \Zend_Form_Element_Select

If $options is a string it is assumed to contain an SQL statement.

* Visibility: **private**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $class **string** - &lt;p&gt;Name of the class to use&lt;/p&gt;
* $name **string** - &lt;p&gt;Name of the select element&lt;/p&gt;
* $options **string|array** - &lt;p&gt;Can be a SQL select string or key/value array of options&lt;/p&gt;
* $empty **string** - &lt;p&gt;Text to display for the empty selector&lt;/p&gt;



### _createRadioElement

    \Zend_Form_Element_Radio Gems_Snippets_AutosearchFormSnippet::_createRadioElement(string $name, string|array $options, string $empty)

Creates a \Zend_Form_Element_Select

If $options is a string it is assumed to contain an SQL statement.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of the select element&lt;/p&gt;
* $options **string|array** - &lt;p&gt;Can be a SQL select string or key/value array of options&lt;/p&gt;
* $empty **string** - &lt;p&gt;Text to display for the empty selector&lt;/p&gt;



### _createSelectElement

    \Zend_Form_Element_Select Gems_Snippets_AutosearchFormSnippet::_createSelectElement(string $name, string|array $options, string $empty)

Creates a \Zend_Form_Element_Select

If $options is a string it is assumed to contain an SQL statement.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of the select element&lt;/p&gt;
* $options **string|array** - &lt;p&gt;Can be a SQL select string or key/value array of options&lt;/p&gt;
* $empty **string** - &lt;p&gt;Text to display for the empty selector&lt;/p&gt;



### afterRegistry

    void Gems_Snippets_AutosearchFormSnippet::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)




### createForm

    \Gems_Form Gems_Snippets_AutosearchFormSnippet::createForm(array $options)

Creates the form itself



* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $options **array**



### getAutoSearchForm

    \Gems_Form|null Gems_Snippets_AutosearchFormSnippet::getAutoSearchForm()

Creates an autosearch form for indexAction.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)




### getAutoSearchHref

    string Gems_Snippets_AutosearchFormSnippet::getAutoSearchHref()





* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)




### getAutoSearchReset

    \Zend_Form_Element_Html Gems_Snippets_AutosearchFormSnippet::getAutoSearchReset()

Creates a reset button for the search form



* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)




### getAutoSearchSubmit

    \Zend_Form_Element_Submit Gems_Snippets_AutosearchFormSnippet::getAutoSearchSubmit()

Creates a submit button



* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_AutosearchFormSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getPeriodFilter

    string Gems_Snippets_AutosearchFormSnippet::getPeriodFilter(array $filter, \Zend_Db_Adapter_Abstract $db, $inFormat, $outFormat)

Helper function to generate a period query string



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)


#### Arguments
* $filter **array** - &lt;p&gt;A filter array or $request-&gt;getParams()&lt;/p&gt;
* $db **Zend_Db_Adapter_Abstract**
* $inFormat **mixed** - &lt;p&gt;Optional format to use for date when reading&lt;/p&gt;
* $outFormat **mixed** - &lt;p&gt;Optional format to use for date in query&lt;/p&gt;



### getSearchData

    array Gems_Snippets_AutosearchFormSnippet::getSearchData()





* Visibility: **protected**
* This method is defined by [Gems_Snippets_AutosearchFormSnippet](Gems_Snippets_AutosearchFormSnippet.md)



