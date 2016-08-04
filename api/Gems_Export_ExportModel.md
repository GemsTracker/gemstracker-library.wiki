Gems_Export_ExportModel
===============






* Class name: Gems_Export_ExportModel
* Namespace: 
* Parent class: MUtil_Model_ModelAbstract







Methods
-------


### __construct

    mixed Gems_Export_ExportModel::__construct()





* Visibility: **public**




### _load

    array Gems_Export_ExportModel::_load(array $filter, array $sort)

Returns a nested array containing the items requested.



* Visibility: **protected**


#### Arguments
* $filter **array** - &lt;p&gt;Filter array, num keys contain fixed expresions, text keys are equal or one of filters&lt;/p&gt;
* $sort **array** - &lt;p&gt;Sort array field name =&gt; sort type&lt;/p&gt;



### _save

    array Gems_Export_ExportModel::_save(array $newValues, array $filter)

Save a single model item.



* Visibility: **protected**


#### Arguments
* $newValues **array** - &lt;p&gt;The values to store for a single model item.&lt;/p&gt;
* $filter **array** - &lt;p&gt;If the filter contains old key values these are used
to decide on update versus insert.&lt;/p&gt;



### delete

    mixed Gems_Export_ExportModel::delete($filter)





* Visibility: **public**


#### Arguments
* $filter **mixed**



### hasNew

    mixed Gems_Export_ExportModel::hasNew()





* Visibility: **public**



