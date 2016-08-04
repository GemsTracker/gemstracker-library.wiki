Gems_Default_OpenrosaAction
===============

Handles call like an openRosa compliant server. Implements the api as described on
https://bitbucket.org/javarosa/javarosa/wiki/OpenRosaAPI

To implement, place the controller in the right directory and allow access without login to the
following actions:
 formList        - Lists the forms available
 submission      - Handles receiving a submitted form
 download        - Download a form


* Class name: Gems_Default_OpenrosaAction
* Namespace: 
* Parent class: [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)



Constants
----------


### RESET_PARAM

    const RESET_PARAM = 'reset'





### SEARCH_BUTTON

    const SEARCH_BUTTON = 'AUTO_SEARCH_TEXT_BUTTON'





Properties
----------


### $formDir

    public string $formDir

This holds the path to the location where the form definitions will be stored.

Will be set on init to: GEMS_ROOT_DIR . '/var/uploads/openrosa/forms/';

* Visibility: **public**


### $responseDir

    public string $responseDir

This holds the path to the location where the uploaded responses and their
backups will be stored.

Will be set on init to: GEMS_ROOT_DIR . '/var/uploads/openrosa/';

* Visibility: **public**


### $auth

    protected \Zend_Auth $auth





* Visibility: **protected**


### $authActions

    protected array $authActions = array('formlist', 'submission', 'download')

This lists the actions that need http-auth. Only applies to the actions that
the openRosa application needs.

ODK Collect: http://code.google.com/p/opendatakit/wiki/ODKCollect

* Visibility: **protected**


### $openrosaFormID

    protected integer $openrosaFormID = null

The id to the last processed received form (gof_id)



* Visibility: **protected**


### $autoFilter

    public mixed $autoFilter = true





* Visibility: **public**


### $menuCreateIncludeLevel

    public mixed $menuCreateIncludeLevel





* Visibility: **public**


### $menuEditIncludeLevel

    public mixed $menuEditIncludeLevel = 10





* Visibility: **public**


### $menuIndexIncludeLevel

    public mixed $menuIndexIncludeLevel = 4





* Visibility: **public**


### $menuShowIncludeLevel

    public mixed $menuShowIncludeLevel = 2





* Visibility: **public**


### $csrfId

    protected string $csrfId = 'no_csrfx'

Field id for crsf protection field.



* Visibility: **protected**


### $csrfTimeout

    protected integer $csrfTimeout = 300

The timeout for crsf, 300 is default



* Visibility: **protected**


### $filterStandard

    public mixed $filterStandard





* Visibility: **public**


### $formatExcelData

    public boolean $formatExcelData = true

Should Excel output contain formatted data (date fields, select lists)



* Visibility: **public**


### $importSnippets

    protected mixed $importSnippets = 'ModelImportSnippet'

The snippets used for the import action



* Visibility: **protected**


### $pageTitle

    public string $pageTitle

The page title at the top of each page



* Visibility: **public**


### $requestCache

    public \Gems_Util_RequestCache $requestCache





* Visibility: **public**


### $sortKey

    public mixed $sortKey





* Visibility: **public**


### $summarizedActions

    public mixed $summarizedActions = array('index', 'autofilter')





* Visibility: **public**


### $tableSnippets

    public mixed $tableSnippets





* Visibility: **public**


### $useCsrf

    public boolean $useCsrf = true

Use csrf token on form for protection against Cross Site Request Forgery



* Visibility: **public**


### $useKeyboardSelector

    public mixed $useKeyboardSelector = true





* Visibility: **public**


### $useMultiRowForm

    public mixed $useMultiRowForm = false





* Visibility: **public**


### $usePreviousFilter

    public mixed $usePreviousFilter = true





* Visibility: **public**


### $useTabbedForms

    public mixed $useTabbedForms = false





* Visibility: **public**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### barcodeAction

    mixed Gems_Default_OpenrosaAction::barcodeAction()

This can be used to generate barcodes, use the action

/openrosa/barcode/code/<tokenid>

example:
/openrosa/barocde/code/22pq-grkq

The image will be a png

* Visibility: **public**




### createModel

    mixed Gems_Default_OpenrosaAction::createModel($detailed, $action)





* Visibility: **protected**


#### Arguments
* $detailed **mixed**
* $action **mixed**



### downloadAction

    mixed Gems_Default_OpenrosaAction::downloadAction()

