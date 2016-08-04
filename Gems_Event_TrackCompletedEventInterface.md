Gems_Event_TrackCompletedEventInterface
===============

Track completed event interface

Run on completion of an event


* Interface name: Gems_Event_TrackCompletedEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processTrackCompletion

    void Gems_Event_TrackCompletedEventInterface::processTrackCompletion(\Gems_Tracker_RespondentTrack $respTrack, array $values, integer $userId)

Process the data and do what must be done

Storing the changed $values is handled by the calling function.

* Visibility: **public**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Gems respondent track object&lt;/p&gt;
* $values **array** - &lt;p&gt;The values to update the track with, before they were saved&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current userId&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



