Gems_Controller_ModelActionAbstract
===============

Extends the standard \MUtil_Controller_ModelActionAbstract with parameters
and functions for working with loader and menu items.




* Class name: Gems_Controller_ModelActionAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Controller_ModelActionAbstract





Properties
----------


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### createForm

    \Gems_Form Gems_Controller_ModelActionAbstract::createForm(mixed $options)





* Visibility: **protected**


#### Arguments
* $options **mixed**



### createMenuLinks

    mixed Gems_Controller_ModelActionAbstract::createMenuLinks($includeLevel, $parentLabel)





* Visibility: **protected**


#### Arguments
* $includeLevel **mixed**
* $parentLabel **mixed**



### findAllowedMenuItem

    mixed Gems_Controller_ModelActionAbstract::findAllowedMenuItem($action)





* Visibility: **protected**


#### Arguments
* $action **mixed**



### getInstanceId

    mixed Gems_Controller_ModelActionAbstract::getInstanceId()

Return the current request ID, if any.

Overrule this function if the last item in the page title
should be something other than te value of
\MUtil_Model::REQUEST_ID.

* Visibility: **public**




### getTitle

    string Gems_Controller_ModelActionAbstract::getTitle(string $separator)

Returns the current html/head/title for this page.

If the title is an array the seperator concatenates the parts.

* Visibility: **public**


#### Arguments
* $separator **string**



### getTopic

    \$string Gems_Controller_ModelActionAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model.



* Visibility: **public**
* This method is **abstract**.


#### Arguments
* $count **integer**



### getTopicTitle

    mixed Gems_Controller_ModelActionAbstract::getTopicTitle()

Helper function to allow generalized treatment of the header.

return $string

* Visibility: **public**
* This method is **abstract**.




### initHtml

    void Gems_Controller_ModelActionAbstract::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Controller_ModelActionAbstract::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**



