Gems_Selector_DateSelectorAbstract
===============






* Class name: Gems_Selector_DateSelectorAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Translate_TranslateableAbstract



Constants
----------


### DATE_FACTOR

    const DATE_FACTOR = 'df'





### DATE_GROUP

    const DATE_GROUP = 'dg'





### DATE_TYPE

    const DATE_TYPE = 'dt'





Properties
----------


### $_actionKey

    private mixed $_actionKey





* Visibility: **private**


### $_fields

    private array $_fields





* Visibility: **private**


### $_model

    private mixed $_model





* Visibility: **private**


### $dataCellClass

    protected string $dataCellClass = 'centerAlign timeResult'





* Visibility: **protected**


### $dataTableName

    protected string $dataTableName

The name of the database table to use as the main table.



* Visibility: **protected**


### $dateCurrentEnd

    protected \MUtil_Date $dateCurrentEnd

The date the current period ends



* Visibility: **protected**


### $dateCurrentStart

    protected \MUtil_Date $dateCurrentStart

The date the current period starts



* Visibility: **protected**


### $dateFactor

    protected integer $dateFactor

The number of dateTypes in the future or (when negative) before now.



* Visibility: **protected**


### $dateFactorChanges

    protected array $dateFactorChanges

Stores the dateFactor's to use so that the current period will be roughly the same
as the current period.

Assigned by createModel() SHOULD BECOME PRIVATE

* Visibility: **protected**


### $dateFrom

    protected string $dateFrom

The name of the field where the date is calculated from



* Visibility: **protected**


### $dateGroup

    protected integer $dateGroup

The group (row) of data selected.



* Visibility: **protected**


### $dateRange

    protected integer $dateRange = 3

The number of periods shown before and after the current period.



* Visibility: **protected**


### $dateType

    protected string $dateType = 'W'

Character D W M Y for one of the date types.



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### addField

    \Gems_Selector_SelectorField Gems_Selector_DateSelectorAbstract::addField(string $name)





* Visibility: **protected**


#### Arguments
* $name **string**



### createModel

    \MUtil_Model_Transform_RequiredRowsTransformer Gems_Selector_DateSelectorAbstract::createModel()

Creates the base model.



* Visibility: **protected**




### getDateDescriptions

    mixed Gems_Selector_DateSelectorAbstract::getDateDescriptions()





* Visibility: **protected**




### getDateLabels

    mixed Gems_Selector_DateSelectorAbstract::getDateLabels()





* Visibility: **protected**




### getDbFields

    mixed Gems_Selector_DateSelectorAbstract::getDbFields()





* Visibility: **protected**




### getDefaultRow

    array Gems_Selector_DateSelectorAbstract::getDefaultRow()

Returns defaults for all field values. Can be overruled.



* Visibility: **protected**




### getDefaultSearchData

    array Gems_Selector_DateSelectorAbstract::getDefaultSearchData()

Returns defaults for this filter. Can be overruled.



* Visibility: **public**




### getFields

    mixed Gems_Selector_DateSelectorAbstract::getFields()





* Visibility: **protected**




### getFilter

    array Gems_Selector_DateSelectorAbstract::getFilter(\Zend_Controller_Request_Abstract $request, array $filter, string $dateField)

Prcesses the filter for the date selector and return the filter to use instead



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $filter **array**
* $dateField **string**



### getModel

    \MUtil_Model_Transform_RequiredRowsTransformer Gems_Selector_DateSelectorAbstract::getModel()

Returns the base model.



* Visibility: **public**




### getTable

    mixed Gems_Selector_DateSelectorAbstract::getTable($baseurl)





* Visibility: **public**


#### Arguments
* $baseurl **mixed**



### loadFields

    mixed Gems_Selector_DateSelectorAbstract::loadFields()

Loads the fields for this instance.



* Visibility: **protected**
* This method is **abstract**.




### processFilter

    array Gems_Selector_DateSelectorAbstract::processFilter(\Zend_Controller_Request_Abstract $request, array $filter)

Processing of filter, can be overriden.



* Visibility: **protected**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $filter **array**



### processFilterName

    mixed Gems_Selector_DateSelectorAbstract::processFilterName($name, \Zend_Controller_Request_Abstract $request, array $filter, array $defaults)





* Visibility: **protected**


#### Arguments
* $name **mixed**
* $request **Zend_Controller_Request_Abstract**
* $filter **array**
* $defaults **array**



### processSelect

    mixed Gems_Selector_DateSelectorAbstract::processSelect(\Zend_Db_Select $select)

Stub function to allow extension of standard one table select.



* Visibility: **protected**


#### Arguments
* $select **Zend_Db_Select**



### setTableBody

    mixed Gems_Selector_DateSelectorAbstract::setTableBody(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Lazy_RepeatableInterface $repeater, $columnClass)





* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $repeater **MUtil_Lazy_RepeatableInterface**
* $columnClass **mixed**



### setTableFooter

    mixed Gems_Selector_DateSelectorAbstract::setTableFooter(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Lazy_RepeatableInterface $repeater, $columnClass)





* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $repeater **MUtil_Lazy_RepeatableInterface**
* $columnClass **mixed**



### setTableHeader

    mixed Gems_Selector_DateSelectorAbstract::setTableHeader(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Lazy_RepeatableInterface $repeater, $columnClass)





* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $repeater **MUtil_Lazy_RepeatableInterface**
* $columnClass **mixed**


