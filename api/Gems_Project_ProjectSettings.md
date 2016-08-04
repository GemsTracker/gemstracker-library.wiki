Gems_Project_ProjectSettings
===============

Class that extends Array object to add Gems specific functions.




* Class name: Gems_Project_ProjectSettings
* Namespace: 
* Parent class: ArrayObject





Properties
----------


### $_responsesDb

    protected \Zend_Db_Adapter_Abstract $_responsesDb

The db adapter for the responses



* Visibility: **protected**


### $defaultSessionTimeout

    protected integer $defaultSessionTimeout = 1800

The default session time out for this project in seconds.

Can be overruled in sesssion.idleTimeout

* Visibility: **protected**


### $minimumSuperPasswordLength

    protected integer $minimumSuperPasswordLength = 10

The minimum length for the password of a super admin
on a production server.



* Visibility: **protected**


### $requiredKeys

    protected array $requiredKeys = array('css' => array('gems'), 'locale' => array('default'), 'salt')

Array of required keys. Give a string value for root keys
or name => array() values for required subs keys.

Deeper levels are not supported at the moment.

* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Project_ProjectSettings::__construct(mixed $array)

Creates the object and checks for required values.



* Visibility: **public**


#### Arguments
* $array **mixed**



### _getDefaultValues

    mixed Gems_Project_ProjectSettings::_getDefaultValues()

Set the default values for all keys.

By doing this, we make sure the settings show up in the project information
with the defaults even if the settings was not present in the project.ini

* Visibility: **public**




### _getPasswordRules

    void Gems_Project_ProjectSettings::_getPasswordRules(array $current, array $codes, array $rules)

Add recursively the rules active for this specific set of codes.



* Visibility: **protected**


#### Arguments
* $current **array** - &lt;p&gt;The current (part)sub) array of $this-&gt;passwords to check&lt;/p&gt;
* $codes **array** - &lt;p&gt;An array of code names that identify rules that should be used only for those codes.&lt;/p&gt;
* $rules **array** - &lt;p&gt;The array that stores the activated rules.&lt;/p&gt;



### checkRequiredValues

    void Gems_Project_ProjectSettings::checkRequiredValues()

This function checks for the required project settings.

Overrule this function or the $requiredParameters to add extra required settings.

* Visibility: **public**




### checkSuperAdminPassword

    boolean Gems_Project_ProjectSettings::checkSuperAdminPassword(string $password)

Checks the super admin password, if it exists



* Visibility: **public**


#### Arguments
* $password **string**



### decrypt

    \decrypted Gems_Project_ProjectSettings::decrypt(string $input, string $method)

Decrypt a string encrypted with encrypt()



* Visibility: **public**


#### Arguments
* $input **string** - &lt;p&gt;String to decrypt&lt;/p&gt;
* $method **string** - &lt;p&gt;The method used for encrypting (null = no encryption)&lt;/p&gt;



### encrypt

    \decrypted Gems_Project_ProjectSettings::encrypt(string $input, string $method)

Reversibly encrypt a string



* Visibility: **public**


#### Arguments
* $input **string** - &lt;p&gt;String to decrypt&lt;/p&gt;
* $method **string** - &lt;p&gt;The method used for encrypting (null = no encryption)&lt;/p&gt;



### getAskDelay

    integer Gems_Project_ProjectSettings::getAskDelay(\Zend_Controller_Request_Abstract $request, boolean $wasAnswered)

Calculate the delay between surveys being asked for this request. Zero means forward
at once, a negative value means wait forever.



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $wasAnswered **boolean** - &lt;p&gt;When true use the ask delay&lt;/p&gt;



### getAskThrottleSettings

    array Gems_Project_ProjectSettings::getAskThrottleSettings()

Returns an array with throttling settings for the ask
controller



* Visibility: **public**




### getCache

    string Gems_Project_ProjectSettings::getCache()

Get the specified cache method from project settings



* Visibility: **public**




### getConsoleRole

    string Gems_Project_ProjectSettings::getConsoleRole()

Get the specified role for the console user from the project setttings.

If the role is not defined (or does not exist) running GemsTracker in
console mode requires the users login name, organization and password to
be specified on the command line.

* Visibility: **public**




### getConsoleUrl

    string Gems_Project_ProjectSettings::getConsoleUrl()

