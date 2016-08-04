Gems_Form_AutoLoadFormAbstract
===============

Adds default element loading to standard form




* Class name: Gems_Form_AutoLoadFormAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: [Gems_Form](Gems_Form.md)





Properties
----------


### $_submitFieldName

    protected string $_submitFieldName = 'button'

The field name for the submit element.



* Visibility: **protected**


### $loadDefault

    protected boolean $loadDefault = true

When true all elements are loaded after initiation.



* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $_autosubmit

    protected array $_autosubmit = null

If set this holds the url and targetid for the autosubmit



* Visibility: **protected**


Methods
-------


### afterRegistry

    void Gems_Form_AutoLoadFormAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getLoadDefault

    boolean Gems_Form_AutoLoadFormAbstract::getLoadDefault($loadDefault)

When true all elements are loaded after initiation.



* Visibility: **public**


#### Arguments
* $loadDefault **mixed**



### getSubmitButton

    \Zend_Form_Element_Submit Gems_Form_AutoLoadFormAbstract::getSubmitButton()

Returns/sets a submit button.



* Visibility: **public**




### getSubmitButtonLabel

    string Gems_Form_AutoLoadFormAbstract::getSubmitButtonLabel()

Returns the label for the submitbutton



* Visibility: **public**
* This method is **abstract**.




### loadDefaultElements

    \Gems_Form_AutoLoadFormAbstract Gems_Form_AutoLoadFormAbstract::loadDefaultElements()

The function loads the elements for this form



* Visibility: **public**
* This method is **abstract**.




### setLoadDefault

    \Gems_User_Form_LoginForm Gems_Form_AutoLoadFormAbstract::setLoadDefault(boolean $loadDefault)

When true all elements are loaded after initiation.

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $loadDefault **boolean**



### __construct

    void Gems_Form::__construct(mixed $options)

Constructor

Registers form view helper as decorator

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $options **mixed**



### activateBootstrap

    mixed Gems_Form::activateBootstrap()





* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### _activateJQueryView

    mixed Gems_Form::_activateJQueryView(\Zend_View_Interface $view)





* Visibility: **protected**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $view **Zend_View_Interface**



### _enableAutoSubmitElement

    mixed Gems_Form::_enableAutoSubmitElement(mixed $element)

Change all elements into an autosubmit element

Call only when $_autoSubmit is set

* Visibility: **private**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $element **mixed**



### activateJQuery

    \MUtil_Form Gems_Form::activateJQuery()

Activate JQuery for this form



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### addElement

    \Zend_Form Gems_Form::addElement(string|\Zend_Form_Element $element, string $name, array|\Zend_Config $options)

Add a new element

$element may be either a string element type, or an object of type
\Zend_Form_Element. If a string element type is provided, $name must be
provided, and $options may be optionally provided for configuring the
element.

If a \Zend_Form_Element is provided, $name may be optionally provided,
and any provided $options will be ignored.

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $element **string|Zend_Form_Element**
* $name **string**
* $options **array|Zend_Config**



### getAutoSubmit

    array Gems_Form::getAutoSubmit()

Get the autosubmit arguments (if any)



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### isAutoSubmit

    boolean Gems_Form::isAutoSubmit()

Is this a form that autosubmits?



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### setAutoSubmit

    mixed Gems_Form::setAutoSubmit(mixed $submitUrl, mixed $targetId, $selective)

Change the form into an autosubmit form



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $submitUrl **mixed** - &lt;p&gt;Url as \MUtil_Html_UrlArrayAttribute, array or string&lt;/p&gt;
* $targetId **mixed** - &lt;p&gt;Id of html element whose content is replaced by the submit result: \MUtil_Html_ElementInterface or string&lt;/p&gt;
* $selective **mixed**


