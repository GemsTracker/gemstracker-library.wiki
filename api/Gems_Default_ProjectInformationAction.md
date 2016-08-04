Gems_Default_ProjectInformationAction
===============

Action controller, initialises the html object




* Class name: Gems_Default_ProjectInformationAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $accesslog

    public \Gems_AccessLog $accesslog





* Visibility: **public**


### $escort

    public \GemsEscort $escort





* Visibility: **public**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $project

    public \Gems_Project_ProjectSettings $project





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


### _getData

    array Gems_Default_ProjectInformationAction::_getData()

Returns the data to show in the index action

Allows to easily add or modifiy the information at project level

* Visibility: **protected**




### _showTable

    mixed Gems_Default_ProjectInformationAction::_showTable($caption, $data, $nested)





* Visibility: **protected**


#### Arguments
* $caption **mixed**
* $data **mixed**
* $nested **mixed**



### _showText

    mixed Gems_Default_ProjectInformationAction::_showText(string $caption, string $logFile, string $emptyLabel)

Helper function to show content of a text file



* Visibility: **protected**


#### Arguments
* $caption **string**
* $logFile **string**
* $emptyLabel **string**



### changelogAction

    mixed Gems_Default_ProjectInformationAction::changelogAction()

Show the project specific change log



* Visibility: **public**




### changelogGemsAction

    mixed Gems_Default_ProjectInformationAction::changelogGemsAction()

Show the GemsTracker change log



* Visibility: **public**




### errorsAction

    mixed Gems_Default_ProjectInformationAction::errorsAction()





* Visibility: **public**




### getDirInfo

    string Gems_Default_ProjectInformationAction::getDirInfo(string $directory)

Tell all about it



* Visibility: **protected**


#### Arguments
* $directory **string**



### indexAction

    mixed Gems_Default_ProjectInformationAction::indexAction()





* Visibility: **public**




### maintenanceAction

    mixed Gems_Default_ProjectInformationAction::maintenanceAction()

Action that switches the maintenance lock on or off.



* Visibility: **public**




### cachecleanAction

    mixed Gems_Default_ProjectInformationAction::cachecleanAction()





* Visibility: **public**




### phpAction

    mixed Gems_Default_ProjectInformationAction::phpAction()





* Visibility: **public**




### phpErrorsAction

    mixed Gems_Default_ProjectInformationAction::phpErrorsAction()





* Visibility: **public**




### projectAction

    mixed Gems_Default_ProjectInformationAction::projectAction()





* Visibility: **public**




### sessionAction

    mixed Gems_Default_ProjectInformationAction::sessionAction()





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


