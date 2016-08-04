Gems\Util\UtilAbstract
===============

Abstract utility class containing caching and sql loading function




* Class name: UtilAbstract
* Namespace: Gems\Util
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $source

    protected \MUtil_Registry_Source $source





* Visibility: **protected**


Methods
-------


### __get

    \MUtil_Lazy_Call Gems\Util\UtilAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**


#### Arguments
* $name **string**



### _getObjectsAllCached

    array Gems\Util\UtilAbstract::_getObjectsAllCached(string $cacheId, object $object, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache into objects



* Visibility: **protected**


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $object **object** - &lt;p&gt;The object to put the data in&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectAllCached

    array Gems\Util\UtilAbstract::_getSelectAllCached(string $cacheId, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache



* Visibility: **protected**


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectPairsCached

    array Gems\Util\UtilAbstract::_getSelectPairsCached(string $cacheId, mixed $sql, array $binds, mixed $tags, string $sort)

Utility function for loading a query paired from cache



* Visibility: **protected**


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectPairsProcessedCached

    array Gems\Util\UtilAbstract::_getSelectPairsProcessedCached(string $cacheId, mixed $sql, callable $function, array $binds, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectProcessedCached

    array Gems\Util\UtilAbstract::_getSelectProcessedCached(string $cacheId, mixed $sql, callable $function, string $keyField, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $keyField **string** - &lt;p&gt;The field containing the key for each row&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _sortResult

    mixed Gems\Util\UtilAbstract::_sortResult(array $result, \Gems\Util\strng $sort)

Sort the array using the specified sort function



* Visibility: **protected**


#### Arguments
* $result **array**
* $sort **Gems\Util\strng**



### cleanupForCacheId

    string Gems\Util\UtilAbstract::cleanupForCacheId(string $cacheId)

Cleans up everything to a save cacheId



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cacheId **string**


