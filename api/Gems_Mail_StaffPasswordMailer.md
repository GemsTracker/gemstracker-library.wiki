Gems_Mail_StaffPasswordMailer
===============






* Class name: Gems_Mail_StaffPasswordMailer
* Namespace: 
* Parent class: [Gems_Mail_StaffMailer](Gems_Mail_StaffMailer.md)





Properties
----------


### $db

    protected mixed $db





* Visibility: **protected**


### $dataLoaded

    public boolean $dataLoaded





* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $mailFields

    protected array $mailFields

Collection of the different available mailfields



* Visibility: **protected**


### $organizationId

    protected integer $organizationId





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


### $staffId

    protected integer $staffId





* Visibility: **protected**


### $user

    protected \Gems_User_User $user





* Visibility: **protected**


### $bodyBb

    protected string $bodyBb





* Visibility: **protected**


### $bodyHtml

    protected string $bodyHtml





* Visibility: **protected**


### $bodyText

    protected string $bodyText





* Visibility: **protected**


### $markedMailFields

    protected array $markedMailFields

The mailfields with marked keys



* Visibility: **protected**


### $messages

    protected array $messages

Flash messages



* Visibility: **protected**


### $from

    protected string $from





* Visibility: **protected**


### $language

    protected mixed $language





* Visibility: **protected**


### $layout

    protected mixed $layout





* Visibility: **protected**


### $project

    protected  $project

Project Object



* Visibility: **protected**


### $organization

    protected \Gems_User_Organization $organization





* Visibility: **protected**


### $subject

    protected string $subject





* Visibility: **protected**


### $templateStyle

    protected string $templateStyle





* Visibility: **protected**


### $time

    protected mixed $time





* Visibility: **protected**


### $to

    protected array $to = array()

Collection of all the recipients of the mail



* Visibility: **protected**


### $util

    protected mixed $util





* Visibility: **protected**


### $mailFieldMarkers

    protected array $mailFieldMarkers = array('start' => '{', 'end' => '}')

The start and end markers for the mailfields



* Visibility: **protected**


Methods
-------


### afterRegistry

    mixed Gems_Mail_MailerAbstract::afterRegistry()

After registry load, load the MailFields



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getResetPasswordMailFields

    array Gems_Mail_StaffPasswordMailer::getResetPasswordMailFields()

Return the mailfields for a password reset template



* Visibility: **protected**




### setCreateAccountTemplate

    boolean Gems_Mail_StaffPasswordMailer::setCreateAccountTemplate()

Set the create account Mail template from the organization or the project



* Visibility: **public**




### setResetPasswordTemplate

    boolean Gems_Mail_StaffPasswordMailer::setResetPasswordTemplate()

Set the reset password Mail template from the organization or the project



* Visibility: **public**




### setTemplateByCode

    mixed Gems_Mail_StaffPasswordMailer::setTemplateByCode(string $templateCode)

Use the Mail template code to select and set the template



* Visibility: **public**


#### Arguments
* $templateCode **string** - &lt;p&gt;mail&lt;/p&gt;



### __construct

    mixed Gems_Mail_StaffMailer::__construct($staffId)

Set Initialization variables



* Visibility: **public**
* This method is defined by [Gems_Mail_StaffMailer](Gems_Mail_StaffMailer.md)


#### Arguments
* $staffId **mixed**



### getDataLoaded

    mixed Gems_Mail_StaffMailer::getDataLoaded()





* Visibility: **public**
* This method is defined by [Gems_Mail_StaffMailer](Gems_Mail_StaffMailer.md)




### loadOrganizationId

    mixed Gems_Mail_MailerAbstract::loadOrganizationId()

Function to get the current organization id.



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### addMailFields

    mixed Gems_Mail_MailerAbstract::addMailFields(array $mailfields)

Add Mailfields to the existing mailfields



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $mailfields **array**



### afterMail

    mixed Gems_Mail_MailerAbstract::afterMail()

After the mail has been processed by the mailer



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### beforeMail

    mixed Gems_Mail_MailerAbstract::beforeMail()

