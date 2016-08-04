Gems_Form_Decorator_Tabs
===============

Display a form in a table decorator.




* Class name: Gems_Form_Decorator_Tabs
* Namespace: 
* Parent class: Zend_Form_Decorator_ViewHelper





Properties
----------


### $_cellDecorators

    protected mixed $_cellDecorators





* Visibility: **protected**


### $_options

    protected mixed $_options





* Visibility: **protected**


### $_subform

    protected mixed $_subform





* Visibility: **protected**


Methods
-------


### __construct

    void Gems_Form_Decorator_Tabs::__construct(array|\Zend_Config $options)

Constructor

Accept options during initialization.

* Visibility: **public**


#### Arguments
* $options **array|Zend_Config**



### applyDecorators

    mixed Gems_Form_Decorator_Tabs::applyDecorators(\Zend_Form_Element $element, array $decorators)





* Visibility: **private**


#### Arguments
* $element **Zend_Form_Element**
* $decorators **array**



### getCellDecorators

    mixed Gems_Form_Decorator_Tabs::getCellDecorators()





* Visibility: **public**




### getElement

    mixed Gems_Form_Decorator_Tabs::getElement()

Retrieve current element



* Visibility: **public**




### getOption

    mixed Gems_Form_Decorator_Tabs::getOption(string $key)

Retrieve a single option



* Visibility: **public**


#### Arguments
* $key **string**



### getOptions

    array Gems_Form_Decorator_Tabs::getOptions()

Retrieve decorator options



* Visibility: **public**




### loadDefaultCellDecorators

    mixed Gems_Form_Decorator_Tabs::loadDefaultCellDecorators()





* Visibility: **public**




### removeOption

    boolean Gems_Form_Decorator_Tabs::removeOption(string $key)

Delete a single option



* Visibility: **public**


#### Arguments
* $key **string**



### render

    string Gems_Form_Decorator_Tabs::render(string $content)

Render the element



* Visibility: **public**


#### Arguments
* $content **string** - &lt;p&gt;Content to decorate&lt;/p&gt;



### setConfig

    \Zend_Form_Decorator_Interface Gems_Form_Decorator_Tabs::setConfig(\Zend_Config $config)

Set decorator options from a config object



* Visibility: **public**


#### Arguments
* $config **Zend_Config**



### setElement

    \Zend_Form_Decorator_Interface Gems_Form_Decorator_Tabs::setElement(mixed $element)

Set an element to decorate

While the name is "setElement", a form decorator could decorate either
an element or a form object.

* Visibility: **public**


#### Arguments
* $element **mixed**



### setOption

    \Zend_Form_Decorator_Interface Gems_Form_Decorator_Tabs::setOption(string $key, mixed $value)

Set a single option



* Visibility: **public**


#### Arguments
* $key **string**
* $value **mixed**



### setOptions

    \Zend_Form_Decorator_Interface Gems_Form_Decorator_Tabs::setOptions(array $options)

Set decorator options from an array



* Visibility: **public**


#### Arguments
* $options **array**


