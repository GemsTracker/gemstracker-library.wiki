Gems_Default_IndexAction
===============

Index controller, this one handles the default login / logout actions




* Class name: Gems_Default_IndexAction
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


### $labelWidthFactor

    protected float $labelWidthFactor = null

The width factor for the label elements.

Width = (max(characters in labels) * labelWidthFactor) . 'em'

* Visibility: **protected**


### $layeredLogin

    protected boolean $layeredLogin = false

Use a flat login (false = default) or a layered login where you first
select a parent organization and then see a list of child organizations.



* Visibility: **protected**


### $organizationMaxLines

    protected integer $organizationMaxLines = 6

For small numbers of organizations a multiline selectbox will be nice. This
setting handles how many lines will display at once. Use 1 for the normal
dropdown selectbox



* Visibility: **protected**


### $returnToLoginAfterReset

    protected boolean $returnToLoginAfterReset = true

When true, the rese4t form returns to the login page after sending a change request



* Visibility: **protected**


### $showPasswordLostButton

    protected boolean $showPasswordLostButton = true

The default behaviour for showing a lost password button



* Visibility: **protected**


### $showTokenButton

    protected boolean $showTokenButton = true

The default behaviour for showing an 'ask token' button



* Visibility: **protected**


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


### createLoginForm

    \Gems_User_Form_LoginForm Gems_Default_IndexAction::createLoginForm(boolean $showToken, boolean $showPasswordLost)

Returns a login form



* Visibility: **protected**


#### Arguments
* $showToken **boolean** - &lt;p&gt;Optional, show &#039;Ask token&#039; button, $this-&gt;showTokenButton is used when not specified&lt;/p&gt;
* $showPasswordLost **boolean** - &lt;p&gt;Optional, show &#039;Lost password&#039; button, $this-&gt;showPasswordLostButton is used when not specified&lt;/p&gt;



### createResetRequestForm

    \Gems_User_Form_ResetForm Gems_Default_IndexAction::createResetRequestForm()

Gets a reset password form.



* Visibility: **protected**




### displayLoginForm

    mixed Gems_Default_IndexAction::displayLoginForm(\Gems_User_Form_LoginForm $form)

Function for overruling the display of the login form.



* Visibility: **protected**


#### Arguments
* $form **[Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)**



### displayResetForm

    mixed Gems_Default_IndexAction::displayResetForm(\Gems_Form_AutoLoadFormAbstract $form, mixed $errors)

Function for overruling the display of the reset form.



* Visibility: **protected**


#### Arguments
* $form **[Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)** - &lt;p&gt;Rset password or reset request form&lt;/p&gt;
* $errors **mixed**



### getChildOrganizationDescription

    string Gems_Default_IndexAction::getChildOrganizationDescription()

Modify this to set a new title for the child organization element
if you use layered login



* Visibility: **public**




### getTopOrganizationDescription

    string Gems_Default_IndexAction::getTopOrganizationDescription()

Modify this to set a new title for the top organization element
if you use layered login



* Visibility: **public**




### indexAction

    mixed Gems_Default_IndexAction::indexAction()

Dummy: always rerouted by GemsEscort



* Visibility: **public**




### loginAction

    mixed Gems_Default_IndexAction::loginAction()

Default login page



* Visibility: **public**




### logoffAction

    mixed Gems_Default_IndexAction::logoffAction()

Default logoff action



* Visibility: **public**




### resetpasswordAction

    mixed Gems_Default_IndexAction::resetpasswordAction()

Reset password page.



* Visibility: **public**




### sendUserResetEMail

    mixed Gems_Default_IndexAction::sendUserResetEMail(\Gems_User_User $user)

Send the user an e-mail with a link for password reset



* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**



### setCurrentOrganizationTo

    mixed Gems_Default_IndexAction::setCurrentOrganizationTo(\Gems_User_User $user)

Helper function to safely switch org during login



* Visibility: **protected**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**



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


