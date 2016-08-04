Gems_Event_SurveyDisplayEventInterface
===============

Survey display event interface.

Just a snippet with extra event code.


* Interface name: Gems_Event_SurveyDisplayEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### getAnswerDisplaySnippets

    array Gems_Event_SurveyDisplayEventInterface::getAnswerDisplaySnippets(\Gems_Tracker_Token $token)

Function that returns the snippets to use for this display.



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;The token to get the snippets for&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



