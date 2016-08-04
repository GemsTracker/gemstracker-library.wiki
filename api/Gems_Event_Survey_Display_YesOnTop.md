Gems_Event_Survey_Display_YesOnTop
===============

Display those questions that are answered with &#039;yes&#039; op top

Questions names that are the same as the yes question but with a longer name
separated by an '_' are moved with the question, as are header questions
(which may be doubled when not all question come out on top).


* Class name: Gems_Event_Survey_Display_YesOnTop
* Namespace: 
* Parent class: [Gems_Event_SurveyAnswerFilterAbstract](Gems_Event_SurveyAnswerFilterAbstract.md)





Properties
----------


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token





* Visibility: **protected**


Methods
-------


### filterAnswers

    array Gems_Tracker_Snippets_AnswerNameFilterInterface::filterAnswers(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Model_ModelAbstract $model, array $currentNames)

This function is called in addBrowseTableColumns() to filter the names displayed
by AnswerModelSnippetGeneric.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_AnswerNameFilterInterface](Gems_Tracker_Snippets_AnswerNameFilterInterface.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $model **MUtil_Model_ModelAbstract**
* $currentNames **array** - &lt;p&gt;The current names in use (allows chaining)&lt;/p&gt;



### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)




### getAnswerDisplaySnippets

    array Gems_Event_SurveyDisplayEventInterface::getAnswerDisplaySnippets(\Gems_Tracker_Token $token)

Function that returns the snippets to use for this display.



* Visibility: **public**
* This method is defined by [Gems_Event_SurveyDisplayEventInterface](Gems_Event_SurveyDisplayEventInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;The token to get the snippets for&lt;/p&gt;



### getHeaders

    array Gems_Event_SurveyAnswerFilterAbstract::getHeaders(\MUtil_Model_ModelAbstract $model, array $currentNames)

Returns only the headers



* Visibility: **protected**
* This method is defined by [Gems_Event_SurveyAnswerFilterAbstract](Gems_Event_SurveyAnswerFilterAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $currentNames **array** - &lt;p&gt;The current names in use (allows chaining)&lt;/p&gt;



### restoreHeaderPositions

    array Gems_Event_SurveyAnswerFilterAbstract::restoreHeaderPositions(\MUtil_Model_ModelAbstract $model, array $currentNames)

Restores the header position of question before their corresponding question_sub

When sub-questions with the same parent are shown continuous the parent is shown
once before them. When the sub-questions are displayed in seperate groups the
parent is shown once at their start.

Stand alone headers without any corresponding value are removed. When they do have
a value of their own they are still shown, but their position may change according
to their sub-questions position. (NOTE: As in LimeSurvey their are no question
headers with values we leave it at this for the moment.)

* Visibility: **protected**
* This method is defined by [Gems_Event_SurveyAnswerFilterAbstract](Gems_Event_SurveyAnswerFilterAbstract.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $currentNames **array** - &lt;p&gt;The current names in use (allows chaining)&lt;/p&gt;


