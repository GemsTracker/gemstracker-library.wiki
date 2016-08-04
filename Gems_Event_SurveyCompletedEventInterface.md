Gems_Event_SurveyCompletedEventInterface
===============

Survey completion event interface.

Just return those values that have changed and they will be uploaded to the source.


* Interface name: Gems_Event_SurveyCompletedEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processTokenData

    array Gems_Event_SurveyCompletedEventInterface::processTokenData(\Gems_Tracker_Token $token)

Process the data and return the answers that should be changed.

Storing the changed values is handled by the calling function.

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



