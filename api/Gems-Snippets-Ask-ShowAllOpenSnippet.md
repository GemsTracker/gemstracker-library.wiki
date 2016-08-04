Gems\Snippets\Ask\ShowAllOpenSnippet
===============

Basic class for creating forward loop snippets




* Class name: ShowAllOpenSnippet
* Namespace: Gems\Snippets\Ask
* Parent class: [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $lookbackInHours

    protected integer $lookbackInHours = 24

Show completed surveys answered in last X hours



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $dateFormat

    protected string $dateFormat = 'd MMMM yyyy'

General date format



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $showDuration

    protected boolean $showDuration = true

Switch for showing the duration.



* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

Required, the current token, possibly already answered



* Visibility: **protected**


### $view

    protected \Zend_View $view

Required



* Visibility: **protected**


### $wasAnswered

    protected boolean $wasAnswered

Was this token already answered? Calculated from $token



* Visibility: **protected**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Ask\ShowAllOpenSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowTokenLoopAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)




### formatCompletion

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatCompletion(\MUtil_Date $dateTime)

Formats an completion date for this display



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)


#### Arguments
* $dateTime **MUtil_Date**



### formatDuration

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatDuration(string $duration)

Returns the duration if it should be displayed.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)


#### Arguments
* $duration **string**



### formatUntil

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatUntil(\MUtil_Date $dateTime)

Formats an until date for this display



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)


#### Arguments
* $dateTime **MUtil_Date**



### getTokenHref

    \MUtil_Html_HrefArrayAttribute Gems_Tracker_Snippets_ShowTokenLoopAbstract::getTokenHref(\Gems_Tracker_Token $token)

Get the href for a token



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**


