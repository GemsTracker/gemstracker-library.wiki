Gems_User_Form_ChangePasswordForm
===============

Adds default element loading to standard form




* Class name: Gems_User_Form_ChangePasswordForm
* Namespace: 
* Parent class: [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)
* This class implements: [Gems_User_Validate_GetUserInterface](Gems_User_Validate_GetUserInterface.md)




Properties
----------


### $_newPasswordFieldName

    protected string $_newPasswordFieldName = 'new_password'

The field name for the new password element.



* Visibility: **protected**


### $_oldPasswordFieldName

    protected string $_oldPasswordFieldName = 'old_password'

The field name for the old password element.



* Visibility: **protected**


### $_repeatPasswordFieldName

    protected string $_repeatPasswordFieldName = 'repeat_password'

The field name for the repeat password element.



* Visibility: **protected**


### $_reportNoEnforcementFieldName

    protected string $_reportNoEnforcementFieldName = 'report_no_enforcement'

The field name for the report no rule enforcement element.



* Visibility: **protected**


### $_reportRulesFieldName

    protected string $_reportRulesFieldName = 'report_rules'

The field name for the report rules element.



* Visibility: **protected**


### $_table

    protected \MUtil_Html_TableElements $_table

Layout table



* Visibility: **protected**


### $askCheck

    protected boolean $askCheck = false

Should a user specific check question be asked?



* Visibility: **protected**


### $askOld

    protected boolean $askOld = null

Should the old password be requested.

Calculated when null

* Visibility: **protected**


### $checkFields

    protected mixed $checkFields = array()

Returns an array of elements for check fields during password reset and/or
'label name' => 'required value' pairs. vor asking extra questions before allowing
a password change.

Default is asking for the username but you can e.g. ask for someones birthday.

* Visibility: **protected**


### $forceRules

    protected boolean $forceRules = true

Should the password rules be enforced.



* Visibility: **protected**


### $reportRules

    protected boolean $reportRules = true

Should the password rules be reported.



* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


### $user

    protected \Gems_User_User $user





* Visibility: **protected**


### $useTableLayout

    protected boolean $useTableLayout = false

Use the default form table layout



* Visibility: **protected**


### $_submitFieldName

    protected string $_submitFieldName = 'button'

The field name for the submit element.



* Visibility: **protected**


### $loadDefault

    protected boolean $loadDefault = true

When true all elements are loaded after initiation.



* Visibility: **protected**


### $_autosubmit

    protected array $_autosubmit = null

If set this holds the url and targetid for the autosubmit



* Visibility: **protected**


Methods
-------


### _

    string Gems_User_Form_ChangePasswordForm::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### addButtons

    mixed Gems_User_Form_ChangePasswordForm::addButtons(mixed $links)





* Visibility: **public**


#### Arguments
* $links **mixed**



### addCheckFields

    void Gems_User_Form_ChangePasswordForm::addCheckFields()

Add user defined checkfields



* Visibility: **protected**




### afterRegistry

    void Gems_Form_AutoLoadFormAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### checkRegistryRequestsAnswers

    boolean Gems_User_Form_ChangePasswordForm::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getAskCheck

    boolean Gems_User_Form_ChangePasswordForm::getAskCheck()

Should a user specific check question be asked?



* Visibility: **public**




### getAskOld

    boolean Gems_User_Form_ChangePasswordForm::getAskOld()

Should the for asking for an old password



* Visibility: **public**




### getNewPasswordElement

    \Zend_Form_Element_Password Gems_User_Form_ChangePasswordForm::getNewPasswordElement()

Returns/sets a new password element.



* Visibility: **public**




### getOldPasswordElement

    \Zend_Form_Element_Password Gems_User_Form_ChangePasswordForm::getOldPasswordElement()

Returns/sets a check old password element.



* Visibility: **public**