The site url during command line actions



* Visibility: **public**




### getDefaultOrganization

    integer Gems_Project_ProjectSettings::getDefaultOrganization()

Returns an (optional) default organization from the project settings



* Visibility: **public**




### getDefaultTrackId

    integer Gems_Project_ProjectSettings::getDefaultTrackId()

Returns an (optional) default track id from the project settings

Usually used in by single track project

* Visibility: **public**




### getDescription

    string Gems_Project_ProjectSettings::getDescription()

Returns the public description of this project.



* Visibility: **public**




### getDocumentationUrl

    string Gems_Project_ProjectSettings::getDocumentationUrl()

Returns the documentation url



* Visibility: **public**




### getEmailBcc

    string Gems_Project_ProjectSettings::getEmailBcc()

The the email BCC address - if any



* Visibility: **public**




### getEmailBounce

    boolean Gems_Project_ProjectSettings::getEmailBounce()

Should all mail be bounced to the sender?



* Visibility: **public**




### getEmailCreateAccount

    string Gems_Project_ProjectSettings::getEmailCreateAccount()

The default Email Template for Create Account



* Visibility: **public**




### getEmailMultiLanguage

    boolean Gems_Project_ProjectSettings::getEmailMultiLanguage()

Check if multiple language mail templates is supported



* Visibility: **public**




### getEmailResetPassword

    string Gems_Project_ProjectSettings::getEmailResetPassword()

The default Email template for Reset password



* Visibility: **public**




### getFileImportRoot

    string Gems_Project_ProjectSettings::getFileImportRoot()

Get the directory to use as the root for automatic import



* Visibility: **public**




### getForumUrl

    string Gems_Project_ProjectSettings::getForumUrl()

Returns the forum url



* Visibility: **public**




### getFrom

    string Gems_Project_ProjectSettings::getFrom()

Returns the from address



* Visibility: **public**




### getImageDir

    string Gems_Project_ProjectSettings::getImageDir()

Returns the from address



* Visibility: **public**




### getInitialPassword

    String Gems_Project_ProjectSettings::getInitialPassword()

Returns the initial password specified for users - if any.



* Visibility: **public**




### getJQueryLocal

    boolean Gems_Project_ProjectSettings::getJQueryLocal()

Get the local jQuery directory (without base url)

Instead of e.g. google Content Delivery Network.

* Visibility: **public**




### getLocaleDefault

    string Gems_Project_ProjectSettings::getLocaleDefault()

Get the default locale



* Visibility: **public**




### getLogLevel

    integer Gems_Project_ProjectSettings::getLogLevel()

Get the logLevel to use with the \Gems_Log

Default settings is for development and testing environment to use \Zend_Log::DEBUG and
for all other environments to use the \Zend_Log::ERR level. This can be overruled by
specifying a logLevel in the project.ini

Using a level higher than \Zend_Log::ERR will output full error messages, traces and request
info to the logfile. Please be aware that this might introduce a security risk as passwords
might be written to the logfile in plain text.

* Visibility: **public**




### getLogLevelDefault

    integer Gems_Project_ProjectSettings::getLogLevelDefault()

Return the default logLevel to use with the \Gems_Log

Default settings is for development and testing environment to use \Zend_Log::DEBUG and
for all other environments to use the \Zend_Log::ERR level. This can be overruled by
specifying a logLevel in the project.ini

* Visibility: **public**




### getLongDescription

    string Gems_Project_ProjectSettings::getLongDescription(string $language)

Return a long description, in the correct language if available



* Visibility: **public**


#### Arguments
* $language **string** - &lt;p&gt;Iso code languahe&lt;/p&gt;



### getMailFields

    array Gems_Project_ProjectSettings::getMailFields()

Array of field name => values for sending E-Mail



* Visibility: **public**




### getManualUrl

    string Gems_Project_ProjectSettings::getManualUrl()

Returns the manual url



* Visibility: **public**




### getMonitorFrom

    string Gems_Project_ProjectSettings::getMonitorFrom(string $name)

Get the form address for monitor messages



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;Optional section name&lt;/p&gt;



### getMonitorPeriod

    string Gems_Project_ProjectSettings::getMonitorPeriod(string $name)

Get the period for monitor messages, optionally for a name



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;Optional section name&lt;/p&gt;



