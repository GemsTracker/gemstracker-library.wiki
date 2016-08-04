Gems_User_User
===============

User object that mimicks the old $this-&gt;session behaviour




* Class name: Gems_User_User
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $_authResult

    protected \Zend_Auth_Result $_authResult





* Visibility: **protected**


### $_vars

    private \ArrayObject $_vars





* Visibility: **private**


### $acl

    protected \MUtil_Acl $acl

Required



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db

Required



* Visibility: **protected**


### $definition

    protected \Gems_User_UserDefinitionInterface $definition

Required, set in constructor



* Visibility: **protected**


### $failureBlockCount

    protected integer $failureBlockCount = 6

Sets number failed accounts that trigger a block



* Visibility: **protected**


### $failureIgnoreTime

    protected integer $failureIgnoreTime = 600

Sets number of seconds until a previous failed login can be ignored



* Visibility: **protected**


### $possibleOrgIds

    public array $possibleOrgIds = array(\MUtil_Model::REQUEST_ID2, 'gr2o_id_organization', 'gr2t_id_organization', 'gap_id_organization', 'gto_id_organization', 'gor_id_organization', 'gla_organization', 'grco_organization')

Array containing the parameter names that may point to an organization



* Visibility: **public**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request





* Visibility: **protected**


### $session

    protected \Zend_Session_Namespace $session

Required



* Visibility: **protected**


### $userLoader

    protected \Gems_User_UserLoader $userLoader

Required



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_User_User::__construct(mixed $settings, \Gems_User_UserDefinitionInterface $definition)

Creates the class for this user.



* Visibility: **public**


#### Arguments
* $settings **mixed** - &lt;p&gt;Array, \Zend_Session_Namespace or \ArrayObject for this user.&lt;/p&gt;
* $definition **[Gems_User_UserDefinitionInterface](Gems_User_UserDefinitionInterface.md)** - &lt;p&gt;The user class definition.&lt;/p&gt;



### _getVar

    mixed Gems_User_User::_getVar(string $name)

Get a value in whatever store is used by this object.



* Visibility: **protected**


#### Arguments
* $name **string**



### _getVariableStore

    \ArrayObject Gems_User_User::_getVariableStore()

The store currently used.



* Visibility: **private**




### _hasVar

    boolean Gems_User_User::_hasVar(string $name)

Checks for existence of a value in whatever store is used by this object.



* Visibility: **protected**


#### Arguments
* $name **string**



### _setVar

    void Gems_User_User::_setVar(string $name, mixed $value)

Sets a value in whatever store is used by this object.



* Visibility: **protected**


#### Arguments
* $name **string**
* $value **mixed**



### _unsetVar

    void Gems_User_User::_unsetVar(string $name)

Sets a value in whatever store is used by this object.



* Visibility: **protected**


#### Arguments
* $name **string**



### afterAuthorization

    mixed Gems_User_User::afterAuthorization(\Zend_Auth_Result $result, $lastAuthorizer)

Process everything after authentication.



* Visibility: **protected**


#### Arguments
* $result **Zend_Auth_Result**
* $lastAuthorizer **mixed**



### applyToMenuSource

    \Gems_User_User Gems_User_User::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this user



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### authenticate

    \Zend_Auth_Result Gems_User_User::authenticate(string $password, boolean $testPassword)

Authenticate a users credentials using the submitted form



* Visibility: **public**


#### Arguments
* $password **string** - &lt;p&gt;The password to test&lt;/p&gt;
* $testPassword **boolean** - &lt;p&gt;Set to false to test the non-password checks only&lt;/p&gt;



### authorizeBlock

    mixed Gems_User_User::authorizeBlock()

Checks if the user is allowed to login or is blocked

An adapter authorizes and if the end resultis boolean, string or array
it is converted into a \Zend_Auth_Result.

* Visibility: **protected**




### authorizeIp

    mixed Gems_User_User::authorizeIp()

Checks if the user is allowed to login using the current IP address
according to the group he is in

An adapter authorizes and if the end resultis boolean, string or array
it is converted into a \Zend_Auth_Result.

* Visibility: **protected**




### authorizeOrgIp

    mixed Gems_User_User::authorizeOrgIp()

Checks if the user is allowed to login using the current IP address
according to his BASE organization

An adapter authorizes and if the end resultis boolean, string or array
it is converted into a \Zend_Auth_Result.

