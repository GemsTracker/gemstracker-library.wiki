Gems\Snippets\Tracker\AddTracksSnippet
===============

Displays a toolbox of drop down UL&#039;s to assign tracks / surveys to a patient.

A snippet is a piece of html output that is reused on multiple places in the code.

Variables are intialized using the \MUtil_Registry_TargetInterface mechanism.


* Class name: AddTracksSnippet
* Namespace: Gems\Snippets\Tracker
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Optional: $request or $tokenData must be set



* Visibility: **protected**


### $scrollTreshold

    public integer $scrollTreshold = 10

When using bootstrap and more than this number of items the dropdowns will
support scrolling.



* Visibility: **public**


### $showForRespondents

    public mixed $showForRespondents = true

Switch to set display of respondent dropdown on or off



* Visibility: **public**


### $showForStaff

    public mixed $showForStaff = true

Switch to set display of staff dropdown on or off



* Visibility: **public**


### $showForTracks

    public mixed $showForTracks = true

Switch to set display of track dropdown on or off



* Visibility: **public**


### $showTitle

    public mixed $showTitle = true





* Visibility: **public**


Methods
-------


### _getTracks

    mixed Gems\Snippets\Tracker\AddTracksSnippet::_getTracks($trackType, $pageRef, $trackTypeDescription)





* Visibility: **protected**


#### Arguments
* $trackType **mixed**
* $pageRef **mixed**
* $trackTypeDescription **mixed**



### afterRegistry

    void Gems\Snippets\Tracker\AddTracksSnippet::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Tracker\AddTracksSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Allow manual assignment of surveys/tracks to a patient

If project uses the \Gems_Project_Tracks_MultiTracksInterface, show a track drowpdown
If project uses the \Gems_Project_Tracks_StandAloneSurveysInterface, show a survey
drowpdown for both staff and patient

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


