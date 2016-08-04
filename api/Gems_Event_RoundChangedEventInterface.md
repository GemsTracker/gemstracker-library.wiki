Gems_Event_RoundChangedEventInterface
===============

After a round has changed/completed run this code.

As it passes \Gems_Tracker objects it is more powerfull than survey completion events,
but then the code may be more difficult to implement.


* Interface name: Gems_Event_RoundChangedEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processChangedRound

    integer Gems_Event_RoundChangedEventInterface::processChangedRound(\Gems_Tracker_Token $token, \Gems_Tracker_RespondentTrack $respondentTrack, integer $userId)

Process the token and return true when data has changed.

The event has to handle the actual storage of the changes.

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**
* $respondentTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**
* $userId **integer** - &lt;p&gt;The current user&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



