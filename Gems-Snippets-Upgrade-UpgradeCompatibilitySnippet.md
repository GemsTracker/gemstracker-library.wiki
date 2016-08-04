Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet
===============






* Class name: UpgradeCompatibilitySnippet
* Namespace: Gems\Snippets\Upgrade
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $appNamespaceError

    protected boolean $appNamespaceError = false

When true there is a namespace error in the application code



* Visibility: **protected**


### $codeVersion

    protected integer $codeVersion

The current version of the code



* Visibility: **protected**


### $escort

    protected \GemsEscort $escort





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $movedSnippets

    protected array $movedSnippets = array('AddTracksSnippet' => 'Tracker\\AddTracksSnippet', 'DeleteInSourceTrackSnippet' => 'Tracker\\DeleteTrackSnippet', 'DeleteTrackTokenSnippet' => 'Tracker\\DeleteTrackTokenSnippet', 'EditRoundSnippet' => 'Tracker\\Rounds\\EditRoundStepSnippet', 'EditRoundStepSnippet' => 'Tracker\\Rounds\\EditRoundStepSnippet', 'EditTrackEngineSnippet' => 'Tracker\\EditTrackEngineSnippet', 'EditTrackSnippet' => 'Tracker\\EditTrackSnippet', 'EditTrackTokenSnippet' => 'Token\\EditTrackTokenSnippet', 'Organization_ChooseOrganizationSnippet' => 'Organization\\ChooseOrganizationSnippet', 'Organization_OrganizationEditSnippet' => 'Organization\\OrganizationEditSnippet', 'Organization_OrganizationTableSnippet' => 'Organization\\OrganizationTableSnippet', 'RespondentDetailsSnippet' => 'Respondent\\RespondentDetailsSnippet', 'RespondentDetailsWithAssignmentsSnippet' => 'Respondent\\DetailsWithAssignmentsSnippet', 'RespondentTokenTabsSnippet' => 'Token\\TokenTabsSnippet', 'SelectedTokensTitleSnippet' => null, 'ShowRoundSnippet' => 'Tracker\\Rounds\\ShowRoundStepSnippet', 'ShowRoundStepSnippet' => 'Tracker\\Rounds\\ShowRoundStepSnippet', 'ShowTrackTokenSnippet' => 'Token\\ShowTrackTokenSnippet', 'ShowTrackUsageSnippet' => 'Tracker\\ShowTrackUsageSnippet', 'SurveyQuestionsSnippet' => 'Survey\\SurveyQuestionsSnippet', 'TokenDateSelectorSnippet' => 'Token\\TokenDateSelectorSnippet', 'TokenNotFoundSnippet' => 'Token\\TokenNotFoundSnippet', 'TrackSurveyOverviewSnippet' => 'Tracker\\TrackSurveyOverviewSnippet', 'TrackTokenOverviewSnippet' => 'Tracker\\TrackTokenOverviewSnippet', 'TrackUsageTextDetailsSnippet' => 'Tracker\\TrackUsageTextDetailsSnippet', 'Track_Token_RedirectUntilGoodbyeSnippet' => 'Ask\\RedirectUntilGoodbyeSnippet', 'Track_Token_ShowAllOpenSnippet' => 'Ask\\ShowAllOpenSnippet', 'Track_Token_ShowFirstOpenSnippet' => 'Ask\\ShowFirstOpenSnippet')

The snippets that have moved



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $projectDirs

    protected array $projectDirs

The prefix / classnames where the Gems Loaders should look



* Visibility: **protected**


### $html

    protected \MUtil_Html_Sequence $html





* Visibility: **protected**


Methods
-------


### _checkCodingChanged

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::_checkCodingChanged(\SplFileInfo $fileinfo, string $content, array $messages)





* Visibility: **protected**


#### Arguments
* $fileinfo **SplFileInfo**
* $content **string**
* $messages **array**



### _checkControllersChanged

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::_checkControllersChanged(\SplFileInfo $fileinfo, string $content, array $messages)





* Visibility: **protected**


#### Arguments
* $fileinfo **SplFileInfo**
* $content **string**
* $messages **array**



### _checkSnippetsChanged

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::_checkSnippetsChanged(\SplFileInfo $fileinfo, string $content, array $messages)





* Visibility: **protected**


#### Arguments
* $fileinfo **SplFileInfo**
* $content **string**
* $messages **array**



### _checkTablesChanged

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::_checkTablesChanged(\SplFileInfo $fileinfo, string $content, array $messages)





* Visibility: **protected**


#### Arguments
* $fileinfo **SplFileInfo**
* $content **string**
* $messages **array**



### addEscortReport

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::addEscortReport()

A specific report on the escort class



* Visibility: **protected**




### addFileReport

    boolean Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::addFileReport(\SplFileInfo $fileinfo)

A specific report on a code file



* Visibility: **protected**


#### Arguments
* $fileinfo **SplFileInfo**



### addFileReports

    mixed Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::addFileReports()

A reports on code files



* Visibility: **protected**




### afterRegistry

    void Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getRecursiveDirectoryIterator

    \RecursiveIteratorIterator Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::getRecursiveDirectoryIterator(string $dir)

Iterator for looping thorugh all files in a directory and i's sub directories



* Visibility: **protected**


#### Arguments
* $dir **string**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Upgrade\UpgradeCompatibilitySnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


