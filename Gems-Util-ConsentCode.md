Gems\Util\ConsentCode
===============

Utility function for the user of consents.




* Class name: ConsentCode
* Namespace: Gems\Util
* Parent class: [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)





Properties
----------


### $_cacheTags

    protected array $_cacheTags = array()

Variable to add tags to the cache for cleanup.



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $requireArray

    protected boolean $requireArray = true

Return false on checkRegistryRequestsAnswers when the anser is not an array



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $_data

    protected array $_data

The current data.



* Visibility: **protected**


### $_id

    protected mixed $_id

The id for this data



* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $exists

    public boolean $exists = false

Does this data item exist?



* Visibility: **public**


Methods
-------


### __toString

    string Gems\Util\ConsentCode::__toString()

Compatibility mode, for use with logical operators returns this->getCode()



* Visibility: **public**




### canBeUsed

    boolean Gems\Util\ConsentCode::canBeUsed()

Can you use the data with this code



* Visibility: **public**




### getAllData

    array Gems\Util\ConsentCode::getAllData()

Returns the complete record.



* Visibility: **public**




### getCode

    string Gems\Util\ConsentCode::getCode()

The reception code.



* Visibility: **public**




### getDescription

    boolean Gems\Util\ConsentCode::getDescription()





* Visibility: **public**




### hasDescription

    boolean Gems\Util\ConsentCode::hasDescription()





* Visibility: **public**




### loadData

    array Gems_Registry_CachedArrayTargetAbstract::loadData(mixed $id)

Load the data when the cache is empty.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $id **mixed**



### __construct

    mixed Gems_Registry_CachedArrayTargetAbstract::__construct(mixed $id)

Creates the object.



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $id **mixed** - &lt;p&gt;Whatever identifies this object.&lt;/p&gt;



### _get

    mixed Gems_Registry_CachedArrayTargetAbstract::_get(string $name)

isset() safe array access helper function.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**



### _getCacheId

    string Gems_Registry_CachedArrayTargetAbstract::_getCacheId()

Get the cacheId for the organization



* Visibility: **private**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### _has

    boolean Gems_Registry_CachedArrayTargetAbstract::_has(string $name)

array access test helper function.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**



### _set

    \Gems_Registry_CachedArrayTargetAbstract Gems_Registry_CachedArrayTargetAbstract::_set(string $name, mixed $value)

Changes a value and signals the cache.



* Visibility: **protected**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)


#### Arguments
* $name **string**
* $value **mixed**



### checkRegistryRequestsAnswers

    boolean Gems_Registry_CachedArrayTargetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### invalidateCache

    \Gems_User_Organization Gems_Registry_CachedArrayTargetAbstract::invalidateCache()

Empty the cache of the organization



* Visibility: **public**
* This method is defined by [Gems_Registry_CachedArrayTargetAbstract](Gems_Registry_CachedArrayTargetAbstract.md)




### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


