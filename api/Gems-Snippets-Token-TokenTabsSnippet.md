Gems\Snippets\Token\TokenTabsSnippet
===============

Respondent token filter tabs

Abstract class for quickly creating a tabbed bar, or rather a div that contains a number
of links, adding specific classes for display.

A snippet is a piece of html output that is reused on multiple places in the code.

Variables are intialized using the \MUtil_Registry_TargetInterface mechanism.


* Class name: TokenTabsSnippet
* Namespace: Gems\Snippets\Token
* Parent class: MUtil_Snippets_TabSnippetAbstract





Properties
----------


### $href

    protected array $href = array('page' => null)

Default href parameter values

Clicking a tab always resets the page counter

* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model

The RESPONDENT model, not the token model



* Visibility: **protected**


Methods
-------


### getParameterKey

    mixed Gems\Snippets\Token\TokenTabsSnippet::getParameterKey()

Return optionally the single parameter key which should left out for the default value,
but is added for all other tabs.



* Visibility: **protected**




### getTabs

    array Gems\Snippets\Token\TokenTabsSnippet::getTabs()

Function used to fill the tab bar



* Visibility: **protected**




### hasHtmlOutput

    boolean Gems\Snippets\Token\TokenTabsSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



