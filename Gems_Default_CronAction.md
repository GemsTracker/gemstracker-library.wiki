Gems_Default_CronAction
===============

Performs bulk-mail action, can be called from a cronjob




* Class name: Gems_Default_CronAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $currentUser

    public \Gems_User_User $currentUser





* Visibility: **public**


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $escort

    public \GemsEscort $escort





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

Otherwise call $this->initHtml()

* Visibility: **public**


### $util

    public \Gems_Util $util





* Visibility: **public**


### $messenger

    public \Zend_Controller_Action_Helper_FlashMessenger $messenger





* Visibility: **public**


Methods
-------


### commJob

    mixed Gems_Default_CronAction::commJob()

Perform automatic job mail



* Visibility: **public**




### cronLockAction

    mixed Gems_Default_CronAction::cronLockAction()

Action that switches the cron job lock on or off.



* Visibility: **public**




### getUserLogin

    string Gems_Default_CronAction::getUserLogin(integer $userId)

Returns the login name belonging to this user.



* Visibility: **protected**


#### Arguments
* $userId **integer**



### getUserEmail

    string Gems_Default_CronAction::getUserEmail(integer $userId)

Returns the Email belonging to this user.



* Visibility: **protected**


#### Arguments
* $userId **integer**



### indexAction

    mixed Gems_Default_CronAction::indexAction()

The general "do the jobs" action



* Visibility: **public**




### monitorAction

    mixed Gems_Default_CronAction::monitorAction()

Check job monitors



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


