Gems_Validate_ValidPeriodEndValidator
===============






* Class name: Gems_Validate_ValidPeriodEndValidator
* Namespace: 
* Parent class: Zend_Validate_Abstract



Constants
----------


### DIRECTION_NEG

    const DIRECTION_NEG = 'dirNeg'





### DIRECTION_POS

    const DIRECTION_POS = 'dirPos'





Properties
----------


### $_messageTemplates

    protected mixed $_messageTemplates = array(self::DIRECTION_NEG => "End difference must earlier than start difference.", self::DIRECTION_POS => "End difference must later than start difference.")





* Visibility: **protected**


### $_minField

    private mixed $_minField





* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Validate_ValidPeriodEndValidator::__construct($minField, $minUnit, $maxUnit, $message)





* Visibility: **public**


#### Arguments
* $minField **mixed**
* $minUnit **mixed**
* $maxUnit **mixed**
* $message **mixed**



### isValid

    boolean Gems_Validate_ValidPeriodEndValidator::isValid(mixed $value, $context)

Defined by \Zend_Validate_Interface

Returns true if and only if a token has been set and the provided value
matches that token.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**


