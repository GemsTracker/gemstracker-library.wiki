Gems\Task\Tracker\Import\CheckTrackSurveyImportTask
===============






* Class name: CheckTrackSurveyImportTask
* Namespace: Gems\Task\Tracker\Import
* Parent class: MUtil_Task_TaskAbstract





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


### checkRequired

    boolean Gems\Task\Tracker\Import\CheckTrackSurveyImportTask::checkRequired(string $exportCode, array $roundsData)

Returns tru if another round depends on a round using this export code



* Visibility: **protected**


#### Arguments
* $exportCode **string**
* $roundsData **array**



### checkSourceRequired

    boolean Gems\Task\Tracker\Import\CheckTrackSurveyImportTask::checkSourceRequired(string $source, string $field, array $rounds)

Returns true when thw valid_for_source and valid_for combo uses any round.



* Visibility: **protected**


#### Arguments
* $source **string**
* $field **string**
* $rounds **array**



### execute

    mixed Gems\Task\Tracker\Import\CheckTrackSurveyImportTask::execute($lineNr, $surveyData)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $lineNr **mixed**
* $surveyData **mixed**


