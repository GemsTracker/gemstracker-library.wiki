Gems\Snippets\Organization\ChooseOrganizationSnippet
===============






* Class name: ChooseOrganizationSnippet
* Namespace: Gems\Snippets\Organization
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems\Snippets\Organization\ChooseOrganizationSnippet::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Organization\ChooseOrganizationSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


