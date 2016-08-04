Gems_TabForm
===============

Creates a form using tab-layout where each tab is a subform




* Class name: Gems_TabForm
* Namespace: 
* Parent class: [Gems_Form](Gems_Form.md)



Constants
----------


### GROUP_OTHER

    const GROUP_OTHER = 'not_in_tab'





Properties
----------


### $currentTab

    private \Gems_Form_TabSubForm $currentTab = null

Holds the last tab we added information to



* Visibility: **private**


### $_autosubmit

    protected array $_autosubmit = null

If set this holds the url and targetid for the autosubmit



* Visibility: **protected**


Methods
-------


### __construct

    void Gems_Form::__construct(mixed $options)

Constructor

Registers form view helper as decorator

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $options **mixed**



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



### addTab

    \Gems_Form_TabSubForm Gems_TabForm::addTab(string $name, string $title)

Add a tab to the form



* Visibility: **public**


#### Arguments
* $name **string**
* $title **string**



### addToOtherGroup

    \Gems_TabForm Gems_TabForm::addToOtherGroup(mixed $element)

Add to the group all non-tab elements are in



* Visibility: **public**


#### Arguments
* $element **mixed**



### addDisplayGroup

    \Gems_TabForm|\Gems_Form_TabSubForm Gems_TabForm::addDisplayGroup(array $elements, string $name, array|\Zend_Config $options)

Add an element to the form, when a tab (subform) had been added, it will return
the subform instead of the form, keep this in mind when chaining methods



* Visibility: **public**


#### Arguments
* $elements **array**
* $name **string**
* $options **array|Zend_Config**



### getDisplayGroup

    \Zend_Form_DisplayGroup|null Gems_TabForm::getDisplayGroup(string $name)

Return a display group, use recursive search in subforms to provide a transparent experience
with tabs



* Visibility: **public**


#### Arguments
* $name **string**



### getElement

    \Zend_Form_Element|null Gems_TabForm::getElement(string $name)

Retrieve a single element, use recursive search in subforms to provide a transparent experience
with tabs



* Visibility: **public**


#### Arguments
* $name **string**



### getTab

    \Gems_Form_TabSubForm Gems_TabForm::getTab(string $name)

Retrieve a named tab (subform) and set the active tab to this one



* Visibility: **public**


#### Arguments
* $name **string**



### loadDefaultDecorators

    void Gems_TabForm::loadDefaultDecorators()

Load the default decorators



* Visibility: **public**




### resetContext

    mixed Gems_TabForm::resetContext()

Reset the currentTab to be the main form again

As addElement and addDisplayGroup provide a fluent way of working with subforms
we need to provide a method to skip back to the main form again.

* Visibility: **public**




### selectTab

    mixed Gems_TabForm::selectTab(integer $tabIdx)

Select a tab by it's numerical index



* Visibility: **public**


#### Arguments
* $tabIdx **integer**



### setVerbose

    mixed Gems_TabForm::setVerbose(boolean $bool)

Set the form to be verbose, showing above the form what tabs have errors and
possibly add custom (sub)formlevel error messages



* Visibility: **public**


#### Arguments
* $bool **boolean**



### setView

    \Gems_TabForm Gems_TabForm::setView(\Zend_View_Interface $view)

Set the view object



* Visibility: **public**


#### Arguments
* $view **Zend_View_Interface**



### getValues

    array Gems_TabForm::getValues(boolean $suppressArrayNotation)

Retrieve all form element values

Fix for ZF error where subform values will be pushed into an array with key: formname
for compatibility both are now in the result array

* Visibility: **public**


#### Arguments
* $suppressArrayNotation **boolean**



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


