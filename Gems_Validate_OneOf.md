Gems_Validate_OneOf
===============

Check for one of the two values being filled




* Class name: Gems_Validate_OneOf
* Namespace: 
* Parent class: Zend_Validate_Abstract



Constants
----------


### NEITHER

    const NEITHER = 'neither'





Properties
----------


### $_messageTemplates

    protected mixed $_messageTemplates = array(self::NEITHER => "Either '%description%' or '%fieldDescription%' must be entered.")





* Visibility: **protected**


### $_messageVariables

    protected array $_messageVariables = array('description' => '_description', 'fieldDescription' => '_fieldDescription')





* Visibility: **protected**


### $_description

    protected mixed $_description





* Visibility: **protected**


### $_fieldName

    protected string $_fieldName

The field name against which to validate



* Visibility: **protected**


### $_fieldDescription

    protected string $_fieldDescription

Description of field name against which to validate



* Visibility: **protected**


Methods
-------


### __construct

    void Gems_Validate_OneOf::__construct($description, string $fieldName, $fieldDescription)

Sets validator options



* Visibility: **public**


#### Arguments
* $description **mixed**
* $fieldName **string** - &lt;p&gt;Field name against which to validate
$param string $fieldDescription  Description of field name against which to validate&lt;/p&gt;
* $fieldDescription **mixed**



### isValid

    boolean Gems_Validate_OneOf::isValid(mixed $value, $context)

Defined by \Zend_Validate_Interface

Returns true if and only if a token has been set and the provided value
matches that token.

* Visibility: **public**


#### Arguments
* $value **mixed**
* $context **mixed**


