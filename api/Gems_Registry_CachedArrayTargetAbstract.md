Gems_Registry_CachedArrayTargetAbstract
===============

Add&#039;s automatic caching to an registry target object.




* Class name: Gems_Registry_CachedArrayTargetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $_cacheTags

    protected array $_cacheTags = array()

Variable to add tags to the cache for cleanup.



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


### $requireArray

    protected boolean $requireArray = true

Return false on checkRegistryRequestsAnswers when the anser is not an array



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Registry_CachedArrayTargetAbstract::__construct(mixed $id)

Creates the object.



* Visibility: **public**


#### Arguments
* $id **mixed** - &lt;p&gt;Whatever identifies this object.&lt;/p&gt;



### _get

    mixed Gems_Registry_CachedArrayTargetAbstract::_get(string $name)

isset() safe array access helper function.



* Visibility: **protected**


#### Arguments
* $name **string**



### _getCacheId

    string Gems_Registry_CachedArrayTargetAbstract::_getCacheId()

Get the cacheId for the organization



* Visibility: **private**




### _has

    boolean Gems_Registry_CachedArrayTargetAbstract::_has(string $name)

array access test helper function.



* Visibility: **protected**


#### Arguments
* $name **string**



### _set

    \Gems_Registry_CachedArrayTargetAbstract Gems_Registry_CachedArrayTargetAbstract::_set(string $name, mixed $value)

Changes a value and signals the cache.



* Visibility: **protected**


#### Arguments
* $name **string**
* $value **mixed**



### checkRegistryRequestsAnswers

    boolean Gems_Registry_CachedArrayTargetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### invalidateCache

    \Gems_User_Organization Gems_Registry_CachedArrayTargetAbstract::invalidateCache()

Empty the cache of the organization



* Visibility: **public**




### loadData

    array Gems_Registry_CachedArrayTargetAbstract::loadData(mixed $id)

Load the data when the cache is empty.



* Visibility: **protected**
* This method is **abstract**.


#### Arguments
* $id **mixed**



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


