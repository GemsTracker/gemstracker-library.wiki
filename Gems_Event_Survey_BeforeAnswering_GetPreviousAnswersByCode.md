Gems_Event_Survey_BeforeAnswering_GetPreviousAnswersByCode
===============

This events look for a previous copy of a survey with the same code




* Class name: Gems_Event_Survey_BeforeAnswering_GetPreviousAnswersByCode
* Namespace: 
* Parent class: MUtil_Registry_TargetAbstract
* This class implements: [Gems_Event_SurveyBeforeAnsweringEventInterface](Gems_Event_SurveyBeforeAnsweringEventInterface.md)




Properties
----------


### $translate

    protected \Zend_Translate $translate

Set as this is a \MUtil_Registry_TargetInterface



* Visibility: **protected**


Methods
-------


### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)




### processTokenInsertion

    array Gems_Event_SurveyBeforeAnsweringEventInterface::processTokenInsertion(\Gems_Tracker_Token $token)

Process the data and return the answers that should be filled in beforehand.

Storing the changed values is handled by the calling function.

* Visibility: **public**
* This method is defined by [Gems_Event_SurveyBeforeAnsweringEventInterface](Gems_Event_SurveyBeforeAnsweringEventInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;


