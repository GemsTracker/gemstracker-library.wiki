Gems\Snippets\Tracker\TrackUsageTextDetailsSnippet
===============

Describes the use of a track in a text paragraph.




* Class name: TrackUsageTextDetailsSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $multiTracks

    protected boolean $multiTracks = true

Are we working in a multi tracks environment?



* Visibility: **protected**


### $showHeader

    protected boolean $showHeader = false

When true the name is show as a header



* Visibility: **protected**


### $trackData

    protected array $trackData

Optional: the display data of the track shown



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


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Tracker\TrackUsageTextDetailsSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Tracker\TrackUsageTextDetailsSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



