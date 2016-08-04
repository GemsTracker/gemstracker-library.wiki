Gems\Agenda\Filter\FieldLikeModelDependency
===============

Default dependency for any AppointFilter




* Class name: FieldLikeModelDependency
* Namespace: Gems\Agenda\Filter
* Parent class: [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)





Properties
----------


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $_dependentOn

    protected array $_dependentOn = array('gaf_class')

Array of name => name of items dependency depends on.

Can be overriden in sub class

* Visibility: **protected**


### $_fieldCount

    protected integer $_fieldCount = 4

The number of gaf_filter_textN fields/



* Visibility: **protected**


### $_maxNameCalcLength

    protected integer $_maxNameCalcLength = 200

The maximum length of the calculated name



* Visibility: **protected**


Methods
-------


### calcultateName

    \Zend_Date Gems\Agenda\FilterModelDependencyAbstract::calcultateName(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### getFieldLabels

    array Gems\Agenda\Filter\FieldLikeModelDependency::getFieldLabels()

Get the field names in appontments with their labels as the value



* Visibility: **public**




### getFilterClass

    string Gems\Agenda\FilterModelDependencyAbstract::getFilterClass()

Get the class name for the filters, the part after *_Agenda_Filter_



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)




### getFilterName

    string Gems\Agenda\FilterModelDependencyAbstract::getFilterName()

Get the name for this filter class



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)




### getTextSettings

    array Gems\Agenda\FilterModelDependencyAbstract::getTextSettings()

Get the settings for the gaf_filter_textN fields

Fields not in this array are not shown in any way

* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)




### afterRegistry

    void Gems\Agenda\FilterModelDependencyAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)




### calcultateAndCheckName

    \Zend_Date Gems\Agenda\FilterModelDependencyAbstract::calcultateAndCheckName(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that returns the input
date as a valid date.



* Visibility: **public**
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### setMaximumCalcLength

    \Gems\Agenda\FilterModelDependencyAbstract Gems\Agenda\FilterModelDependencyAbstract::setMaximumCalcLength(integer $length)

Set the maximum length of the calculated name field



* Visibility: **public**
* This method is defined by [Gems\Agenda\FilterModelDependencyAbstract](Gems-Agenda-FilterModelDependencyAbstract.md)


#### Arguments
* $length **integer**


