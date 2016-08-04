Gems_Tracker_Snippets_ShowTokenLoopAbstract
===============

Basic class for creating forward loop snippets




* Class name: Gems_Tracker_Snippets_ShowTokenLoopAbstract
* Namespace: 
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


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




### formatCompletion

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatCompletion(\MUtil_Date $dateTime)

Formats an completion date for this display



* Visibility: **public**


#### Arguments
* $dateTime **MUtil_Date**



### formatDuration

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatDuration(string $duration)

Returns the duration if it should be displayed.



* Visibility: **public**


#### Arguments
* $duration **string**



### formatUntil

    string Gems_Tracker_Snippets_ShowTokenLoopAbstract::formatUntil(\MUtil_Date $dateTime)

Formats an until date for this display



* Visibility: **public**


#### Arguments
* $dateTime **MUtil_Date**



### getTokenHref

    \MUtil_Html_HrefArrayAttribute Gems_Tracker_Snippets_ShowTokenLoopAbstract::getTokenHref(\Gems_Tracker_Token $token)

Get the href for a token



* Visibility: **protected**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**


