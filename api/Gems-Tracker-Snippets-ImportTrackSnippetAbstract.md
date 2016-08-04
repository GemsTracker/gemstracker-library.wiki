Gems\Tracker\Snippets\ImportTrackSnippetAbstract
===============






* Class name: ImportTrackSnippetAbstract
* Namespace: Gems\Tracker\Snippets
* Parent class: MUtil_Snippets_WizardFormSnippetAbstract



Constants
----------


### ROUND_DEACTIVATE

    const ROUND_DEACTIVATE = -1





### ROUND_LEAVE

    const ROUND_LEAVE = -2





Properties
----------


### $_session

    protected \Zend_Session_Namespace $_session





* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $importModel

    protected \MUtil_Model_ModelAbstract $importModel





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine = false





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $view

    public \Gems_View $view





* Visibility: **public**


Methods
-------


### addExistingRoundsToModel

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addExistingRoundsToModel(\ArrayObject $import, \MUtil_Model_ModelAbstract $model)

Add the settings from the transformed import data to the formData and the model



* Visibility: **public**


#### Arguments
* $import **ArrayObject**
* $model **MUtil_Model_ModelAbstract**



### addImportToModelData

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addImportToModelData(\ArrayObject $import)

Add the settings from the transformed import data to the formData and the model



* Visibility: **public**


#### Arguments
* $import **ArrayObject**



### addStepChangeTrack

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepChangeTrack(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file check step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepCreateTrack

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepCreateTrack(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file check step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepElementsFor

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepElementsFor(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model, integer $step)

Add the elements from the model to the bridge for the current step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### addStepFileCheck

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepFileCheck(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file check step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepFileImport

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepFileImport(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file upload step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepMergeTrack

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepMergeTrack(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file check step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### addStepRoundMatch

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::addStepRoundMatch(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Add the elements from the model to the bridge for file check step



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### afterFormValidationFor

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::afterFormValidationFor(integer $step)

Overrule this function for any activities you want to take place
after the form has successfully been validated, but before any
buttons are processed.



* Visibility: **protected**


#### Arguments
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### afterSave

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### createModel

    \MUtil_Model_ModelAbstract Gems\Tracker\Snippets\ImportTrackSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**




### displayHeader

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::displayHeader(\MUtil_Model_Bridge_FormBridgeInterface $bridge, mixed $header, string $tagName)

Display a header



* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $header **mixed** - &lt;p&gt;Header content&lt;/p&gt;
* $tagName **string**



### getFormFor

    \Zend_Form Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getFormFor(integer $step)

Creates from the model a \Zend_Form using createForm and adds elements
using addFormElements().



* Visibility: **protected**


#### Arguments
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### getFormTitle

    string Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getFormTitle(integer $step)

Get the title at the top of the form



* Visibility: **protected**


#### Arguments
* $step **integer** - &lt;p&gt;The current step&lt;/p&gt;



### getImportCheckBatch

    \Gems_Task_TaskRunnerBatch Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getImportCheckBatch()





* Visibility: **protected**




### getImportCreateBatch

    \Gems_Task_TaskRunnerBatch Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getImportCreateBatch()





* Visibility: **protected**




### getImportMergeBatch

    \Gems_Task_TaskRunnerBatch Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getImportMergeBatch()





* Visibility: **protected**




### getImportSections

    array Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getImportSections()

Returns an array with the allowed section names as keys and
as a value true when the field list is reset for every item
or false for the standard case where the first line contains
all the fields.



* Visibility: **public**




### getStepCount

    integer Gems\Tracker\Snippets\ImportTrackSnippetAbstract::getStepCount()

The number of steps in this form



* Visibility: **protected**




### loadFormData

    mixed Gems\Tracker\Snippets\ImportTrackSnippetAbstract::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**




### loadImportData

    \ArrayObject Gems\Tracker\Snippets\ImportTrackSnippetAbstract::loadImportData()

Load the import data in an array fo the type:

\ArrayObject(array(
     'track' => array(linenr => array),
     'organizations' => array(linenr => array),
     'fields' => array(linenr => array),
     'surveys' => array(linenr => array),
     'rounds' => array(linenr => array),
     'errors' => array(linenr => string),
     ))

Stored in session

* Visibility: **protected**




### setAfterSaveRoute

    \Gems\Tracker\Snippets\ImportMergeSnippetAbstract Gems\Tracker\Snippets\ImportTrackSnippetAbstract::setAfterSaveRoute()

Set what to do when the form is 'finished'.



* Visibility: **protected**




### validateForm

    boolean Gems\Tracker\Snippets\ImportTrackSnippetAbstract::validateForm()

Performs the validation.



* Visibility: **protected**



