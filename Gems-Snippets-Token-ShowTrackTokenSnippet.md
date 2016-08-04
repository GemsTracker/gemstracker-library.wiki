Gems\Snippets\Token\ShowTrackTokenSnippet
===============

Display snippet for standard track tokens




* Class name: ShowTrackTokenSnippet
* Namespace: Gems\Snippets\Token
* Parent class: [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)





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


### addShowTableRows

    void Gems\Snippets\Token\ShowTrackTokenSnippet::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### getMenuList

    \Gems_Menu_MenuList Gems\Snippets\Token\ShowTrackTokenSnippet::getMenuList()





* Visibility: **protected**




### getTitle

    string Gems_Tracker_Snippets_ShowTokenSnippetAbstract::getTitle()





* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)




### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowTokenSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)




### createModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Snippets_ShowTokenSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Tracker_Snippets_ShowTokenSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems_Tracker_Snippets_ShowTokenSnippetAbstract::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)




### makeFakeForm

    \Gems_Form Gems_Tracker_Snippets_ShowTokenSnippetAbstract::makeFakeForm(string $value)

Creates a fake form so that it is (slightly) easier to
copy and paste a token.



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Tracker_Snippets_ShowTokenSnippetAbstract](Gems_Tracker_Snippets_ShowTokenSnippetAbstract.md)


#### Arguments
* $value **string** - &lt;p&gt;Gems token value&lt;/p&gt;


