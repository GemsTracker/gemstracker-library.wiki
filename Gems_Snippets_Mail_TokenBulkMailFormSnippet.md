Gems_Snippets_Mail_TokenBulkMailFormSnippet
===============






* Class name: Gems_Snippets_Mail_TokenBulkMailFormSnippet
* Namespace: 
* Parent class: [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)





Properties
----------


### $identifier

    protected mixed $identifier





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $multipleTokenData

    protected mixed $multipleTokenData





* Visibility: **protected**


### $otherTokenData

    protected mixed $otherTokenData





* Visibility: **protected**


### $afterSendRouteUrl

    protected mixed $afterSendRouteUrl





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $form

    protected mixed $form





* Visibility: **protected**


### $formClass

    protected string $formClass = 'formTable'

The form class



* Visibility: **protected**


### $formData

    protected mixed $formData = array()





* Visibility: **protected**


### $formTitle

    public mixed $formTitle





* Visibility: **public**


### $fromOptions

    protected mixed $fromOptions





* Visibility: **protected**


### $labelClass

    protected string $labelClass = 'label'

Class of every label



* Visibility: **protected**


### $mailElements

    protected \Gems_Mail_MailElements $mailElements





* Visibility: **protected**


### $mailTarget

    protected string $mailTarget

The mailtarget



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $model

    protected mixed $model





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'index'

The name of the action to forward to after form completion



* Visibility: **protected**


### $templateOnly

    protected boolean $templateOnly

Is it only allowed to select a template, or can you edit the text after.



* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### afterRegistry

    mixed Gems_Snippets_Mail_MailFormSnippet::afterRegistry()





* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### addFormElements

    mixed Gems_Snippets_Mail_MailFormSnippet::addFormElements(\MUtil_Model_Bridge_FormBridgeInterface $bridge, \MUtil_Model_ModelAbstract $model)

Adds elements from the model to the bridge that creates the form.

Overrule this function to add different elements to the browse table, without
having to recode the core table building code.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)


#### Arguments
* $bridge **MUtil_Model_Bridge_FormBridgeInterface**
* $model **MUtil_Model_ModelAbstract**



### createToElement

    mixed Gems_Snippets_Mail_TokenBulkMailFormSnippet::createToElement()





* Visibility: **protected**




### createToText

    mixed Gems_Snippets_Mail_TokenBulkMailFormSnippet::createToText(array $tokenData, $disabled)





* Visibility: **private**


#### Arguments
* $tokenData **array**
* $disabled **mixed**



### getSingleTokenData

    mixed Gems_Snippets_Mail_TokenBulkMailFormSnippet::getSingleTokenData()

Get the default token Id, from an array of tokenids. Usually the first token.



* Visibility: **protected**




### getTokenName

    string Gems_Snippets_Mail_TokenBulkMailFormSnippet::getTokenName(array $tokenData)

Returns the name of the user mentioned in this token
in human-readable format



* Visibility: **public**


#### Arguments
* $tokenData **array**



### loadFormData

    mixed Gems_Snippets_Mail_MailFormSnippet::loadFormData()

Hook that loads the form data from $_POST or the model

Or from whatever other source you specify here.

* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### sendMail

    mixed Gems_Snippets_Mail_MailFormSnippet::sendMail()





* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### beforeDisplay

    mixed Gems_Snippets_Mail_MailFormSnippet::beforeDisplay()





* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### createForm

    mixed Gems_Snippets_Mail_MailFormSnippet::createForm()

Create a new form instance



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### createModel

    mixed Gems_Snippets_Mail_MailFormSnippet::createModel()

Get the comm Model



* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### createMultiOption

    string Gems_Snippets_Mail_MailFormSnippet::createMultiOption(array $requestData, string $name, string $email, string $extra, boolean $disabledTitle, boolean $menuFind)

Create the option values with links for the select



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)


#### Arguments
* $requestData **array** - &lt;p&gt;Needed for the links&lt;/p&gt;
* $name **string** - &lt;p&gt;Sender name&lt;/p&gt;
* $email **string** - &lt;p&gt;Sender Email&lt;/p&gt;
* $extra **string** - &lt;p&gt;Extra info after the mail address&lt;/p&gt;
* $disabledTitle **boolean** - &lt;p&gt;Is the link disabled&lt;/p&gt;
* $menuFind **boolean** - &lt;p&gt;Find the url in the menu?&lt;/p&gt;



### createFromSelect

    mixed Gems_Snippets_Mail_MailFormSnippet::createFromSelect($elementName, $label)

Create the options for the Select



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)


#### Arguments
* $elementName **mixed**
* $label **mixed**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_Mail_MailFormSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getModel

    \MUtil_Model_ModelAbstract Gems_Snippets_Mail_MailFormSnippet::getModel()

Returns the model, always use this function



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### getRedirectRoute

    mixed Gems_Snippets_Mail_MailFormSnippet::getRedirectRoute()

When hasHtmlOutput() is false a snippet user should check
for a redirectRoute.

When hasHtmlOutput() is true this functions should not be called.

* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### getTitle

    mixed Gems_Snippets_Mail_MailFormSnippet::getTitle()





* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### hasHtmlOutput

    boolean Gems_Snippets_Mail_MailFormSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### loadForm

    mixed Gems_Snippets_Mail_MailFormSnippet::loadForm()

Makes sure there is a form.



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### processForm

    mixed Gems_Snippets_Mail_MailFormSnippet::processForm()





* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)




### setAfterSendRoute

    mixed Gems_Snippets_Mail_MailFormSnippet::setAfterSendRoute()

Set the route destination after the mail is sent



* Visibility: **protected**
* This method is defined by [Gems_Snippets_Mail_MailFormSnippet](Gems_Snippets_Mail_MailFormSnippet.md)



