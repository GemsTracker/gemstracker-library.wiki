Gems_Event_Track_FieldUpdate_HideWhenNoAppointment
===============






* Class name: Gems_Event_Track_FieldUpdate_HideWhenNoAppointment
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract
* This class implements: [Gems_Event_TrackFieldUpdateEventInterface](Gems_Event_TrackFieldUpdateEventInterface.md)




Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)




### processFieldUpdate

    void Gems_Event_TrackFieldUpdateEventInterface::processFieldUpdate(\Gems_Tracker_RespondentTrack $respTrack, integer $userId)

Process the data and do what must be done

Storing the changed $values is handled by the calling function.

* Visibility: **public**
* This method is defined by [Gems_Event_TrackFieldUpdateEventInterface](Gems_Event_TrackFieldUpdateEventInterface.md)


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)** - &lt;p&gt;Gems repsondent track object&lt;/p&gt;
* $userId **integer** - &lt;p&gt;The current userId&lt;/p&gt;


