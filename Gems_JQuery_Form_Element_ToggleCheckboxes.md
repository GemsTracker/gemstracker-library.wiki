Gems_JQuery_Form_Element_ToggleCheckboxes
===============

Short description for ToggleCheckboxes

Long description for class ToggleCheckboxes (if any)...


* Class name: Gems_JQuery_Form_Element_ToggleCheckboxes
* Namespace: 
* Parent class: Zend_Form_Element_Button





Properties
----------


### $helper

    public string $helper = 'toggleCheckboxes'

Use toggleCheckboxes view helper by default



* Visibility: **public**


Methods
-------


### __construct

    mixed Gems_JQuery_Form_Element_ToggleCheckboxes::__construct(\type $spec, \type $options)

Create a button to toggle all cyhackboxes found by a given jQuery selector

Specify the 'selector' in the options http://api.jquery.com/category/selectors/

Usage:
$element = new \Gems_JQuery_Form_Element_ToggleCheckboxes('name', array('selector'=>'input[name^=oid]')

* Visibility: **public**


#### Arguments
* $spec **type**
* $options **type**



### setView

    \Gems_JQuery_Form_Element_ToggleCheckboxes Gems_JQuery_Form_Element_ToggleCheckboxes::setView(\Zend_View_Interface $view)

Set the view object

Ensures that the view object has the \Gems_jQuery view helper path set.

* Visibility: **public**


#### Arguments
* $view **Zend_View_Interface**


