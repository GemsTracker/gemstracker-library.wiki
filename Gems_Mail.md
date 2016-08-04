Gems_Mail
===============






* Class name: Gems_Mail
* Namespace: 
* Parent class: MUtil_Mail



Constants
----------


### MAIL_NO_ENCRYPT

    const MAIL_NO_ENCRYPT = 0





### MAIL_SSL

    const MAIL_SSL = 1





### MAIL_TLS

    const MAIL_TLS = 2





Properties
----------


### $escort

    public \GemsEscort $escort = null





* Visibility: **public**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $_charset

    protected string $_charset = 'utf-8'

Mail character set

For Gems we use utf-8 as default instead op iso-8859-1

* Visibility: **protected**


### $mailServers

    protected mixed $mailServers = array()





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed Gems_Mail::__construct($charset)





* Visibility: **public**


#### Arguments
* $charset **mixed**



### addTo

    \Zend_Mail Gems_Mail::addTo(string|array $email, string $name, boolean $bounce)

Adds To-header and recipient, $email can be an array, or a single string address



* Visibility: **public**


#### Arguments
* $email **string|array**
* $name **string**
* $bounce **boolean** - &lt;p&gt;When true the e-mail is bounced to the from address, when omitted bounce is read from project settings&lt;/p&gt;



### bounceCheck

    boolean Gems_Mail::bounceCheck()

Returns true if the "email.bounce" setting exists in the project
configuration and is true



* Visibility: **public**




### checkTransport

    \Zend_Mail_Transport_Abstract Gems_Mail::checkTransport(\email $from)

Returns \Zend_Mail_Transport_Abstract when something else than the default mail protocol should be used.



* Visibility: **public**


#### Arguments
* $from **email** - &lt;p&gt;address $from&lt;/p&gt;



### getHtmlTemplate

    string Gems_Mail::getHtmlTemplate()

Returns the the current template



* Visibility: **public**




### setTemplateStyle

    \MUtil_Mail Gems_Mail::setTemplateStyle(string $style)

Set the template using style as basis



* Visibility: **public**


#### Arguments
* $style **string**



### send

    mixed Gems_Mail::send($transport)





* Visibility: **public**


#### Arguments
* $transport **mixed**


