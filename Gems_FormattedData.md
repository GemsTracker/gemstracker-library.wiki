Gems_FormattedData
===============

Format and araay of data according to a provided model




* Class name: Gems_FormattedData
* Namespace: 
* Parent class: IteratorIterator





Properties
----------


### $model

    private \MUtil_Model_ModelAbstract $model





* Visibility: **private**


### $data

    private \ArrayObject $data





* Visibility: **private**


### $formatted

    private mixed $formatted





* Visibility: **private**


### $_options

    protected array $_options = array()

A cache for the model options needed to format the data



* Visibility: **protected**


Methods
-------


### __construct

    \Gems_FormattedData Gems_FormattedData::__construct(array $data, \MUtil_Model_ModelAbstract $model, boolean $formatted)





* Visibility: **public**


#### Arguments
* $data **array**
* $model **MUtil_Model_ModelAbstract**
* $formatted **boolean**



### current

    mixed Gems_FormattedData::current()





* Visibility: **public**




### format

    array Gems_FormattedData::format(array $row, \MUtil_Model_ModelAbstract $model)

Formats a row of data using the given model

Static method only available for single rows, for a convenient way of using on a
rowset, use the class and iterate

* Visibility: **public**


#### Arguments
* $row **array**
* $model **MUtil_Model_ModelAbstract**



### _format

    \type Gems_FormattedData::_format(\type $name, \type $result, \MUtil_Model_ModelAbstract $model)

This is the actual format function, copied from the Exhibitor for field



* Visibility: **private**


#### Arguments
* $name **type**
* $result **type**
* $model **MUtil_Model_ModelAbstract**



### getFormatted

    mixed Gems_FormattedData::getFormatted()





* Visibility: **public**




### setFormatted

    mixed Gems_FormattedData::setFormatted($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**


