Gems_Default_ExportSurveysAction
===============






* Class name: Gems_Default_ExportSurveysAction
* Namespace: 
* Parent class: MUtil_Controller_Action





Properties
----------


### $db

    public mixed $db





* Visibility: **public**


### $exportFormSnippets

    protected mixed $exportFormSnippets = 'Export\\ExportSurveysFormSnippet'





* Visibility: **protected**


### $exportModelSource

    protected mixed $exportModelSource = 'AnswerExportModelSource'





* Visibility: **protected**


### $exportDefaultSorts

    protected mixed $exportDefaultSorts = array('gto_start_time')





* Visibility: **protected**


Methods
-------


### exportBatch

    mixed Gems_Default_ExportSurveysAction::exportBatch()





* Visibility: **protected**




### exportDownload

    mixed Gems_Default_ExportSurveysAction::exportDownload()





* Visibility: **protected**




### getFilter

    mixed Gems_Default_ExportSurveysAction::getFilter()





* Visibility: **protected**




### getExportData

    mixed Gems_Default_ExportSurveysAction::getExportData()





* Visibility: **protected**




### getExportModels

    mixed Gems_Default_ExportSurveysAction::getExportModels($surveys, $filter)





* Visibility: **protected**


#### Arguments
* $surveys **mixed**
* $filter **mixed**



### getExportModel

    mixed Gems_Default_ExportSurveysAction::getExportModel($exportModelSource, $filter)





* Visibility: **protected**


#### Arguments
* $exportModelSource **mixed**
* $filter **mixed**



### getPeriodFilter

    string Gems_Default_ExportSurveysAction::getPeriodFilter(array $filter, \Zend_Db_Adapter_Abstract $db, $inFormat, $outFormat)

Helper function to generate a period query string



* Visibility: **public**
* This method is **static**.


#### Arguments
* $filter **array** - &lt;p&gt;A filter array or $request-&gt;getParams()&lt;/p&gt;
* $db **Zend_Db_Adapter_Abstract**
* $inFormat **mixed** - &lt;p&gt;Optional format to use for date when reading&lt;/p&gt;
* $outFormat **mixed** - &lt;p&gt;Optional format to use for date in query&lt;/p&gt;



### indexAction

    mixed Gems_Default_ExportSurveysAction::indexAction()





* Visibility: **public**




### initHtml

    void Gems_Default_ExportSurveysAction::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Default_ExportSurveysAction::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**