* Visibility: **protected**




### canLoginHere

    boolean Gems_User_User::canLoginHere()

True when the current url is one where this user is allowed to login.

If the url is a fixed organization url and the user is not allowed to
access this organization, then this function returns false.

* Visibility: **public**




### canResetPassword

    boolean Gems_User_User::canResetPassword()

Return true if a password reset key can be created.



* Visibility: **public**




### canSetPassword

    boolean Gems_User_User::canSetPassword()

Return true if the password can be set.



* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems_User_User::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getAllowedStaffGroups

    array Gems_User_User::getAllowedStaffGroups()

Retrieve an array of groups the user is allowed to assign: his own group and all groups
he/she inherits rights from



* Visibility: **public**




### getAllowedIPRanges

    string Gems_User_User::getAllowedIPRanges()

Returns the list of allowed IP ranges (separated by colon)



* Visibility: **public**




### getAllowedOrganizations

    array Gems_User_User::getAllowedOrganizations()

Get an array of OrgId => Org Name for all allowed organizations for the current loggedin user



* Visibility: **public**




### getAllowedRoles

    array Gems_User_User::getAllowedRoles()

Returns the current roles a user may set.

NOTE! A user can set a role, unless it <em>requires a higher role level</em>.

I.e. an admin is not allowed to set a super role as super inherits and expands admin. But it is
allowed to set the nologin and respondent roles that are not inherited by the admin as they are
in a different hierarchy.

An exception is the role master as it is set by the system. You gotta be a master to set the master
role.

* Visibility: **public**




### getBaseOrganization

    \Gems_User_Organization Gems_User_User::getBaseOrganization()

Returns the original (not the current) organization used by this user.



* Visibility: **public**




### getBaseOrganizationId

    integer Gems_User_User::getBaseOrganizationId()

Returns the original (not the current) organization id of this user.



* Visibility: **public**




### getChangePasswordForm

    \Gems_Form Gems_User_User::getChangePasswordForm($args_array)

Returns a form to change the possword for this user.



* Visibility: **public**


#### Arguments
* $args_array **mixed**



### getCurrentOrganization

    \Gems_User_Organization Gems_User_User::getCurrentOrganization()

Returns the organization that is currently used by this user.



* Visibility: **public**




### getCurrentOrganizationId

    integer Gems_User_User::getCurrentOrganizationId()

Returns the organization id that is currently used by this user.



* Visibility: **public**




### getEmailAddress

    boolean Gems_User_User::getEmailAddress()

Return true if this user has a password.



* Visibility: **public**




### getFrom

    string Gems_User_User::getFrom()

Returns the from address



* Visibility: **public**




### getFullName

    string Gems_User_User::getFullName()

Returns the full user name (first, prefix, last).



* Visibility: **public**




### getGenderGreeting

    array Gems_User_User::getGenderGreeting(string $locale)

Returns the gender for use as part of a sentence, e.g. Dear Mr/Mrs

In practice: starts lowercase

* Visibility: **protected**


#### Arguments
* $locale **string**



### getGenderHello

    array Gems_User_User::getGenderHello(string $locale)

Returns the gender for use in stand-alone name display

In practice: starts uppercase

* Visibility: **protected**


#### Arguments
* $locale **string**



### getGreeting

    integer Gems_User_User::getGreeting(string $locale)

Returns a standard greeting for the current user.



* Visibility: **public**


#### Arguments
* $locale **string**



### getGroup

    integer Gems_User_User::getGroup()

Returns the group number of the current user.



* Visibility: **public**




### getLocale

    string Gems_User_User::getLocale()

The locale set for this user.

.

* Visibility: **public**




### getLoginName

    string Gems_User_User::getLoginName()





* Visibility: **public**




### getMailFields

    array Gems_User_User::getMailFields(string $locale)

Array of field name => values for sending E-Mail



* Visibility: **public**


#### Arguments
* $locale **string**



### getPasswordAge

    integer Gems_User_User::getPasswordAge()

Return the number of days since last change of password



* Visibility: **public**




### getPasswordResetKey

    string Gems_User_User::getPasswordResetKey()

Return a password reset key



* Visibility: **public**




### getRequest

    \Zend_Controller_Request_Abstract Gems_User_User::getRequest()

Return the Request object



* Visibility: **public**




### getResetPasswordMailFields

    array Gems_User_User::getResetPasswordMailFields(string $locale)

