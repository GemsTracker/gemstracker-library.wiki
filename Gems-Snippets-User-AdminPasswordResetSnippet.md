Gems\Snippets\User\AdminPasswordResetSnippet
===============






* Class name: AdminPasswordResetSnippet
* Namespace: Gems\Snippets\User
* Parent class: [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)





Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $askCheck

    protected boolean $askCheck = null

Should a user specific check question be asked?



* Visibility: **protected**


### $askOld

    protected boolean $askOld = null

Should the old password be requested.



* Visibility: **protected**


### $checkFields

    protected mixed $checkFields = null

Returns an array of elements for check fields during password reset and/or
'label name' => 'required value' pairs. vor asking extra questions before allowing
a password change.

Default is asking for the username but you can e.g. ask for someones birthday.

* Visibility: **protected**


### $forceRules

    protected boolean $forceRules = null

Should the password rules be enforced.



* Visibility: **protected**


### $reportRules

    protected boolean $reportRules = null

Should the password rules be reported.



* Visibility: **protected**


### $user

    protected \Gems_User_User $user





* Visibility: **protected**


### $accesslog

    protected \Gems_AccessLog $accesslog





* Visibility: **protected**


### $class

    protected string $class = 'formTable'

Shortfix to add class attribute



* Visibility: **protected**


### $formTitle

    protected string $formTitle

An optional title for the form. replacing the current generic form title.



* Visibility: **protected**


### $menuShowChildren

    protected boolean $menuShowChildren = false





* Visibility: **protected**


### $menuShowSiblings

    protected boolean $menuShowSiblings = false





* Visibility: **protected**


### $topicCallable

    protected callable $topicCallable

When set getTopic uses this function instead of parent class.



* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $routeAction

    protected string $routeAction = 'show'

The name of the action to forward to after form completion



* Visibility: **protected**


Methods
-------


### addFormElements

    mixed Gems\Snippets\User\PasswordResetSnippet::addFormElements(\Zend_Form $form)

Add the elements to the form



* Visibility: **protected**
* This method is defined by [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)


#### Arguments
* $form **Zend_Form**



### getNotAllowedMessage

    string Gems\Snippets\User\PasswordResetSnippet::getNotAllowedMessage()

The message to display when the change is not allowed



* Visibility: **protected**
* This method is defined by [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)




### getTitle

    string Gems\Snippets\FormSnippetAbstract::getTitle()

Retrieve the header title to display



* Visibility: **protected**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)




### onFakeSubmit

    mixed Gems\Snippets\User\AdminPasswordResetSnippet::onFakeSubmit()

Hook that allows actions when the form is submitted, but it was not the submit button that was checked

When not rerouted, the form will be populated afterwards

* Visibility: **protected**




### addSaveButton

    mixed Gems\Snippets\User\PasswordResetSnippet::addSaveButton()

Simple default function for making sure there is a $this->_saveButton.

As the save button is not part of the model - but of the interface - it
does deserve it's own function.

* Visibility: **protected**
* This method is defined by [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)




### createForm

    \Zend_Form Gems\Snippets\FormSnippetAbstract::createForm(mixed $options)

Creates an empty form. Allows overruling in sub-classes.



* Visibility: **protected**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)


#### Arguments
* $options **mixed**



### getMenuList

    \Gems_Menu_MenuList Gems\Snippets\FormSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)




### hasHtmlOutput

    boolean Gems\Snippets\User\PasswordResetSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)




### saveData

    integer Gems\Snippets\User\PasswordResetSnippet::saveData()

Hook containing the actual save code.



* Visibility: **protected**
* This method is defined by [Gems\Snippets\User\PasswordResetSnippet](Gems-Snippets-User-PasswordResetSnippet.md)




### afterRegistry

    void Gems\Snippets\FormSnippetAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)




### afterSave

    mixed Gems\Snippets\FormSnippetAbstract::afterSave(integer $changed)

Hook that allows actions when data was saved

When not rerouted, the form will be populated afterwards

* Visibility: **protected**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)


#### Arguments
* $changed **integer** - &lt;p&gt;The number of changed rows (0 or 1 usually, but can be more)&lt;/p&gt;



### beforeDisplay

    \Zend_Form Gems\Snippets\FormSnippetAbstract::beforeDisplay()

Perform some actions on the form, right before it is displayed but already populated

Here we add the table display to the form.

* Visibility: **public**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)




### checkRegistryRequestsAnswers

    boolean Gems\Snippets\FormSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\FormSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getTopic

    \Gems\Snippets\$string Gems\Snippets\FormSnippetAbstract::getTopic(integer $count)

Helper function to allow generalized statements about the items in the model to used specific item names.



* Visibility: **public**
* This method is defined by [Gems\Snippets\FormSnippetAbstract](Gems-Snippets-FormSnippetAbstract.md)


#### Arguments
* $count **integer**


