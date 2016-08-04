Gems_Event_TrackCalculationEventInterface
===============

Track calculation event interface

Run on completion of an event


* Interface name: Gems_Event_TrackCalculationEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processTrackCalculation

    integer Gems_Event_TrackCalculationEventInterface::processTrackCalculation(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Process the data and do what must be done



* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Gems respondent track object&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current userId&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