Array of field name => values for sending a reset password E-Mail



* Visibility: **public**


#### Arguments
* $locale **string**



### getRespondentOrganizations

    array Gems_User_User::getRespondentOrganizations()

Get an array of OrgId => Org Name for all allowed organizations that can have
respondents for the current logged in user



* Visibility: **public**




### getRespondentOrgFilter

    array Gems_User_User::getRespondentOrgFilter()

Get an array of OrgId's for filtering on all allowed organizations that can have
respondents for the current logged in user



* Visibility: **public**




### getRespondentOrgWhere

    string Gems_User_User::getRespondentOrgWhere(string $fieldName, string $sep)

Get a where statement containing orgId's for combi field where statements on all
allowed organizations that can have respondents for the current logged in user



* Visibility: **public**


#### Arguments
* $fieldName **string** - &lt;p&gt;Field name separator&lt;/p&gt;
* $sep **string** - &lt;p&gt;Optional different value seperator&lt;/p&gt;



### getRole

    string Gems_User_User::getRole()

Returns the current user role.



* Visibility: **public**




### getRoles

    array Gems_User_User::getRoles()

Returns the current user roles.



* Visibility: **public**




### getSurveyReturn

    array Gems_User_User::getSurveyReturn()

get the parameters where the survey should return to



* Visibility: **public**




### getUserId

    integer Gems_User_User::getUserId()

Returns the user id, that identifies this user within this installation.

One user id might be connected to multiple logins for multiple organizations.

YES! This is the one you need, not getUserLoginId().

* Visibility: **public**




### getUserLoginId

    integer Gems_User_User::getUserLoginId()

Use ONLY in User package.

Returns the User package user id, that is unique for each login / organization id
combination, but does not directly identify this person.

In other words, this is not the id you use to track who changed what. It is only
used by parts of the User package.

* Visibility: **public**




### gotoStartPage

    \Gems_Menu_SubMenuItem Gems_User_User::gotoStartPage(\Gems_Menu $menu, \Zend_Controller_Request_Abstract $request)

Redirects the user to his/her start page.



* Visibility: **public**


#### Arguments
* $menu **[Gems_Menu](Gems_Menu.md)**
* $request **Zend_Controller_Request_Abstract**



### hasAllowedRole

    boolean Gems_User_User::hasAllowedRole()

Return true if this user has a role that is accessible by the current user,
i.e. is the current user allowed to change this specific user



* Visibility: **public**




### hasEmailAddress

    boolean Gems_User_User::hasEmailAddress()

Return true if this user has a password.



* Visibility: **public**




### hasPassword

    boolean Gems_User_User::hasPassword()

Return true if this user has a password.



* Visibility: **public**




### hasPrivilege

    boolean Gems_User_User::hasPrivilege(string $privilege)

Returns true if the role of the current user has the given privilege



* Visibility: **public**


#### Arguments
* $privilege **string**



### hasRole

    boolean Gems_User_User::hasRole(string $role)

Return true if this user has this role



* Visibility: **public**


#### Arguments
* $role **string**



### hasValidResetKey

    boolean Gems_User_User::hasValidResetKey()

True when the reset key is within it's timeframe and OK for the current organization



* Visibility: **public**




### isActive

    boolean Gems_User_User::isActive()





* Visibility: **public**




### isAllowedOrganization

    boolean Gems_User_User::isAllowedOrganization(integer $organizationId)

Is this organization in the list of currently allowed organizations?



* Visibility: **public**


#### Arguments
* $organizationId **integer**



### isBlockable

    boolean Gems_User_User::isBlockable()

True when this user must enter a new password.



* Visibility: **public**




### isCurrentUser

    boolean Gems_User_User::isCurrentUser()

Checks if this user is the current user



* Visibility: **public**




### isLogoutOnSurvey

    boolean Gems_User_User::isLogoutOnSurvey()

True when this user requires a logout after answering a survey



* Visibility: **public**




### isPasswordResetRequired

    boolean Gems_User_User::isPasswordResetRequired()

True when this user must enter a new password.



* Visibility: **public**




### isStaff

    boolean Gems_User_User::isStaff()

Returns true when this user is a staff member.



* Visibility: **public**




### loadAuthorizers

    array Gems_User_User::loadAuthorizers(string $password, boolean $testPassword)

Load the callables | results needed to authenticate/authorize this user

