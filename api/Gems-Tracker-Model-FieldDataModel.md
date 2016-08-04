Gems\Tracker\Model\FieldDataModel
===============






* Class name: FieldDataModel
* Namespace: Gems\Tracker\Model
* Parent class: MUtil_Model_UnionModel







Methods
-------


### __construct

    mixed Gems\Tracker\Model\FieldDataModel::__construct(string $modelName, string $modelField)





* Visibility: **public**


#### Arguments
* $modelName **string** - &lt;p&gt;Hopefully unique model name&lt;/p&gt;
* $modelField **string** - &lt;p&gt;The name of the field used to store the sub model&lt;/p&gt;



### getFieldName

    string Gems\Tracker\Model\FieldDataModel::getFieldName($field, $modelName)

Get the SQL table name of the union sub model that should be used for this row.



* Visibility: **public**


#### Arguments
* $field **mixed**
* $modelName **mixed**



### getTableName

    string Gems\Tracker\Model\FieldDataModel::getTableName(string $modelName)

Get the SQL table name of the union sub model that should be used for this row.



* Visibility: **public**


#### Arguments
* $modelName **string** - &lt;p&gt;Name of the submodel&lt;/p&gt;


