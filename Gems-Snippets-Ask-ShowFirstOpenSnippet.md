Gems\Snippets\Ask\ShowFirstOpenSnippet
===============

Show a single button for an unanswered survey or nothing.

Works using $project->getAskDelay()


* Class name: ShowFirstOpenSnippet
* Namespace: Gems\Snippets\Ask
* Parent class: [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)





Properties
----------


### $project

    protected \Gems_Project_ProjectSettings $project

Required



* Visibility: **protected**


### $showToken

    protected \Gems_Tracker_Token $showToken

Optional, calculated from $token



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


### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowTokenLoopAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowTokenLoopAbstract](Gems_Tracker_Snippets_ShowTokenLoopAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Ask\ShowFirstOpenSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Ask\ShowFirstOpenSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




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


