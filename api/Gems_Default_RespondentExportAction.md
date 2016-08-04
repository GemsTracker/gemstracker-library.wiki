Gems_Default_RespondentExportAction
===============

Standard controller to export respondent data to html




* Class name: Gems_Default_RespondentExportAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $useHtmlView

    public mixed $useHtmlView = true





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


### indexAction

    mixed Gems_Default_RespondentExportAction::indexAction()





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


