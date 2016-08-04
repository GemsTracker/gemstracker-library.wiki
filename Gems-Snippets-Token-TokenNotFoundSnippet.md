Gems\Snippets\Token\TokenNotFoundSnippet
===============

Token snippet to return when a token snippet is required but the token does not
exist. It displays a message that the token was not found.




* Class name: TokenNotFoundSnippet
* Namespace: Gems\Snippets\Token
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $tokenId

    protected string $tokenId

Optional: id of the selected token to show

Can be derived from $request or $token

* Visibility: **protected**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Token\TokenNotFoundSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