### getMonitorTo

    string Gems_Project_ProjectSettings::getMonitorTo(string $name)

Get the to addresses for monitor messages, optionally for a name



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;Optional section name&lt;/p&gt;



### getName

    string Gems_Project_ProjectSettings::getName()

Returns the public name of this project.



* Visibility: **public**




### getPasswordRules

    array Gems_Project_ProjectSettings::getPasswordRules(array $codes)

Get the rules active for this specific set of codes.



* Visibility: **public**


#### Arguments
* $codes **array** - &lt;p&gt;An array of code names that identify rules that should be used only for those codes.&lt;/p&gt;



### getResponseDatabase

    \Zend_Db_Adapter_Abstract Gems_Project_ProjectSettings::getResponseDatabase()

The response database with a table with one row for each token answer.



* Visibility: **public**




### getSessionTimeOut

    integer Gems_Project_ProjectSettings::getSessionTimeOut()

Timeout for sessions in seconds.



* Visibility: **public**




### getSiteEmail

    string Gems_Project_ProjectSettings::getSiteEmail()

The site email address - if any



* Visibility: **public**




### getSuperAdminName

    string Gems_Project_ProjectSettings::getSuperAdminName()

Returns the super admin name, if any



* Visibility: **public**




### getSuperAdminPassword

    string Gems_Project_ProjectSettings::getSuperAdminPassword()

Returns the super admin password, if it exists



* Visibility: **protected**




### getSuperAdminIPRanges

    string Gems_Project_ProjectSettings::getSuperAdminIPRanges()

Returns the super admin ip range, if it exists



* Visibility: **public**




### getSupportUrl

    string Gems_Project_ProjectSettings::getSupportUrl()

Returns the support url



* Visibility: **public**




### getValueHash

    string Gems_Project_ProjectSettings::getValueHash(string $value, $algorithm)

Returns a salted hash optionally using the specified hash algorithm



* Visibility: **public**


#### Arguments
* $value **string** - &lt;p&gt;The value to hash&lt;/p&gt;
* $algorithm **mixed**



### hasAnySupportUrl

    boolean Gems_Project_ProjectSettings::hasAnySupportUrl()

True at least one support url exists.



* Visibility: **public**




### hasBugsUrl

    boolean Gems_Project_ProjectSettings::hasBugsUrl()

True the bugs url exists.



* Visibility: **public**




### hasInitialPassword

    boolean Gems_Project_ProjectSettings::hasInitialPassword()

True if an initial password was specified for users.



* Visibility: **public**




### hasResponseDatabase

    boolean Gems_Project_ProjectSettings::hasResponseDatabase()

True when a response database with a table with one row for each token answer should exist.



* Visibility: **public**




### isConsoleAllowed

    string Gems_Project_ProjectSettings::isConsoleAllowed()

Is running GemsTracker from the console allowed

If allowed you can call index.php from the command line.
Use -h as a parameter to get more info, e.g:
<code>
php.exe -f index.php -- -f
</code>
The -- is needed because otherwise the command is interpreted
as php.exe -h.

* Visibility: **public**




### isHttpsRequired

    boolean Gems_Project_ProjectSettings::isHttpsRequired()

Is the use of https required for this site?



* Visibility: **public**




### isJQueryLocal

    boolean Gems_Project_ProjectSettings::isJQueryLocal()

Does this project use a local jQuery

Instead of e.g. google Content Delivery Network.

* Visibility: **public**




### isBootstrapLocal

    boolean Gems_Project_ProjectSettings::isBootstrapLocal()

Does this project use a local Bootstrap

Instead of e.g. google Content Delivery Network.

* Visibility: **public**




### isLoginShared

    boolean Gems_Project_ProjectSettings::isLoginShared()

Is login shared between organizations (which therefore require
a unique staff logon id for each user, instead of for each
user within an organization).



* Visibility: **public**




### isMultiLocale

    boolean Gems_Project_ProjectSettings::isMultiLocale()

Is this project use a multi locale project



* Visibility: **public**




### isValidUntilRequired

    boolean Gems_Project_ProjectSettings::isValidUntilRequired()

Is a valid until date required for each round in each track



* Visibility: **public**




### useCsrfCheck

    boolean Gems_Project_ProjectSettings::useCsrfCheck()

Does this project use Csrf checks



* Visibility: **public**