This action should serve the right form to the downloading application
it should also handle expiration / availability of forms



* Visibility: **public**




### formlistAction

    mixed Gems_Default_OpenrosaAction::formlistAction()

Accessible via formList as defined in the menu and standard for openRosa clients



* Visibility: **public**




### getTopic

    \$string Gems_Controller_ModelActionAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $count **integer**



### getTopicTitle

    mixed Gems_Controller_ModelActionAbstract::getTopicTitle()

Helper function to allow generalized treatment of the header.

return $string

* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)




### getXml

    \SimpleXMLElement Gems_Default_OpenrosaAction::getXml(string $rootNode)

Create an xml response



* Visibility: **protected**


#### Arguments
* $rootNode **string**



### imageAction

    mixed Gems_Default_OpenrosaAction::imageAction()





* Visibility: **public**




### init

    mixed Gems_Default_OpenrosaAction::init()





* Visibility: **public**




### makeRosaResponse

    mixed Gems_Default_OpenrosaAction::makeRosaResponse()

Each rosa response should have the x-openrosa-version header and disable the layout to allow
for xml repsonses if needed. We don't need a menu etc. on the openrosa responses



* Visibility: **protected**




### processReceivedForm

    string Gems_Default_OpenrosaAction::processReceivedForm($answerXmlFile)

Handles receiving and storing the data from a form, files are stored on actual upload process
this only handles storing form data and can be used for resubmission too.



* Visibility: **private**


#### Arguments
* $answerXmlFile **mixed**



### preDispatch

    mixed Gems_Default_OpenrosaAction::preDispatch()

Implements HTTP Basic auth



* Visibility: **public**




### scanresponsesAction

    mixed Gems_Default_OpenrosaAction::scanresponsesAction()





* Visibility: **public**




### submissionAction

    mixed Gems_Default_OpenrosaAction::submissionAction()

Accepts the form

Takes two roundtrips:
- first we get a HEAD request that should be answerd with
  responsecode 204
- then we get a post that only submits $_FILES (so actual $_POST will be empty)
  this will be an xml file for the actuel response and optionally images and/or video
  proper responses are
     201 received and stored
     202 received ok, not stored

* Visibility: **public**




### _applySearchParameters

    mixed Gems_Controller_BrowseEditAction::_applySearchParameters(\MUtil_Model_ModelAbstract $model, $useStored)





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $useStored **mixed**



### _createSelectElement

    \Zend_Form_Element_Select Gems_Controller_BrowseEditAction::_createSelectElement(string $name, string|array $options, string $empty)

Creates a \Zend_Form_Element_Select



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of the select element&lt;/p&gt;
* $options **string|array** - &lt;p&gt;Can be a SQL select string or key/value array of options&lt;/p&gt;
* $empty **string** - &lt;p&gt;Text to display for the empty selector&lt;/p&gt;



