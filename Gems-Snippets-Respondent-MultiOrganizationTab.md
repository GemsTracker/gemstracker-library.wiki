Gems\Snippets\Respondent\MultiOrganizationTab
===============

Displays tabs for multiple organizations.




* Class name: MultiOrganizationTab
* Namespace: Gems\Snippets\Respondent
* Parent class: MUtil_Snippets_TabSnippetAbstract





Properties
----------


### $href

    protected mixed $href = array()





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db

Required



* Visibility: **protected**


### $hrefs

    protected array $hrefs





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

Required



* Visibility: **protected**


Methods
-------


### getParameterKeysFor

    array Gems\Snippets\Respondent\MultiOrganizationTab::getParameterKeysFor(string $tabId)

Return the parameters that should be used for this tabId



* Visibility: **protected**


#### Arguments
* $tabId **string**



### getTabs

    array Gems\Snippets\Respondent\MultiOrganizationTab::getTabs()

Function used to fill the tab bar



* Visibility: **protected**



