Gems\Snippets\Tracker\TrackSurveyOverviewSnippet
===============

Shows the survey rounds in a track




* Class name: TrackSurveyOverviewSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: [Gems_Snippets_MenuSnippetAbstract](Gems_Snippets_MenuSnippetAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $trackData

    protected array $trackData

Optional: alternative source for the data above



* Visibility: **protected**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine

Optional, can be source of the $trackId



* Visibility: **protected**


### $trackId

    protected integer $trackId

REQUIRED: the id of the track shown

Or must be extracted from $trackData or $trackEngine

* Visibility: **protected**


### $trackName

    public integer $trackName

Optional: the name of the track



* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Tracker\TrackSurveyOverviewSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getRepeater

    mixed Gems\Snippets\Tracker\TrackSurveyOverviewSnippet::getRepeater($trackId)





* Visibility: **private**


#### Arguments
* $trackId **mixed**



### hasHtmlOutput

    boolean Gems\Snippets\Tracker\TrackSurveyOverviewSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### oneLine

    mixed Gems\Snippets\Tracker\TrackSurveyOverviewSnippet::oneLine($line)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $line **mixed**



### findMenuItem

    \Gems_Menu_SubMenuItem Gems_Snippets_MenuSnippetAbstract::findMenuItem(string $controller, string $action)





* Visibility: **public**
* This method is defined by [Gems_Snippets_MenuSnippetAbstract](Gems_Snippets_MenuSnippetAbstract.md)


#### Arguments
* $controller **string**
* $action **string**