### getRepeatPasswordElement

    \Zend_Form_Element_Password Gems_User_Form_ChangePasswordForm::getRepeatPasswordElement()

Returns/sets a repeat password element.



* Visibility: **public**




### getReportNoEnforcementElement

    \MUtil_Form_Element_Html Gems_User_Form_ChangePasswordForm::getReportNoEnforcementElement()

Returns/sets an element showing the password rules



* Visibility: **public**




### getReportRulesElement

    \MUtil_Form_Element_Html Gems_User_Form_ChangePasswordForm::getReportRulesElement()

Returns/sets an element showing the password rules



* Visibility: **public**




### getSubmitButtonLabel

    string Gems_Form_AutoLoadFormAbstract::getSubmitButtonLabel()

Returns the label for the submitbutton



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### getUser

    \Gems_User_User Gems_User_Validate_GetUserInterface::getUser()

Returns a user



* Visibility: **public**
* This method is defined by [Gems_User_Validate_GetUserInterface](Gems_User_Validate_GetUserInterface.md)




### hasRuleEnforcement

    boolean Gems_User_Form_ChangePasswordForm::hasRuleEnforcement()





* Visibility: **public**




### initTranslateable

    mixed Gems_User_Form_ChangePasswordForm::initTranslateable()

Function that checks the setup of this class/traight

This function is not needed if the variables have been defined correctly in the
source for this object and theose variables have been applied.

return @void

* Visibility: **protected**




### isValid

    boolean Gems_User_Form_ChangePasswordForm::isValid(array $data, boolean $disableTranslateValidators)

Validate the form

As it is better for translation utilities to set the labels etc. translated,
the MUtil default is to disable translation.

However, this also disables the translation of validation messages, which we
cannot set translated. The MUtil form is extended so it can make this switch.

* Visibility: **public**


#### Arguments
* $data **array**
* $disableTranslateValidators **boolean** - &lt;p&gt;Extra switch&lt;/p&gt;



### loadDefaultElements

    \Gems_Form_AutoLoadFormAbstract Gems_Form_AutoLoadFormAbstract::loadDefaultElements()

The function loads the elements for this form



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Form_AutoLoadFormAbstract](Gems_Form_AutoLoadFormAbstract.md)




### plural

    string Gems_User_Form_ChangePasswordForm::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### setAskCheck

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setAskCheck(boolean $askCheck)

Should a user specific check question be asked?

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $askCheck **boolean**



### setAskOld

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setAskOld(boolean $askOld)

Should the form ask for an old password

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $askOld **boolean**



### setCheckFields

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setCheckFields(array $checkFields)

Set optional user specific check question to be asked when getAskCheck() is on.

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $checkFields **array** - &lt;p&gt;Of &#039;label name&#039; =&gt; &#039;required values&#039; or \Zend_Form_Element elements&lt;/p&gt;



### setReportRules

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setReportRules(boolean $reportRules)

Should the form report the password rules

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $reportRules **boolean**



### setForceRules

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setForceRules(boolean $forceRules)

Should the form enforce the password rules

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $forceRules **boolean**



### setUser

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setUser(\Gems_User_User $user)

The user to change the password for

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $user **[Gems_User_User](Gems_User_User.md)**



### setUseTableLayout

    \Gems_User_Form_ChangePasswordForm Gems_User_Form_ChangePasswordForm::setUseTableLayout(boolean $useTableLayout)

Should the form report use the default form table layout

Enables loading of parameter through \Zend_Form::__construct()

* Visibility: **public**


#### Arguments
* $useTableLayout **boolean**



### wasSubmitted

    boolean Gems_User_Form_ChangePasswordForm::wasSubmitted()

True when this form was submitted.



* Visibility: **public**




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



### __construct

    void Gems_Form::__construct(mixed $options)

Constructor

Registers form view helper as decorator

* Visibility: **public**
* This method is defined by [Gems_Form](Gems_Form.md)


#### Arguments
* $options **mixed**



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