### _createTable

    mixed Gems_Controller_BrowseEditAction::_createTable()





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### addBrowseTableColumns

    void Gems_Controller_BrowseEditAction::addBrowseTableColumns(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds columns from the model to the bridge that creates the browse table.

Adds a button column to the model, if such a button exists in the model.

* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $model **MUtil_Model_ModelAbstract**



### addExcelColumns

    mixed Gems_Controller_BrowseEditAction::addExcelColumns(\MUtil_Model_ModelAbstract $model)

This is where you can modify the model for excel export

Only columns that have a label will be exported.

example:
<code>
$model->set('columnname', 'label', $this->_('Excel label'));
</code>

* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### afterFormLoad

    mixed Gems_Controller_BrowseEditAction::afterFormLoad(array $data, boolean $isNew)

Hook to alter the formdata just before the form is populated



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array**
* $isNew **boolean**



### afterSave

    boolean Gems_Controller_BrowseEditAction::afterSave(array $data, boolean $isNew)

Hook to perform action after a record (with changes) was saved

As the data was already saved, it can NOT be changed anymore

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array**
* $isNew **boolean**



### afterSaveRoute

    boolean Gems_Controller_BrowseEditAction::afterSaveRoute(mixed $data)

Get the afterSaveRoute and execute it



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **mixed** - &lt;p&gt;data array or Zend Request&lt;/p&gt;



### aliasAction

    mixed Gems_Controller_BrowseEditAction::aliasAction(string $alias)

Set the action key in request

Use this when an action is a Ajax action for retrieving
information for use within the screen of another action

* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $alias **string**



### autofilterAction

    mixed Gems_Controller_BrowseEditAction::autofilterAction()





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### beforeFormDisplay

    \Zend_Form Gems_Controller_BrowseEditAction::beforeFormDisplay(\Zend_Form $form, boolean $isNew)

Perform some actions on the form, right before it is displayed but already populated

Here we add the table display to the form.

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $form **Zend_Form**
* $isNew **boolean**



### beforeSave

    boolean Gems_Controller_BrowseEditAction::beforeSave(array $data, boolean $isNew, \Zend_Form $form)

Hook to alter formdata before saving



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array** - &lt;p&gt;The data that will be saved.&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;$param \Zend_Form $form&lt;/p&gt;
* $form **Zend_Form**



### createAction

    mixed Gems_Controller_BrowseEditAction::createAction()

Creates a form for a new record

Uses $this->getModel()
     $this->addFormElements()

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### createForm

    \Gems_Form Gems_Controller_ModelActionAbstract::createForm(mixed $options)





* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $options **mixed**



### deleteAction

    mixed Gems_Controller_BrowseEditAction::deleteAction()

Creates a form to delete a record

Uses $this->getModel()
     $this->addFormElements()

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### editAction

    mixed Gems_Controller_BrowseEditAction::editAction()

Creates a form to edit

Uses $this->getModel()
     $this->addFormElements()

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### excelAction

    mixed Gems_Controller_BrowseEditAction::excelAction()

Outputs the model to excel, applying all filters and searches needed

When you want to change the output, there are two places to check:

1. $this->addExcelColumns($model), where the model can be changed to have labels for columns you
need exported

2. $this->getExcelData($data, $model) where the supplied data and model are merged to get output
(by default all fields from the model that have a label)

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### getAfterSaveRoute

    mixed Gems_Controller_BrowseEditAction::getAfterSaveRoute(mixed $data)

Return an array with route options depending on de $data given.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **mixed** - &lt;p&gt;array or \Zend_Controller_Request_Abstract&lt;/p&gt;



### getAutoSearchElements

    array Gems_Controller_BrowseEditAction::getAutoSearchElements(\MUtil_Model_ModelAbstract $model, array $data)

Returns a text element for autosearch. Can be overruled.

The form / html elements to search on. Elements can be grouped by inserting null's between them.
That creates a distinct group of elements

* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $data **array** - &lt;p&gt;The $form field values (can be usefull, but no need to set them)&lt;/p&gt;



### getAutoSearchForm

    \Gems_Form|null Gems_Controller_BrowseEditAction::getAutoSearchForm(string $targetId)

Creates an autosearch form for indexAction.



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $targetId **string**



### getAutoSearchHref

    mixed Gems_Controller_BrowseEditAction::getAutoSearchHref()





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### getAutoSearchReset

    \Zend_Form_Element_Submit Gems_Controller_BrowseEditAction::getAutoSearchReset()

Creates a reset button for the search form



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### getAutoSearchSubmit

    mixed Gems_Controller_BrowseEditAction::getAutoSearchSubmit(\MUtil_Model_ModelAbstract $model, \MUtil_Form $form)





* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $form **MUtil_Form**



### getBrowseTable

    \MUtil_Html_TableElement Gems_Controller_BrowseEditAction::getBrowseTable(array $baseUrl, $sort, $model)

Creates from the model a \MUtil_Html_TableElement that can display multiple items.

Overruled to add css classes for Gems

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $baseUrl **array**
* $sort **mixed**
* $model **mixed**



### getCachedRequestData

    array Gems_Controller_BrowseEditAction::getCachedRequestData(boolean $includeDefaults, string $sourceAction, boolean $readonly, boolean $filterEmpty)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $includeDefaults **boolean** - &lt;p&gt;Include the default values (yes for filtering, no for urls&lt;/p&gt;
* $sourceAction **string** - &lt;p&gt;The action to get the cache from if not the current one.&lt;/p&gt;
* $readonly **boolean** - &lt;p&gt;Optional, tell the cache not to store any new values&lt;/p&gt;
* $filterEmpty **boolean** - &lt;p&gt;Optional, filter empty values from cache&lt;/p&gt;



### getDataFilter

    array Gems_Controller_BrowseEditAction::getDataFilter(array $data)

Additional data filter statements for the user input.

User input that has the same name as a model field is automatically
used as a filter, but if the name is different processing is needed.
That processing should happen here.

* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array** - &lt;p&gt;The current user input&lt;/p&gt;



### getDefaultSearchData

    array Gems_Controller_BrowseEditAction::getDefaultSearchData()

Returns the default search values for this class instance.

Used to specify the filter when no values have been entered by the user.

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### getExcelData

    array Gems_Controller_BrowseEditAction::getExcelData(array $data, \MUtil_Model_ModelAbstract $model)

Returns an array with all columns from the model that have a label



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array**
* $model **MUtil_Model_ModelAbstract**



### getModelForm

    \Zend_Form Gems_Controller_BrowseEditAction::getModelForm(array $data, \optional $new)

Creates from the model a \Zend_Form using createForm and adds elements
using addFormElements().



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $data **array** - &lt;p&gt;The data that will later be loaded into the form, can be changed&lt;/p&gt;
* $new **optional** - &lt;p&gt;boolean $new Form should be for a new element&lt;/p&gt;



### getShowTable

    \MUtil_Html_TableElement Gems_Controller_BrowseEditAction::getShowTable(integer $columns, mixed $filter, mixed $sort)

Creates from the model a \MUtil_Html_TableElement for display of a single item.

Overruled to add css classes for Gems

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $columns **integer** - &lt;p&gt;The number of columns to use for presentation&lt;/p&gt;
* $filter **mixed** - &lt;p&gt;A valid filter for \MUtil_Model_ModelAbstract-&gt;load()&lt;/p&gt;
* $sort **mixed** - &lt;p&gt;A valid sort for \MUtil_Model_ModelAbstract-&gt;load()&lt;/p&gt;



### importAction

    mixed Gems_Controller_BrowseEditAction::importAction()

Generic model based import action



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### indexAction

    mixed Gems_Controller_BrowseEditAction::indexAction()





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### isConfirmedItem

    mixed Gems_Controller_BrowseEditAction::isConfirmedItem($title, $question, $info)





* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $title **mixed**
* $question **mixed**
* $info **mixed**



### onFakeSubmit

    mixed Gems_Controller_BrowseEditAction::onFakeSubmit(\Zend_Form $form, array $data)

Performs actions when the form is submitted, but the submit button was not checked

When not rerouted, the form will be populated afterwards

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $form **Zend_Form** - &lt;p&gt;The populated form&lt;/p&gt;
* $data **array** - &lt;p&gt;The data-array we are working on&lt;/p&gt;



### processForm

    \Zend_Form|null Gems_Controller_BrowseEditAction::processForm(string $saveLabel, array $data)

Handles a form, including population and saving to the model



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $saveLabel **string** - &lt;p&gt;A label describing the form&lt;/p&gt;
* $data **array** - &lt;p&gt;An array of data to use, adding to the data from the post&lt;/p&gt;



### setPageTitle

    mixed Gems_Controller_BrowseEditAction::setPageTitle(string $title)

Set the page title on top of a page, also store it in a public var



* Visibility: **protected**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)


#### Arguments
* $title **string** - &lt;p&gt;Title&lt;/p&gt;



### showAction

    mixed Gems_Controller_BrowseEditAction::showAction()

Shows a table displaying a single record from the model

Uses: $this->getModel()
      $this->getShowTable();

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.
* This method is defined by [Gems_Controller_BrowseEditAction](Gems_Controller_BrowseEditAction.md)




### createMenuLinks

    mixed Gems_Controller_ModelActionAbstract::createMenuLinks($includeLevel, $parentLabel)





* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $includeLevel **mixed**
* $parentLabel **mixed**



### findAllowedMenuItem

    mixed Gems_Controller_ModelActionAbstract::findAllowedMenuItem($action)





* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $action **mixed**



### getInstanceId

    mixed Gems_Controller_ModelActionAbstract::getInstanceId()

Return the current request ID, if any.

Overrule this function if the last item in the page title
should be something other than te value of
\MUtil_Model::REQUEST_ID.

* Visibility: **public**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)




### getTitle

    string Gems_Controller_ModelActionAbstract::getTitle(string $separator)

Returns the current html/head/title for this page.

If the title is an array the seperator concatenates the parts.

* Visibility: **public**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $separator **string**



### initHtml

    void Gems_Controller_ModelActionAbstract::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Controller_ModelActionAbstract::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**
* This method is defined by [Gems_Controller_ModelActionAbstract](Gems_Controller_ModelActionAbstract.md)



