Gems_Selector_SelectorField
===============






* Class name: Gems_Selector_SelectorField
* Namespace: 





Properties
----------


### $class

    protected mixed $class





* Visibility: **protected**


### $default

    protected mixed $default





* Visibility: **protected**


### $filter

    protected mixed $filter





* Visibility: **protected**


### $label

    protected mixed $label





* Visibility: **protected**


### $labelClass

    protected mixed $labelClass





* Visibility: **protected**


### $name

    protected mixed $name





* Visibility: **protected**


### $sql

    protected mixed $sql





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Selector_SelectorField::__construct($name)





* Visibility: **public**


#### Arguments
* $name **mixed**



### getClass

    mixed Gems_Selector_SelectorField::getClass()





* Visibility: **public**




### getDefault

    mixed Gems_Selector_SelectorField::getDefault()





* Visibility: **public**




### getFilter

    mixed Gems_Selector_SelectorField::getFilter()





* Visibility: **public**




### getHRef

    mixed Gems_Selector_SelectorField::getHRef(\MUtil_Lazy_RepeatableInterface $repeater, array $url)





* Visibility: **public**


#### Arguments
* $repeater **MUtil_Lazy_RepeatableInterface**
* $url **array**



### getLabel

    mixed Gems_Selector_SelectorField::getLabel()





* Visibility: **public**




### getLabelClass

    mixed Gems_Selector_SelectorField::getLabelClass()





* Visibility: **public**




### getSQL

    mixed Gems_Selector_SelectorField::getSQL()





* Visibility: **public**




### setClass

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setClass(string $class)





* Visibility: **public**


#### Arguments
* $class **string**



### setFilter

    mixed Gems_Selector_SelectorField::setFilter($filter)





* Visibility: **public**


#### Arguments
* $filter **mixed**



### setLabel

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setLabel(string $label)





* Visibility: **public**


#### Arguments
* $label **string**



### setLabelClass

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setLabelClass(string $class)





* Visibility: **public**


#### Arguments
* $class **string**



### setSQL

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setSQL(string|\Zend_Db_Expr $sql)





* Visibility: **public**


#### Arguments
* $sql **string|Zend_Db_Expr**



### setSQLFunction

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setSQLFunction(string $function, string $calculation, string $round, $default)





* Visibility: **public**


#### Arguments
* $function **string**
* $calculation **string**
* $round **string**
* $default **mixed**



### setToAverage

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToAverage(string $calculation, integer|null $round, mixed $default)





* Visibility: **public**


#### Arguments
* $calculation **string**
* $round **integer|null**
* $default **mixed**



### setToCount

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToCount(string $calculation, mixed $default)





* Visibility: **public**


#### Arguments
* $calculation **string**
* $default **mixed**



### setToMaximum

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToMaximum(string $calculation, integer|null $round, mixed $default)





* Visibility: **public**


#### Arguments
* $calculation **string**
* $round **integer|null**
* $default **mixed**



### setToMinimum

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToMinimum(string $calculation, integer|null $round, mixed $default)





* Visibility: **public**


#### Arguments
* $calculation **string**
* $round **integer|null**
* $default **mixed**



### setToSum

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToSum(string $calculation, integer|null $round, mixed $default)





* Visibility: **public**


#### Arguments
* $calculation **string**
* $round **integer|null**
* $default **mixed**



### setToSumWhen

    \Gems_Selector_SelectorField Gems_Selector_SelectorField::setToSumWhen(string $condition, mixed $field, integer|null $round, mixed $default)





* Visibility: **public**


#### Arguments
* $condition **string**
* $field **mixed** - &lt;p&gt;The field or constant to add to the sum when $condition is true.&lt;/p&gt;
* $round **integer|null**
* $default **mixed**


