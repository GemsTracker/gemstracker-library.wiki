Gems_Model_Type_EncryptedField
===============






* Class name: Gems_Model_Type_EncryptedField
* Namespace: 





Properties
----------


### $findValue

    protected array $findValue

Array encryption value field name => encryption method field name



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $valueMask

    protected boolean $valueMask

Shoudl the value be masked?



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Model_Type_EncryptedField::__construct(\Gems_Project_ProjectSettings $project, $valueMask)





* Visibility: **public**


#### Arguments
* $project **[Gems_Project_ProjectSettings](Gems_Project_ProjectSettings.md)**
* $valueMask **mixed**



### apply

    \Gems_Model_Type_EncryptedField Gems_Model_Type_EncryptedField::apply(\MUtil_Model_ModelAbstract $model, string $valueField, $methodField)

Use this function for a default application of this type to the model



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract**
* $valueField **string** - &lt;p&gt;The field containing the value to be encrypted&lt;/p&gt;
&lt;h1&gt;param string $methodField the field storing the method of encryption&lt;/h1&gt;
* $methodField **mixed**



### loadValue

    \MUtil_Date|\Zend_Db_Expr|string Gems_Model_Type_EncryptedField::loadValue(mixed $value, boolean $isNew, string $name, array $context, boolean $isPost)

A ModelAbstract->setOnLoad() function that takes care of transforming a
dateformat read from the database to a \Zend_Date format

If empty or \Zend_Db_Expression (after save) it will return just the value
currently there are no checks for a valid date format.

* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;
* $isPost **boolean** - &lt;p&gt;True when passing on post data&lt;/p&gt;



### saveEncryption

    \Zend_Date Gems_Model_Type_EncryptedField::saveEncryption(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### saveValue

    \Zend_Date Gems_Model_Type_EncryptedField::saveValue(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### whenEncryption

    \Zend_Date Gems_Model_Type_EncryptedField::whenEncryption(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;


