Gems_Default_AskAction
===============

Action controller, initialises the html object




* Class name: Gems_Default_AskAction
* Namespace: 
* Parent class: [Gems_Controller_Action](Gems_Controller_Action.md)





Properties
----------


### $currentUser

    public \Gems_User_User $currentUser





* Visibility: **public**


### $forwardSnippets

    protected mixed $forwardSnippets = 'Ask\\ShowFirstOpenSnippet'





* Visibility: **protected**


### $labelWidthFactor

    protected float $labelWidthFactor = 0.8

The width factor for the label elements.

Width = (max(characters in labels) * labelWidthFactor) . 'em'

* Visibility: **protected**


### $locale

    public \Zend_Locale $locale





* Visibility: **public**


### $tokenId

    protected \Gems_Tracker $tokenId

The current token ID

set by _initToken()

* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

The current token

set by _initToken()

* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker

The tracker

set by _initToken()

* Visibility: **protected**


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


### _initToken

    boolean Gems_Default_AskAction::_initToken()

Common handler utility to initialize tokens from parameters



* Visibility: **protected**




### displayTokenForm

    mixed Gems_Default_AskAction::displayTokenForm(\Gems_Tracker_Form_AskTokenForm $form)

Function for overruling the display of the login form.



* Visibility: **protected**


#### Arguments
* $form **[Gems_Tracker_Form_AskTokenForm](Gems_Tracker_Form_AskTokenForm.md)**



### forwardAction

    void Gems_Default_AskAction::forwardAction()

Show the user a screen with token information and a button to take at least one survey



* Visibility: **public**




### indexAction

    void Gems_Default_AskAction::indexAction()

Ask the user for a token



* Visibility: **public**




### returnAction

    mixed Gems_Default_AskAction::returnAction()

The action where survey sources should return to after survey completion



* Visibility: **public**




### takeAction

    mixed Gems_Default_AskAction::takeAction()

Duplicate of to-survey to enable separate rights



* Visibility: **public**




### tokenAction

    mixed Gems_Default_AskAction::tokenAction()

Old action mentioned on some documentation



* Visibility: **public**




### toSurveyAction

    mixed Gems_Default_AskAction::toSurveyAction()

Go directly to url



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


