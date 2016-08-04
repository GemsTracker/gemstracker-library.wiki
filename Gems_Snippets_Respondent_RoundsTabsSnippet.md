Gems_Snippets_Respondent_RoundsTabsSnippet
===============






* Class name: Gems_Snippets_Respondent_RoundsTabsSnippet
* Namespace: 
* Parent class: MUtil_Snippets_TabSnippetAbstract





Properties
----------


### $_tabs

    protected array $_tabs = array()

The tab values



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $href

    protected array $href = array('page' => null)

Default href parameter values

Clicking a tab always resets the page counter

* Visibility: **protected**


### $model

    protected \MUtil_Model_ModelAbstract $model

The RESPONDENT model, not the token model



* Visibility: **protected**


### $organizationId

    protected array $organizationId

Required, can be derived from request or respondent



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

Required



* Visibility: **protected**


### $respondentId

    protected array $respondentId

Required, can be derived from request or respondent



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Snippets_Respondent_RoundsTabsSnippet::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getParameterKey

    mixed Gems_Snippets_Respondent_RoundsTabsSnippet::getParameterKey()

Return optionally the single parameter key which should left out for the default value,
but is added for all other tabs.



* Visibility: **protected**




### getTabs

    array Gems_Snippets_Respondent_RoundsTabsSnippet::getTabs()

Function used to fill the tab bar



* Visibility: **protected**




### hasHtmlOutput

    boolean Gems_Snippets_Respondent_RoundsTabsSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



