Gems_Form_Decorator_Tooltip
===============

Render a tooltip as a jQuery tooltip

$Id$


* Class name: Gems_Form_Decorator_Tooltip
* Namespace: 
* Parent class: Zend_Form_Decorator_Abstract





Properties
----------


### $_escape

    protected boolean $_escape = false

Whether or not to escape the description
Default: false



* Visibility: **protected**


### $_helper

    protected string $_helper

View helper



* Visibility: **protected**


### $_placement

    protected string $_placement = 'PREPEND'

Default placement: append



* Visibility: **protected**


### $_tag

    protected string $_tag

HTML tag with which to surround description



* Visibility: **protected**


Methods
-------


### getClass

    string Gems_Form_Decorator_Tooltip::getClass()

Get class with which to define description

Defaults to 'tooltip'

* Visibility: **public**




### getHelper

    string Gems_Form_Decorator_Tooltip::getHelper()

Get view helper for rendering container



* Visibility: **public**




### getImg

    mixed Gems_Form_Decorator_Tooltip::getImg()





* Visibility: **public**




### getTag

    string Gems_Form_Decorator_Tooltip::getTag()

Get HTML tag, if any, with which to surround tooltip



* Visibility: **public**




### getEscape

    true Gems_Form_Decorator_Tooltip::getEscape()

Get escape flag



* Visibility: **public**




### render

    string Gems_Form_Decorator_Tooltip::render(string $content)

Render a tooltip



* Visibility: **public**


#### Arguments
* $content **string**



### setEscape

    \Gems_Form_Decorator_Tooltip Gems_Form_Decorator_Tooltip::setEscape(boolean $flag)

Set whether or not to escape tooltip



* Visibility: **public**


#### Arguments
* $flag **boolean**



### setTag

    \Zend_Form_Decorator_Description Gems_Form_Decorator_Tooltip::setTag(string $tag)

Set HTML tag with which to surround description



* Visibility: **public**


#### Arguments
* $tag **string**


