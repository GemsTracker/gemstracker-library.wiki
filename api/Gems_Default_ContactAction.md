Gems_Default_ContactAction
===============

Action controller, initialises the html object




* Class name: Gems_Default_ContactAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $project

    public \Gems_Project_ProjectSettings $project





* Visibility: **public**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $messenger

    public \Zend_Controller_Action_Helper_FlashMessenger $messenger





* Visibility: **public**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### _getOrganizationsList

    \MUtil_Html_HtmlElement Gems_Default_ContactAction::_getOrganizationsList()

A list of all participating organizations.



* Visibility: **protected**




### aboutAction

    mixed Gems_Default_ContactAction::aboutAction()

Shows an about page



* Visibility: **public**




### bugsAction

    mixed Gems_Default_ContactAction::bugsAction()

Show screen telling people how to report bugs



* Visibility: **public**




### gemsAction

    mixed Gems_Default_ContactAction::gemsAction()

Show screen telling people about gems



* Visibility: **public**




### indexAction

    mixed Gems_Default_ContactAction::indexAction()

Genaral contact page



* Visibility: **public**




### supportAction

    mixed Gems_Default_ContactAction::supportAction()

Shows a support page



* Visibility: **public**




### addMessage

    \MUtil_Controller_Action Gems_Controller_Action::addMessage($message, $status)

Adds one or more messages to the session based message store.



* Visibility: **public**
* This method is defined by [Gems_Controller_Action](Gems_Controller_Action.md)


#### Arguments
* $message **mixed**
* $status **mixed**



### getMessenger

    \Zend_Controller_Action_Helper_FlashMessenger Gems_Controller_Action::getMessenger()

Returns a session based message store for adding messages to.



* Visibility: **public**
* This method is defined by [Gems_Controller_Action](Gems_Controller_Action.md)




### initHtml

    void Gems_Controller_Action::initHtml(boolean $reset)

Intializes the html component.



* Visibility: **public**
* This method is defined by [Gems_Controller_Action](Gems_Controller_Action.md)


#### Arguments
* $reset **boolean** - &lt;p&gt;Throws away any existing html output when true&lt;/p&gt;



### loadSnippetLoader

    mixed Gems_Controller_Action::loadSnippetLoader()

Stub for overruling default snippet loader initiation.



* Visibility: **protected**
* This method is defined by [Gems_Controller_Action](Gems_Controller_Action.md)




### setMessenger

    \MUtil_Controller_Action Gems_Controller_Action::setMessenger(\Zend_Controller_Action_Helper_FlashMessenger $messenger)

Set the session based message store.



* Visibility: **public**
* This method is defined by [Gems_Controller_Action](Gems_Controller_Action.md)


#### Arguments
* $messenger **Zend_Controller_Action_Helper_FlashMessenger**


