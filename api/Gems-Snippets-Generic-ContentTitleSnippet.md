Gems\Snippets\Generic\ContentTitleSnippet
===============






* Class name: ContentTitleSnippet
* Namespace: Gems\Snippets\Generic
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $contentTitle

    protected string $contentTitle

The title to display



* Visibility: **protected**


### $tagName

    protected string $tagName = 'h3'

Tagname of the HtmlElement to create



* Visibility: **protected**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Generic\ContentTitleSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Generic\ContentTitleSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



