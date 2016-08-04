Gems_Form_TabSubForm
===============

A special displaygroup, to be displayed in a jQuery tab. Main difference is in the decorators.




* Class name: Gems_Form_TabSubForm
* Namespace: 
* Parent class: [Gems_Form_TableForm](Gems_Form_TableForm.md)





Properties
----------


### $_isArray

    protected boolean $_isArray = false

Whether or not form elements are members of an array



* Visibility: **protected**


### $_alternate

    private mixed $_alternate = null





* Visibility: **private**


### $_autosubmit

    protected array $_autosubmit = null

If set this holds the url and targetid for the autosubmit



* Visibility: **protected**


Methods
-------


### __call

    \Gems_Form_TabSubForm Gems_Form_TabSubForm::__call(\type $method, \type $args)

For backward compatibility, allow \MUtil_Html calls to set or append to the title



* Visibility: **public**


#### Arguments
* $method **type**
* $args **type**



### fixDecorators

    mixed Gems_Form_TableForm::fixDecorators()

Fix the decorators so we get the table layout we want. Normally this is called
only once when rendering the form.



* Visibility: **public**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)




### loadDefaultDecorators

    void Gems_Form_TableForm::loadDefaultDecorators()

Load default decorators



* Visibility: **public**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)




### doRowElement

    string Gems_Form_TableForm::doRowElement(string $content, \Zend_Form_Element $element, array $options)





* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $content **string**
* $element **Zend_Form_Element**
* $options **array**



### doRowDisplayGroup

    mixed Gems_Form_TableForm::doRowDisplayGroup($content, $element, array $options)





* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $content **mixed**
* $element **mixed**
* $options **array**



### doRow

    mixed Gems_Form_TableForm::doRow($content, $label, $class, $element)





* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $content **mixed**
* $label **mixed**
* $class **mixed**
* $element **mixed**



### _fixDecoratorDisplayGroup

    mixed Gems_Form_TableForm::_fixDecoratorDisplayGroup($element)





* Visibility: **protected**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $element **mixed**



### _fixDecoratorElement

    mixed Gems_Form_TableForm::_fixDecoratorElement($element)





* Visibility: **protected**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $element **mixed**



### _fixDecoratorHiddenSubmit

    mixed Gems_Form_TableForm::_fixDecoratorHiddenSubmit($element)





* Visibility: **protected**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $element **mixed**



### _fixDecoratorHtml

    mixed Gems_Form_TableForm::_fixDecoratorHtml($element)





* Visibility: **protected**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $element **mixed**



### _getImportantDecorator

    null|\Zend_Form_Decorator_Abstract Gems_Form_TableForm::_getImportantDecorator(\Zend_Form_Element $element)

Get a ViewHelper or ZendX decorator to add in front of the decorator chain



* Visibility: **private**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $element **Zend_Form_Element**



### addDisplayGroup

    \Gems_Form_TabSubForm Gems_Form_TableForm::addDisplayGroup(array $elements, string $name, array $options)

Add a display group to the subform

This allows to render multiple fields in one table cell. Provide a description to set the label for
the group. When the special option showLabels is set to true, inside the tabel cell all fields will
still show their own label.

Example:
<code>
$this->addDisplayGroup(array('firstname', 'infix', 'lastname'), 'name_group', array('description'=>'Name', 'showLabels'=>true);
</code>
This would result in a two cell table row, with first cell the description of the group 'Name' and in the
second cell the three input boxes, with their label in front. If you leave the showLabels out, you will get
just three inputboxes for the name parts.

* Visibility: **public**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $elements **array** - &lt;p&gt;Array with names of the fields you want to add&lt;/p&gt;
* $name **string** - &lt;p&gt;The (unique) name for this new group&lt;/p&gt;
* $options **array** - &lt;p&gt;An array of key=&gt;value options to set for the group&lt;/p&gt;



### render

    string Gems_Form_TableForm::render(\Zend_View_Interface $view)

Fix the decorators the first time we try to render the form



* Visibility: **public**
* This method is defined by [Gems_Form_TableForm](Gems_Form_TableForm.md)


#### Arguments
* $view **Zend_View_Interface**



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


