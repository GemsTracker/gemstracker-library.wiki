Gems_JQuery_Form_Decorator_TabContainer
===============

Takes care of rendering tabs

Extension to the baseclass: In this class we merge options and attributes in order to make
selecting a tab work the change is in line 73

$Id$


* Class name: Gems_JQuery_Form_Decorator_TabContainer
* Namespace: 
* Parent class: ZendX_JQuery_Form_Decorator_TabContainer







Methods
-------


### render

    string Gems_JQuery_Form_Decorator_TabContainer::render(string $content)

Render an jQuery UI Widget element using its associated view helper

Determine view helper from 'helper' option, or, if none set, from
the element type. Then call as
helper($element->getName(), $element->getValue(), $element->getAttribs())

* Visibility: **public**


#### Arguments
* $content **string**


