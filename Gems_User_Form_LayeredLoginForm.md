Gems_User_Form_LayeredLoginForm
===============

A layered login form, useful when organizations have some kind of
hierarchy




* Class name: Gems_User_Form_LayeredLoginForm
* Namespace: 
* Parent class: [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)





Properties
----------


### $db

    public \Zend_Db_Adapter_Abstract $db





* Visibility: **public**


### $topOrganizationFieldName

    public string $topOrganizationFieldName = 'toporganization'

The field name for the top organization element.



* Visibility: **public**


### $topOrganizationDescription

    public string $topOrganizationDescription = null

The label for the top-organization element



* Visibility: **public**


### $childOrganizationDescription

    public string $childOrganizationDescription = null

The label for the child-organization element



* Visibility: **public**


### $_lostPasswordFieldName

    protected string $_lostPasswordFieldName = 'lost_password'

The field name for the lost password element.



* Visibility: **protected**


### $_tokenFieldName

    protected string $_tokenFieldName = 'token_link'

The field name for the token element.



* Visibility: **protected**


### $passwordFieldName

    public string $passwordFieldName = 'password'

The field name for the password element.



* Visibility: **public**


### $showPasswordLost

    protected boolean $showPasswordLost = true

The default behaviour for showing a lost password button



* Visibility: **protected**


### $showToken

    protected boolean $showToken = true

The default behaviour for showing an 'ask token' button



* Visibility: **protected**


### $_organizationFromUrl

    protected boolean $_organizationFromUrl = false

When true the organization was derived from the the url



* Visibility: **protected**


### $_user

    protected \Gems_User_User $_user





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $organizationFieldName

    public string $organizationFieldName = 'organization'

The field name for the organization element.



* Visibility: **public**


### $organizationMaxLines

    protected integer $organizationMaxLines = 6

For small numbers of organizations a multiline selectbox will be nice. This
setting handles how many lines will display at once. Use 1 for the normal
dropdown selectbox



* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


### $usernameFieldName

    public string $usernameFieldName = 'userlogin'

The field name for the username element.



* Visibility: **public**


### $util

    protected \Zend_Util $util





* Visibility: **protected**


### $_submitFieldName

    protected string $_submitFieldName = 'button'

The field name for the submit element.



* Visibility: **protected**


### $loadDefault

    protected boolean $loadDefault = true

When true all elements are loaded after initiation.



* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $_autosubmit

    protected array $_autosubmit = null

If set this holds the url and targetid for the autosubmit



* Visibility: **protected**


Methods
-------


### getChildOrganisations

    array Gems_User_Form_LayeredLoginForm::getChildOrganisations(integer $parentId)

Return array of organizations that are a child of the given parentId



* Visibility: **public**


#### Arguments
* $parentId **integer**



### getCurrentOrganizationId

    integer Gems_User_Form_OrganizationFormAbstract::getCurrentOrganizationId()

Returns the organization id that should currently be used for this form.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### getCurrentTopOrganizationId

    integer Gems_User_Form_LayeredLoginForm::getCurrentTopOrganizationId()

Returns the top organization id that should currently be used for this form.



* Visibility: **public**




### getOrganizationElement

    \Zend_Form_Element_Xhtml Gems_User_Form_OrganizationFormAbstract::getOrganizationElement()

Returns/sets an element for determining / selecting the organization.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### getParentId

    mixed Gems_User_Form_LayeredLoginForm::getParentId()





* Visibility: **public**




### getTopOrganisations

    array Gems_User_Form_LayeredLoginForm::getTopOrganisations()

Return a list of organizations that are considered top-organizations, in this
case organizations that are not accessible by others as they are considered
the children of the top organizations. Feel free to modify to suit your
needs.



* Visibility: **public**




### getTopOrganizationElement

    null|\Zend_Form_Element_Select Gems_User_Form_LayeredLoginForm::getTopOrganizationElement()

Returns/sets an element for determining / selecting the top-organization.



* Visibility: **public**




### loadDefaultElements

    \Gems_Form_AutoLoadFormAbstract Gems_Form_AutoLoadFormAbstract::loadDefaultElements()

The function loads the elements for this form



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### setChildOrganizationDescription

    \Gems_User_Form_LayeredLoginForm Gems_User_Form_LayeredLoginForm::setChildOrganizationDescription(string $description)

Set the label for the child organization element

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $description **string**



### setTopOrganizationDescription

    \Gems_User_Form_LayeredLoginForm Gems_User_Form_LayeredLoginForm::setTopOrganizationDescription(string $description)

Set the label for the top organization element

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $description **string**



### __construct

    void Gems_Form::__construct(mixed $options)

Constructor

Registers form view helper as decorator

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $options **mixed**



### getLostPasswordElement

    \MUtil_Form_Element_Html Gems_User_Form_LoginForm::getLostPasswordElement()

Returns/sets a link to the reset password page



* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)




### getLostPasswordLink

    \MUtil_Html_AElement Gems_User_Form_LoginForm::getLostPasswordLink()

Returns an html link to the reset password page



* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)




### getPasswordElement

    \Zend_Form_Element_Password Gems_User_Form_LoginForm::getPasswordElement()

Returns/sets a password element.



* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)




### getSubmitButtonLabel

    string Gems_Form_AutoLoadFormAbstract::getSubmitButtonLabel()

Returns the label for the submitbutton



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### getTokenElement

    \MUtil_Form_Element_Html Gems_User_Form_LoginForm::getTokenElement()

