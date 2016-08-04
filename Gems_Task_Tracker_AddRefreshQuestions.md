Gems_Task_Tracker_AddRefreshQuestions
===============






* Class name: Gems_Task_Tracker_AddRefreshQuestions
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db

The Gems DB



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_Tracker_AddRefreshQuestions::execute($sourceId, $sourceSurveyId, $surveyId)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $sourceId **mixed**
* $sourceSurveyId **mixed**
* $surveyId **mixed**



### getViewName

    string Gems_Task_Tracker_AddRefreshQuestions::getViewName(\Gems_Tracker_Survey $survey)

Get a name for the view



* Visibility: **protected**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**



### replaceCreateView

    mixed Gems_Task_Tracker_AddRefreshQuestions::replaceCreateView(\Gems_Tracker_Survey $survey, \MUtil_Model_ModelAbstract $answerModel)

Handles creating or replacing the view for this survey



* Visibility: **protected**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $answerModel **MUtil_Model_ModelAbstract**


