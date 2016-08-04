Gems_Mail_MailerAbstract
===============






* Class name: Gems_Mail_MailerAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Registry_TargetAbstract





Properties
----------


### $bodyBb

    protected string $bodyBb





* Visibility: **protected**


### $bodyHtml

    protected string $bodyHtml





* Visibility: **protected**


### $bodyText

    protected string $bodyText





* Visibility: **protected**


### $db

    protected mixed $db





* Visibility: **protected**


### $mailFields

    protected array $mailFields

Collection of the different available mailfields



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


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $project

    protected  $project

Project Object



* Visibility: **protected**


### $organization

    protected \Gems_User_Organization $organization





* Visibility: **protected**


### $organizationId

    protected integer $organizationId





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


### addMailFields

    mixed Gems_Mail_MailerAbstract::addMailFields(array $mailfields)

Add Mailfields to the existing mailfields



* Visibility: **protected**


#### Arguments
* $mailfields **array**



### afterRegistry

    mixed Gems_Mail_MailerAbstract::afterRegistry()

After registry load, load the MailFields



* Visibility: **public**




### afterMail

    mixed Gems_Mail_MailerAbstract::afterMail()

After the mail has been processed by the mailer



* Visibility: **protected**




### beforeMail

    mixed Gems_Mail_MailerAbstract::beforeMail()

Before the mail is processed by the mailer



* Visibility: **protected**




### bounceCheck

    boolean Gems_Mail_MailerAbstract::bounceCheck()

Returns true if the "email.bounce" setting exists in the project
configuration and is true



* Visibility: **public**




### getMailFields

    Array Gems_Mail_MailerAbstract::getMailFields(boolean $marked)

Return the mailFields



* Visibility: **public**


#### Arguments
* $marked **boolean** - &lt;p&gt;Return the mailfields with their markers&lt;/p&gt;



### addMessage

    mixed Gems_Mail_MailerAbstract::addMessage(string $message)

Add Flash Message



* Visibility: **public**


#### Arguments
* $message **string**



### applyFields

    string Gems_Mail_MailerAbstract::applyFields(string $text)

Replace the mailkeys with the mailfields in given text



* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;The text to apply the replacment to&lt;/p&gt;



### getLanguage

    string Gems_Mail_MailerAbstract::getLanguage()

Get the prefered template language



* Visibility: **public**




### getMessages

    Array Gems_Mail_MailerAbstract::getMessages()

Get Flash message



* Visibility: **public**




### getOrganization

    \Gems_User_Organization Gems_Mail_MailerAbstract::getOrganization()

Get the organization in relation to the current mailtarget



* Visibility: **public**




### getPresetTargetData

    Array Gems_Mail_MailerAbstract::getPresetTargetData()

Get specific data set in the mailer



* Visibility: **public**




### getTemplateStyle

    string Gems_Mail_MailerAbstract::getTemplateStyle()

Get the correct Mail Template Style



* Visibility: **protected**




### getTemplate

    mixed Gems_Mail_MailerAbstract::getTemplate(integer $templateId, $language)

get a specific template.

If the selected translation exists, get that translation
Else if the selected translation isn't the default, select the default translation
Else select the first not empty translation
Else return false

* Visibility: **public**


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;
* $language **mixed**



### loadMailFields

    mixed Gems_Mail_MailerAbstract::loadMailFields()

Initialize the mailfields



* Visibility: **protected**




### loadOrganization

    mixed Gems_Mail_MailerAbstract::loadOrganization()

Load the organization from the given organization id



* Visibility: **protected**




### loadOrganizationId

    mixed Gems_Mail_MailerAbstract::loadOrganizationId()

Function to get the current organization id.



* Visibility: **protected**




### markMailFields

    Array Gems_Mail_MailerAbstract::markMailFields($mailFields)

Add specified markers to the mailfield keys



* Visibility: **public**


#### Arguments
* $mailFields **mixed**



### setBody

    mixed Gems_Mail_MailerAbstract::setBody($message, $renderer)





* Visibility: **public**


#### Arguments
* $message **mixed**
* $renderer **mixed**



### setStyle

    mixed Gems_Mail_MailerAbstract::setStyle($style)

Organization or project Style (as defined in application/configs/email/)



* Visibility: **public**


#### Arguments
* $style **mixed**



### setLanguage

    mixed Gems_Mail_MailerAbstract::setLanguage(string $language)

Set the languange in which the mail should be sent.



* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;language code&lt;/p&gt;



### setTime

    mixed Gems_Mail_MailerAbstract::setTime()

Set the time when the email should be sent.



* Visibility: **public**




### addTo

    mixed Gems_Mail_MailerAbstract::addTo($newTo, $newToName)

Add a To field



* Visibility: **public**


#### Arguments
* $newTo **mixed**
* $newToName **mixed**



### setFrom

    mixed Gems_Mail_MailerAbstract::setFrom($newFrom)

set the from field



* Visibility: **public**


#### Arguments
* $newFrom **mixed**



### setOrganizationFrom

    mixed Gems_Mail_MailerAbstract::setOrganizationFrom()

Set the current Organization as from



* Visibility: **public**




### setSubject

    mixed Gems_Mail_MailerAbstract::setSubject($newSubject)

set the subject of the mail



* Visibility: **public**


#### Arguments
* $newSubject **mixed**



### setTemplate

    mixed Gems_Mail_MailerAbstract::setTemplate(integer $templateId)

set a specific template as subject/body



* Visibility: **public**


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;



### setTemplateId

    mixed Gems_Mail_MailerAbstract::setTemplateId(integer $templateId)

set the base selected template. The actual message could be changed



* Visibility: **public**


#### Arguments
* $templateId **integer** - &lt;p&gt;Template ID&lt;/p&gt;



### setTo

    mixed Gems_Mail_MailerAbstract::setTo($newTo, $newToName)

set the To field, overwriting earlier settings completely



* Visibility: **public**


#### Arguments
* $newTo **mixed**
* $newToName **mixed**



### send

    mixed Gems_Mail_MailerAbstract::send()

Send the mail



* Visibility: **public**



