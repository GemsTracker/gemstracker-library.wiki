Gems_Event_TrackFieldUpdateEventInterface
===============

To be able to display lists of possible event classes in a list and to mark events as such,
each event should implement this interface.




* Interface name: Gems_Event_TrackFieldUpdateEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processFieldUpdate

    void Gems_Event_TrackFieldUpdateEventInterface::processFieldUpdate(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Process the data and do what must be done

Storing the changed $values is handled by the calling function.

* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Gems repsondent track object&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current userId&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



