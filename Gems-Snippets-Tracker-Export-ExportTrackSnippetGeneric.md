Gems\Snippets\Tracker\Export\ExportTrackSnippetGeneric
===============






* Class name: ExportTrackSnippetGeneric
* Namespace: Gems\Snippets\Tracker\Export
* Parent class: [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)





Properties
----------


### $_batch

    private \Gems_Task_TaskRunnerBatch $_batch





* Visibility: **private**


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $downloadWaitSeconds

    protected integer $downloadWaitSeconds = 1

The number of seconds to wait before the file download starts



* Visibility: **protected**


### $exportModel

    protected \MUtil_Model_ModelAbstract $exportModel





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


### $resetRoute

    public boolean $resetRoute = true

Variable to either keep or throw away the request data
not specified in the route.



* Visibility: **public**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### addStepElementsFor

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::addStepElementsFor(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model, integer $step)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### addStepExportCodes

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::addStepExportCodes(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepExportSettings

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::addStepExportSettings(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepGenerateExportFile

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::addStepGenerateExportFile(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### afterFormValidationFor

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::afterFormValidationFor(integer $step)

Overrule this function for any activities you want to take place
after the form has successfully been validated, but before any
buttons are processed.



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### afterSave

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### createForm

    \Zend_Form Gems\Tracker\Snippets\ExportTrackSnippetAbstract::createForm(mixed $options)

Creates an empty form. Allows overruling in sub-classes.



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $options **mixed**



### createModel

    \MUtil_Model_ModelAbstract Gems\Tracker\Snippets\ExportTrackSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)




### displayHeader

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::displayHeader(\MUtil_Model_Bridge_FormBridgeInterface $bridge, mixed $header, string $tagName)

Display a header



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $header **mixed** - &lt;p&gt;Header content&lt;/p&gt;
* $tagName **string**



### downloadExportFile

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::downloadExportFile()

Performs actual download



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)




### getExportBatch

    \Gems_Task_TaskRunnerBatch Gems\Tracker\Snippets\ExportTrackSnippetAbstract::getExportBatch($load)





* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)


#### Arguments
* $load **mixed**



### getStepCount

    integer Gems\Tracker\Snippets\ExportTrackSnippetAbstract::getStepCount()

The number of steps in this form



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)




### loadFormData

    mixed Gems\Tracker\Snippets\ExportTrackSnippetAbstract::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)




### setAfterSaveRoute

    \Gems\Tracker\Snippets\ExportTrackSnippetAbstract Gems\Tracker\Snippets\ExportTrackSnippetAbstract::setAfterSaveRoute()

Set what to do when the form is 'finished'.



* Visibility: **protected**
* This method is defined by [Gems\Tracker\Snippets\ExportTrackSnippetAbstract](Gems-Tracker-Snippets-ExportTrackSnippetAbstract.md)



