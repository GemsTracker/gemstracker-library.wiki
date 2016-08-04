Gems\Snippets\Export\ExportSurveysFormSnippet
===============






* Class name: ExportSurveysFormSnippet
* Namespace: Gems\Snippets\Export
* Parent class: MUtil_Snippets_SnippetAbstract



Constants
----------


### NoRound

    const NoRound = '-1'





Properties
----------


### $dateFormat

    protected string $dateFormat

Optional string format for date



* Visibility: **protected**


### $currentUser

    public mixed $currentUser





* Visibility: **public**


### $form

    protected mixed $form





* Visibility: **protected**


### $loader

    public mixed $loader





* Visibility: **public**


### $request

    public mixed $request





* Visibility: **public**


### $util

    public mixed $util





* Visibility: **public**


Methods
-------


### getHtmlOutput

    mixed Gems\Snippets\Export\ExportSurveysFormSnippet::getHtmlOutput(\Zend_View_Abstract $view)





* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract**



### getPeriodSelectors

    mixed Gems\Snippets\Export\ExportSurveysFormSnippet::getPeriodSelectors(mixed $dates, string $defaultDate, integer $switchToSelect)

Generate two date selectors and - depending on the number of $dates passed -
either a hidden element containing the field name or an radio button or
dropdown selector for the type of date to use.



* Visibility: **protected**


#### Arguments
* $dates **mixed** - &lt;p&gt;A string fieldName to use or an array of fieldName =&gt; Label&lt;/p&gt;
* $defaultDate **string** - &lt;p&gt;Optional element, otherwise first is used.&lt;/p&gt;
* $switchToSelect **integer** - &lt;p&gt;The number of dates where this function should switch to select display&lt;/p&gt;


