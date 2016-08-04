Gems_Model_RespondentRelationInstance
===============

Extends \MUtil_Registry_TargetAbstract with the ability to create PHP
callables by request an existing method using $this-&gt;methodName.




* Class name: Gems_Model_RespondentRelationInstance
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $_model

    protected \Gems_Model_RespondentRelationModel $_model

The model this instance is designed for



* Visibility: **protected**


### $_data

    protected array $_data

Holds the data for the current instance



* Visibility: **protected**


### $_defaults

    protected array $_defaults = array()

Default data, loaded by _getDefaults



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Model_RespondentRelationInstance::__construct($model, $data)





* Visibility: **public**


#### Arguments
* $model **mixed**
* $data **mixed**



### __toString

    mixed Gems_Model_RespondentRelationInstance::__toString()





* Visibility: **public**




### _getDefaults

    mixed Gems_Model_RespondentRelationInstance::_getDefaults()





* Visibility: **protected**




### afterRegistry

    mixed Gems_Model_RespondentRelationInstance::afterRegistry()





* Visibility: **public**




### getAge

    integer Gems_Model_RespondentRelationInstance::getAge(\MUtil_Date|null $date)

Returns current age or at a given date when supplied



* Visibility: **public**


#### Arguments
* $date **MUtil_Date|null**



### getBirthDate

    mixed Gems_Model_RespondentRelationInstance::getBirthDate()





* Visibility: **public**




### getEmail

    mixed Gems_Model_RespondentRelationInstance::getEmail()





* Visibility: **public**




### getFirstName

    mixed Gems_Model_RespondentRelationInstance::getFirstName()





* Visibility: **public**




### getGender

    string Gems_Model_RespondentRelationInstance::getGender()

M / F / U



* Visibility: **public**




### getGreeting

    mixed Gems_Model_RespondentRelationInstance::getGreeting($language)





* Visibility: **public**


#### Arguments
* $language **mixed**



### getHello

    mixed Gems_Model_RespondentRelationInstance::getHello($language)





* Visibility: **public**


#### Arguments
* $language **mixed**



### getLastName

    mixed Gems_Model_RespondentRelationInstance::getLastName()





* Visibility: **public**




### getRelationId

    mixed Gems_Model_RespondentRelationInstance::getRelationId()





* Visibility: **public**




### getName

    string Gems_Model_RespondentRelationInstance::getName()

Return string with first and lastname, separated with a space



* Visibility: **public**




### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


