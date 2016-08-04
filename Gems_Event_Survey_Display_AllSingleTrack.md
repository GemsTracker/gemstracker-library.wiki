Gems_Event_Survey_Display_AllSingleTrack
===============

Put the highest value first




* Class name: Gems_Event_Survey_Display_AllSingleTrack
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract
* This class implements: [Gems_Event_SurveyDisplayEventInterface](Gems_Event_SurveyDisplayEventInterface.md)




Properties
----------


### $_fixedSort

    protected array $_fixedSort = array('grc_success' => SORT_DESC, 'gto_valid_from' => SORT_ASC, 'gto_completion_time' => SORT_ASC, 'gto_round_order' => SORT_ASC)

Set a fixed model sort.

Leading _ means not overwritten by sources.

* Visibility: **protected**


Methods
-------


### getAnswerDisplaySnippets

    array Gems_Event_SurveyDisplayEventInterface::getAnswerDisplaySnippets(\Gems_Tracker_Token $token)

Function that returns the snippets to use for this display.



* Visibility: **public**
* This method is defined by [Gems_Event_SurveyDisplayEventInterface](Gems_Event_SurveyDisplayEventInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;The token to get the snippets for&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)