Returns/sets a link for the token input page.



* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)




### getTokenLink

    \MUtil_Html_AElement Gems_User_Form_LoginForm::getTokenLink()

Returns an html link for the token input page.



* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)




### setShowPasswordLost

    \Gems_User_Form_LoginForm Gems_User_Form_LoginForm::setShowPasswordLost(boolean $showPasswordLost)

The behaviour for showing a lost password button

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)


#### Arguments
* $showPasswordLost **boolean**



### setShowToken

    \Gems_User_Form_LoginForm Gems_User_Form_LoginForm::setShowToken(boolean $showToken)

The default behaviour for showing an 'ask token' button

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**
* This method is defined by [Gems_User_Form_LoginForm](Gems_User_Form_LoginForm.md)


#### Arguments
* $showToken **boolean**



### getLoginOrganizations

    array Gems_User_Form_OrganizationFormAbstract::getLoginOrganizations()

Returns a list with the organizations the user can select for login.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### getOrganizationIsVisible

    boolean Gems_User_Form_OrganizationFormAbstract::getOrganizationIsVisible()

Returns true when the organization element is visible to the user.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### getRequest

    \Zend_Controller_Request_Abstract Gems_User_Form_OrganizationFormAbstract::getRequest()

Return the Request object



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### getUser

    \Gems_User_User Gems_User_Validate_GetUserInterface::getUser()

Returns a user



* Visibility: **public**
* This method is defined by [Gems_User_Validate_GetUserInterface](Gems_User_Validate_GetUserInterface.md)




### getUserNameElement

    \Zend_Form_Element_Text Gems_User_Form_OrganizationFormAbstract::getUserNameElement()

Returns/sets a login name element.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### isValid

    boolean Gems_User_Form_OrganizationFormAbstract::isValid(array $data, boolean $disableTranslateValidators)

Validate the form

As it is better for translation utilities to set the labels etc. translated,
the MUtil default is to disable translation.

However, this also disables the translation of validation messages, which we
cannot set translated. The MUtil form is extended so it can make this switch.

* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)


#### Arguments
* $data **array**
* $disableTranslateValidators **boolean** - &lt;p&gt;Extra switch&lt;/p&gt;



### setOrganizationMaxLines

    \Gems_User_Form_LoginForm Gems_User_Form_OrganizationFormAbstract::setOrganizationMaxLines(integer $organizationMaxLines)

For small numbers of organizations a multiline selectbox will be nice. This
setting handles how many lines will display at once. Use 1 for the normal
dropdown selectbox

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)


#### Arguments
* $organizationMaxLines **integer**



### wasSubmitted

    boolean Gems_User_Form_OrganizationFormAbstract::wasSubmitted()

True when this form was submitted.



* Visibility: **public**
* This method is defined by [Gems_User_Form_OrganizationFormAbstract](Gems_User_Form_OrganizationFormAbstract.md)




### afterRegistry

    void Gems_Form_AutoLoadFormAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### getLoadDefault

    boolean Gems_Form_AutoLoadFormAbstract::getLoadDefault($loadDefault)

When true all elements are loaded after initiation.



* Visibility: **public**
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)


#### Arguments
* $loadDefault **mixed**



### getSubmitButton

    \Zend_Form_Element_Submit Gems_Form_AutoLoadFormAbstract::getSubmitButton()

Returns/sets a submit button.



* Visibility: **public**
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### setLoadDefault

    \Gems_User_Form_LoginForm Gems_Form_AutoLoadFormAbstract::setLoadDefault(boolean $loadDefault)

When true all elements are loaded after initiation.

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)


#### Arguments
* $loadDefault **boolean**



### activateBootstrap

    mixed Gems_Form::activateBootstrap()





* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### _activateJQueryView

    mixed Gems_Form::_activateJQueryView(\Zend_View_Interface $view)





* Visibility: **protected**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $view **Zend_View_Interface**



### _enableAutoSubmitElement

    mixed Gems_Form::_enableAutoSubmitElement(mixed $element)

Change all elements into an autosubmit element

Call only when $_autoSubmit is set

* Visibility: **private**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $element **mixed**



### activateJQuery

    \MUtil_Form Gems_Form::activateJQuery()

Activate JQuery for this form



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### addElement

    \Zend_Form Gems_Form::addElement(string|\Zend_Form_Element $element, string $name, array|\Zend_Config $options)

Add a new element

$element may be either a string element type, or an object of type
\Zend_Form_Element. If a string element type is provided, $name must be
provided, and $options may be optionally provided for configuring the
element.

If a \Zend_Form_Element is provided, $name may be optionally provided,
and any provided $options will be ignored.

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $element **string|Zend_Form_Element**
* $name **string**
* $options **array|Zend_Config**



### getAutoSubmit

    array Gems_Form::getAutoSubmit()

Get the autosubmit arguments (if any)



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### isAutoSubmit

    boolean Gems_Form::isAutoSubmit()

Is this a form that autosubmits?



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)




### setAutoSubmit

    mixed Gems_Form::setAutoSubmit(mixed $submitUrl, mixed $targetId, $selective)

Change the form into an autosubmit form



* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $submitUrl **mixed** - &lt;p&gt;Url as \MUtil_Html_UrlArrayAttribute, array or string&lt;/p&gt;
* $targetId **mixed** - &lt;p&gt;Id of html element whose content is replaced by the submit result: \MUtil_Html_ElementInterface or string&lt;/p&gt;
* $selective **mixed**


