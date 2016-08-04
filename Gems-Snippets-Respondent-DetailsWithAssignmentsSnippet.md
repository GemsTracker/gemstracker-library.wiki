Gems\Snippets\Respondent\DetailsWithAssignmentsSnippet
===============

Displays a respondent&#039;s details with assigned surveys and tracks in extra columns.




* Class name: DetailsWithAssignmentsSnippet
* Namespace: Gems\Snippets\Respondent
* Parent class: [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)





Properties
----------


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $buttons

    protected array $buttons

Optional: array of buttons



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $model

    protected \Gems_Model_RespondentModel $model





* Visibility: **protected**


### $onclick

    protected \MUtil_Html_HrefArrayAttribute $onclick

Optional: href for onclick



* Visibility: **protected**


### $repeater

    protected \MUtil_Lazy_RepeatableInterface $repeater

Optional: repeater respondent data



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

Optional



* Visibility: **protected**


### $showButtons

    protected boolean $showButtons = true

Optional: set display of buttons on or off



* Visibility: **protected**


### $showConsentWarning

    protected boolean $showConsentWarning = true

Show a warning if informed consent has not been set



* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


Methods
-------


### addTableCells

    void Gems_Snippets_RespondentDetailSnippetAbstract::addTableCells(\MUtil_Model_Bridge_VerticalTableBridge $bridge)

Place to set the data to display



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**



### addButtons

    void Gems_Snippets_RespondentDetailSnippetAbstract::addButtons(\MUtil_Model_Bridge_VerticalTableBridge $bridge)





* Visibility: **protected**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**



### addOnClick

    void Gems_Snippets_RespondentDetailSnippetAbstract::addOnClick(\MUtil_Model_Bridge_VerticalTableBridge $bridge)





* Visibility: **protected**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**



### checkConsent

    mixed Gems_Snippets_RespondentDetailSnippetAbstract::checkConsent(string $consent)

Check if we have the 'Unknown' consent, and present a warning. The project default consent is
normally 'Unknown' but this can be overruled in project.ini so checking for default is not right



* Visibility: **public**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $consent **string**



### getCaption

    string Gems_Snippets_RespondentDetailSnippetAbstract::getCaption(boolean $onlyNotCurrent)

Returns the caption for this table



* Visibility: **protected**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $onlyNotCurrent **boolean** - &lt;p&gt;Only return a string when the organization is different&lt;/p&gt;



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_RespondentDetailSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems_Snippets_RespondentDetailSnippetAbstract::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Snippets_RespondentDetailSnippetAbstract](Gems_Snippets_RespondentDetailSnippetAbstract.md)




### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_MenuSnippetAbstract::findMenuItem(string $controller, string $action)





* Visibility: **public**
* This method is defined by [Gems_Snippets_MenuSnippetAbstract](Gems_Snippets_MenuSnippetAbstract.md)


#### Arguments
* $controller **string**
* $action **string**


