Gems_Model_DbaModel
===============

Database Administration model. This model reads data about the database
structure both from the file system (configs/db*) and the database
and shows a combination of the actual database structure and required
database structure.




* Class name: Gems_Model_DbaModel
* Namespace: 
* Parent class: MUtil_Model_ArrayModelAbstract



Constants
----------


### DEFAULT_ORDER

    const DEFAULT_ORDER = 1000





### STATE_CREATED

    const STATE_CREATED = 1





### STATE_DEFINED

    const STATE_DEFINED = 2





### STATE_UNKNOWN

    const STATE_UNKNOWN = 3





Properties
----------


### $_saveable

    protected boolean $_saveable = true

When set to true in a subclass, then the model should be able to
save itself.



* Visibility: **protected**


### $defaultDb

    protected \Zend_Db_Adapter_Abstract $defaultDb





* Visibility: **protected**


### $directories

    protected array $directories





* Visibility: **protected**


### $file_encoding

    protected string $file_encoding

The encoding used to read files



* Visibility: **protected**


### $translate

    protected \Zend_Translate_Adapter $translate





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Model_DbaModel::__construct(\Zend_Db_Adapter_Abstract $db, array $directories)





* Visibility: **public**


#### Arguments
* $db **Zend_Db_Adapter_Abstract**
* $directories **array** - &lt;p&gt;directory =&gt; name | \Zend_Db_Adaptor_Abstract | array([&#039;path&#039; =&gt;], &#039;name&#039; =&gt;, &#039;db&#039; =&gt;,)&lt;/p&gt;



### _

    string Gems_Model_DbaModel::_(string $messageId, string|\Zend_Locale $locale)

proxy for easy access to translations



* Visibility: **private**


#### Arguments
* $messageId **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _getGroupName

    mixed Gems_Model_DbaModel::_getGroupName($name)





* Visibility: **private**


#### Arguments
* $name **mixed**



### _getOrder

    mixed Gems_Model_DbaModel::_getOrder($name)





* Visibility: **private**


#### Arguments
* $name **mixed**



### _getType

    mixed Gems_Model_DbaModel::_getType($name)





* Visibility: **private**


#### Arguments
* $name **mixed**



### _loadAllTraversable

    \Traversable Gems_Model_DbaModel::_loadAllTraversable()

An ArrayModel assumes that (usually) all data needs to be loaded before any load
action, this is done using the iterator returned by this function.



* Visibility: **protected**




### _saveAllTraversable

    void Gems_Model_DbaModel::_saveAllTraversable(array $data)

When $this->_saveable is true a child class should either override the
delete() and save() functions of this class or override _saveAllTraversable().

In the latter case this class will use _loadAllTraversable() and remove / add the
data to the data in the delete() / save() functions and pass that data on to this
function.

* Visibility: **protected**


#### Arguments
* $data **array** - &lt;p&gt;An array containing all the data that should be in this object&lt;/p&gt;



### getFileEncoding

    string Gems_Model_DbaModel::getFileEncoding()

The encoding used in the script files



* Visibility: **public**




### loadTable

    array Gems_Model_DbaModel::loadTable(string $tableName)

Quick filter alias function for loading  a single table



* Visibility: **public**


#### Arguments
* $tableName **string**



### runScript

    string Gems_Model_DbaModel::runScript(array $data, boolean $includeResultSets)

Run a sql statement from an object loaded through this model

$data is an array with the following keys:
script   The sql statement to be executed
name     The name of the table, used in messages
type     Type of db element (table or view), used in messages

* Visibility: **public**


#### Arguments
* $data **array**
* $includeResultSets **boolean**



### setFileEncoding

    \Gems_Model_DbaModel Gems_Model_DbaModel::setFileEncoding(string $encoding)

Set the text encoding of the db definition files



* Visibility: **public**


#### Arguments
* $encoding **string**


