Gems\Snippets\Token\TokenDateSelectorSnippet
===============

Displays a dateSelector




* Class name: TokenDateSelectorSnippet
* Namespace: Gems\Snippets\Token
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $dateSelector

    protected \Gems_Selector_DateSelectorAbstract $dateSelector





* Visibility: **protected**


### $searchData

    protected array $searchData

The raw search data



* Visibility: **protected**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Token\TokenDateSelectorSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Token\TokenDateSelectorSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