A callable will be called, then an adapter authorizes and if the end result
is boolean, string or array it is converted into a \Zend_Auth_Result.

* Visibility: **protected**


#### Arguments
* $password **string**
* $testPassword **boolean** - &lt;p&gt;Set to false to test on the non-password checks only&lt;/p&gt;



### loadResetPasswordCheckFields

    array Gems_User_User::loadResetPasswordCheckFields()

Returns an array of elements for check fields during password reset and/or
'label name' => 'required value' pairs. vor asking extra questions before allowing
a password change.

Default is asking for the username but you can e.g. ask for someones birthday.

* Visibility: **protected**




### refresh

    \Gems_User_User Gems_User_User::refresh(string $defName)





* Visibility: **public**


#### Arguments
* $defName **string** - &lt;p&gt;Optional&lt;/p&gt;



### refreshAllowedStaffGroups

    array Gems_User_User::refreshAllowedStaffGroups()

Allowes a refresh of the existing list of groups the user is allowed to assign:
his own group and all groups he/she inherits rights from



* Visibility: **public**




### refreshAllowedOrganizations

    \Gems_User_User Gems_User_User::refreshAllowedOrganizations()

Allowes a refresh of the existing list of organizations
for this user.



* Visibility: **public**




### reportPasswordWeakness

    mixed Gems_User_User::reportPasswordWeakness(string $password)

Check for password weakness.



* Visibility: **public**


#### Arguments
* $password **string** - &lt;p&gt;Or null when you want a report on all the rules for this password.&lt;/p&gt;



### sendMail

    mixed Gems_User_User::sendMail(string $subjectTemplate, string $bbBodyTemplate, boolean $useResetFields, string $locale)

Send an e-mail to this user



* Visibility: **public**


#### Arguments
* $subjectTemplate **string** - &lt;p&gt;A subject template in which {fields} are replaced&lt;/p&gt;
* $bbBodyTemplate **string** - &lt;p&gt;A BB Code body template in which {fields} are replaced&lt;/p&gt;
* $useResetFields **boolean** - &lt;p&gt;When true get a reset key for this user&lt;/p&gt;
* $locale **string** - &lt;p&gt;Optional locale&lt;/p&gt;



### setAsCurrentUser

    \Gems_User_User Gems_User_User::setAsCurrentUser(boolean $signalLoader, boolean $resetSessionId)

Set this user as the current user.

This means that the data about this user will be stored in a session.

* Visibility: **public**


#### Arguments
* $signalLoader **boolean** - &lt;p&gt;Do not set, except from UserLoader&lt;/p&gt;
* $resetSessionId **boolean** - &lt;p&gt;Should the session be reset?&lt;/p&gt;



### setCurrentOrganization

    \Gems_User_User Gems_User_User::setCurrentOrganization(mixed $organization)

Set the currently selected organization for this user



* Visibility: **public**


#### Arguments
* $organization **mixed** - &lt;p&gt;\Gems_User_Organization or an organization id.&lt;/p&gt;



### setLocale

    \Gems_User_User Gems_User_User::setLocale(string $locale)

Set the locale for this user.

.

* Visibility: **public**


#### Arguments
* $locale **string**



### setPassword

    \Gems_User_User Gems_User_User::setPassword(string $password)

Set the password, if allowed for this user type.



* Visibility: **public**


#### Arguments
* $password **string**



### setPasswordResetRequired

    \Gems_User_User Gems_User_User::setPasswordResetRequired(boolean $reset)





* Visibility: **public**


#### Arguments
* $reset **boolean**



### setRequest

    \Gems_User_User Gems_User_User::setRequest(\Zend_Controller_Request_Abstract $request)

Set the Request object



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### setSurveyReturn

    \Gems_User_User Gems_User_User::setSurveyReturn(mixed $return)

Set the parameters where the survey should return to



* Visibility: **public**


#### Arguments
* $return **mixed** - &lt;p&gt;\Zend_Controller_Request_Abstract, array of something that can be turned into one.&lt;/p&gt;



### unsetAsCurrentUser

    \Gems_User_User Gems_User_User::unsetAsCurrentUser(boolean $signalLoader)

Unsets this user as the current user.

This means that the data about this user will no longer be stored in a session.

* Visibility: **public**


#### Arguments
* $signalLoader **boolean** - &lt;p&gt;Do not set, except from UserLoader&lt;/p&gt;


