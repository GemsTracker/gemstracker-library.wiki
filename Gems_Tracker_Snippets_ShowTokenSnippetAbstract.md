Gems_Tracker_Snippets_ShowTokenSnippetAbstract
===============

Generic extension for displaying tokens




* Class name: Gems_Tracker_Snippets_ShowTokenSnippetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Snippets_ModelVerticalTableSnippetAbstract





Properties
----------


### $class

    protected string $class = 'displayer table table-bordered table-condensed'

Shortfix to add class attribute



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

Optional: $request or $tokenData must be set

The display data of the token shown

* Visibility: **protected**


### $tokenId

    protected string $tokenId

Optional: id of the selected token to show

Can be derived from $request or $token

* Visibility: **protected**


### $useFakeForm

    protected boolean $useFakeForm = true

Show the token in an mini form for cut & paste.

But only when the token is not answered.

* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowTokenSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### createModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Snippets_ShowTokenSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Tracker_Snippets_ShowTokenSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTitle

    string Gems_Tracker_Snippets_ShowTokenSnippetAbstract::getTitle()





* Visibility: **protected**
* This method is **abstract**.




### hasHtmlOutput

    boolean Gems_Tracker_Snippets_ShowTokenSnippetAbstract::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### makeFakeForm

    \Gems_Form Gems_Tracker_Snippets_ShowTokenSnippetAbstract::makeFakeForm(string $value)

Creates a fake form so that it is (slightly) easier to
copy and paste a token.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **string** - &lt;p&gt;Gems token value&lt;/p&gt;


