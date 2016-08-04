Gems_Default_UpgradeAction
===============

This controller handles applying upgrades to the project




* Class name: Gems_Default_UpgradeAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $_upgrades

    protected \Gems_Upgrades $_upgrades





* Visibility: **protected**


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $useHtmlView

    public boolean $useHtmlView = true

Set to true in child class for automatic creation of $this->html.

To initiate the use of $this->html from the code call $this->initHtml()

Overrules $useRawOutput.

* Visibility: **public**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $messenger

    public \Zend_Controller_Action_Helper_FlashMessenger $messenger





* Visibility: **public**


### $util

    public \Gems_Util $util





* Visibility: **public**


Methods
-------


### compatibilityReportAction

    mixed Gems_Default_UpgradeAction::compatibilityReportAction()

Show a compatibility report



* Visibility: **public**




### executeAction

    mixed Gems_Default_UpgradeAction::executeAction($from, $to)

Executes the upgrades for a certain context

optional: give from and to levels

usage: execute/context/<context>{/from/int/to/int}

* Visibility: **protected**


#### Arguments
* $from **mixed**
* $to **mixed**



### executeAllAction

    mixed Gems_Default_UpgradeAction::executeAllAction()

Proxy for the menu



* Visibility: **public**




### executeFromAction

    mixed Gems_Default_UpgradeAction::executeFromAction()

Proxy for the menu



* Visibility: **public**




### executeLastAction

    mixed Gems_Default_UpgradeAction::executeLastAction()

Proxy for the menu



* Visibility: **public**




### executeOneAction

    mixed Gems_Default_UpgradeAction::executeOneAction()

Proxy for the menu



* Visibility: **public**




### executeToAction

    mixed Gems_Default_UpgradeAction::executeToAction()

Proxy for the menu



* Visibility: **public**




### init

    mixed Gems_Default_UpgradeAction::init()





* Visibility: **public**




### indexAction

    mixed Gems_Default_UpgradeAction::indexAction()

Overview of available contexts, max upgrade level and achieved upgrade level



* Visibility: **public**




### showAction

    mixed Gems_Default_UpgradeAction::showAction()

Show the upgrades and level for a certain context

Usage: show/context/<context>

* Visibility: **public**




### getTopicTitle

    mixed Gems_Default_UpgradeAction::getTopicTitle()





* Visibility: **public**




### getTopic

    mixed Gems_Default_UpgradeAction::getTopic($n)





* Visibility: **public**


#### Arguments
* $n **mixed**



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


