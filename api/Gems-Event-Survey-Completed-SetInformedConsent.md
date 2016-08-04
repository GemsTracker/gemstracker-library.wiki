Gems\Event\Survey\Completed\SetInformedConsent
===============






* Class name: SetInformedConsent
* Namespace: Gems\Event\Survey\Completed
* Parent class: MUtil_Translate_TranslateableAbstract
* This class implements: [Gems_Event_SurveyCompletedEventInterface](Gems_Event_SurveyCompletedEventInterface.md)




Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)




### processTokenData

    array Gems_Event_SurveyCompletedEventInterface::processTokenData(\Gems_Tracker_Token $token)

Process the data and return the answers that should be changed.

Storing the changed values is handled by the calling function.

* Visibility: **public**
* This method is defined by [Gems_Event_SurveyCompletedEventInterface](Gems_Event_SurveyCompletedEventInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;


