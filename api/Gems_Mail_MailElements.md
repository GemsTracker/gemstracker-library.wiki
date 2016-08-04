Gems_Mail_MailElements
===============

Extends \MUtil_Registry_TargetAbstract with the ability to create PHP
callables by request an existing method using $this-&gt;methodName.




* Class name: Gems_Mail_MailElements
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $buttonClass

    protected string $buttonClass = 'button'





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $_form

    protected \Gems_Form $_form





* Visibility: **protected**


### $loader

    protected \Zend_Loader $loader





* Visibility: **protected**


### $menu

    protected mixed $menu





* Visibility: **protected**


### $project

    protected mixed $project





* Visibility: **protected**


### $translate

    protected \Zend_Translate; $translate





* Visibility: **protected**


### $util

    protected mixed $util





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### addFormTabs

    \MUtil_Form_Element_Table Gems_Mail_MailElements::addFormTabs($parentBridge, string $name, mixed $arrayOrKey1, $value1, $key2, $value2)

Adds a form multiple times in a table

You can add your own 'form' either to the model or here in the parameters.
Otherwise a form of the same class as the parent form will be created.

All elements not yet added to the form are added using a new FormBridge
instance using the default label / non-label distinction.

* Visibility: **public**


#### Arguments
* $parentBridge **mixed**
* $name **string** - &lt;p&gt;Name of element&lt;/p&gt;
* $arrayOrKey1 **mixed** - &lt;p&gt;\MUtil_Ra::pairs() name =&gt; value array&lt;/p&gt;
* $value1 **mixed**
* $key2 **mixed**
* $value2 **mixed**



### createBodyElement

    \Gems_Form_Element_CKEditor|\Zend_Form_Element_Hidden Gems_Mail_MailElements::createBodyElement($name, $label, $required, $hidden, $mailFields, $mailFieldsLabel)

Create an HTML Body element with CKEditor



* Visibility: **public**


#### Arguments
* $name **mixed**
* $label **mixed**
* $required **mixed**
* $hidden **mixed**
* $mailFields **mixed**
* $mailFieldsLabel **mixed**



### createEmailElement

    \Zend_Form_Element_Text Gems_Mail_MailElements::createEmailElement($name, $label, boolean $required, boolean $multi)

Default creator of an E-mail form element (set with SimpleEmails validations)



* Visibility: **public**


#### Arguments
* $name **mixed**
* $label **mixed**
* $required **boolean**
* $multi **boolean**



### createMethodElement

    \Zend_Form_Element_Radio Gems_Mail_MailElements::createMethodElement()

Create a multioption select with the different mail process options



* Visibility: **public**




### createPreviewHtmlElement

    \MUtil_Form_Element_Exhibitor Gems_Mail_MailElements::createPreviewHtmlElement($label)

Create the container that holds the preview Email HTML text.



* Visibility: **public**


#### Arguments
* $label **mixed**



### createPreviewTextElement

    \MUtil_Form_Element_Exhibitor Gems_Mail_MailElements::createPreviewTextElement()

Create the container that holds the preview Email Plain text.



* Visibility: **public**




### createSubmitButton

    mixed Gems_Mail_MailElements::createSubmitButton($name, $label)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $label **mixed**



### createTemplateSelectElement

    mixed Gems_Mail_MailElements::createTemplateSelectElement($name, $label, $target, $list, $onChangeSubmit)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $label **mixed**
* $target **mixed**
* $list **mixed**
* $onChangeSubmit **mixed**



### displayMailHtml

    mixed Gems_Mail_MailElements::displayMailHtml($text)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $text **mixed**



### displayMailFields

    mixed Gems_Mail_MailElements::displayMailFields($mailFields)





* Visibility: **public**


#### Arguments
* $mailFields **mixed**



### getEmailOption

    mixed Gems_Mail_MailElements::getEmailOption(array $requestData, $name, $email, $extra, $disabledTitle, $menuFind)





* Visibility: **public**


#### Arguments
* $requestData **array**
* $name **mixed**
* $email **mixed**
* $extra **mixed**
* $disabledTitle **mixed**
* $menuFind **mixed**



### getAvailableMailTemplates

    mixed Gems_Mail_MailElements::getAvailableMailTemplates($list, $target)





* Visibility: **public**


#### Arguments
* $list **mixed**
* $target **mixed**



### setForm

    mixed Gems_Mail_MailElements::setForm($form)





* Visibility: **public**


#### Arguments
* $form **mixed**



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


