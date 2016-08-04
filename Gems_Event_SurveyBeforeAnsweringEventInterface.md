Gems_Event_SurveyBeforeAnsweringEventInterface
===============

Event interface triggered before a survey is answered by the user.

You can return answers that must be set in an array and they will be uploaded to the source.


* Interface name: Gems_Event_SurveyBeforeAnsweringEventInterface
* Namespace: 
* This is an **interface**
* This interface extends: [Gems_Event_EventInterface](Gems_Event_EventInterface.md)





Methods
-------


### processTokenInsertion

    array Gems_Event_SurveyBeforeAnsweringEventInterface::processTokenInsertion(\Gems_Tracker_Token $token)

Process the data and return the answers that should be filled in beforehand.

Storing the changed values is handled by the calling function.

* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