Before the mail is processed by the mailer



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### bounceCheck

    boolean Gems_Mail_MailerAbstract::bounceCheck()

Returns true if the "email.bounce" setting exists in the project
configuration and is true



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getMailFields

    Array Gems_Mail_MailerAbstract::getMailFields(boolean $marked)

Return the mailFields



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $marked **boolean** - &lt;p&gt;Return the mailfields with their markers&lt;/p&gt;



### addMessage

    mixed Gems_Mail_MailerAbstract::addMessage(string $message)

Add Flash Message



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $message **string**



### applyFields

    string Gems_Mail_MailerAbstract::applyFields(string $text)

Replace the mailkeys with the mailfields in given text



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $text **string** - &lt;p&gt;The text to apply the replacment to&lt;/p&gt;



### getLanguage

    string Gems_Mail_MailerAbstract::getLanguage()

Get the prefered template language



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getMessages

    Array Gems_Mail_MailerAbstract::getMessages()

Get Flash message



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getOrganization

    \Gems_User_Organization Gems_Mail_MailerAbstract::getOrganization()

Get the organization in relation to the current mailtarget



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getPresetTargetData

    Array Gems_Mail_MailerAbstract::getPresetTargetData()

Get specific data set in the mailer



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getTemplateStyle

    string Gems_Mail_MailerAbstract::getTemplateStyle()

Get the correct Mail Template Style



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### getTemplate

    mixed Gems_Mail_MailerAbstract::getTemplate(integer $templateId, $language)

get a specific template.

If the selected translation exists, get that translation
Else if the selected translation isn't the default, select the default translation
Else select the first not empty translation
Else return false

* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;
* $language **mixed**



### loadMailFields

    mixed Gems_Mail_MailerAbstract::loadMailFields()

Initialize the mailfields



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### loadOrganization

    mixed Gems_Mail_MailerAbstract::loadOrganization()

Load the organization from the given organization id



* Visibility: **protected**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### markMailFields

    Array Gems_Mail_MailerAbstract::markMailFields($mailFields)

Add specified markers to the mailfield keys



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $mailFields **mixed**



### setBody

    mixed Gems_Mail_MailerAbstract::setBody($message, $renderer)





* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $message **mixed**
* $renderer **mixed**



### setStyle

    mixed Gems_Mail_MailerAbstract::setStyle($style)

Organization or project Style (as defined in application/configs/email/)



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $style **mixed**



### setLanguage

    mixed Gems_Mail_MailerAbstract::setLanguage(string $language)

Set the languange in which the mail should be sent.



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $language **string** - &lt;p&gt;language code&lt;/p&gt;



### setTime

    mixed Gems_Mail_MailerAbstract::setTime()

Set the time when the email should be sent.



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### addTo

    mixed Gems_Mail_MailerAbstract::addTo($newTo, $newToName)

Add a To field



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $newTo **mixed**
* $newToName **mixed**



### setFrom

    mixed Gems_Mail_MailerAbstract::setFrom($newFrom)

set the from field



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $newFrom **mixed**



### setOrganizationFrom

    mixed Gems_Mail_MailerAbstract::setOrganizationFrom()

Set the current Organization as from



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)




### setSubject

    mixed Gems_Mail_MailerAbstract::setSubject($newSubject)

set the subject of the mail



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $newSubject **mixed**



### setTemplate

    mixed Gems_Mail_MailerAbstract::setTemplate(integer $templateId)

set a specific template as subject/body



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;



### setTemplateId

    mixed Gems_Mail_MailerAbstract::setTemplateId(integer $templateId)

set the base selected template. The actual message could be changed



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;



### setTo

    mixed Gems_Mail_MailerAbstract::setTo($newTo, $newToName)

set the To field, overwriting earlier settings completely



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)


#### Arguments
* $newTo **mixed**
* $newToName **mixed**



### send

    mixed Gems_Mail_MailerAbstract::send()

Send the mail



* Visibility: **public**
* This method is defined by [Gems_Mail_MailerAbstract](Gems_Mail_MailerAbstract.md)



