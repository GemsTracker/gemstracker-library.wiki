Gems\Snippets\Tracker\Fields\FieldsTitleSnippet
===============






* Class name: FieldsTitleSnippet
* Namespace: Gems\Snippets\Tracker\Fields
* Parent class: [Gems\Snippets\Generic\ContentTitleSnippet](Gems-Snippets-Generic-ContentTitleSnippet.md)





Properties
----------


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine

Required: the engine of the current track



* Visibility: **protected**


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


### afterRegistry

    void Gems\Snippets\Tracker\Fields\FieldsTitleSnippet::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems\Snippets\Tracker\Fields\FieldsTitleSnippet::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Generic\ContentTitleSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems\Snippets\Generic\ContentTitleSnippet](Gems-Snippets-Generic-ContentTitleSnippet.md)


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
* This method is defined by [Gems\Snippets\Generic\ContentTitleSnippet](Gems-Snippets-Generic-ContentTitleSnippet.md)



