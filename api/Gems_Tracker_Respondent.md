Gems_Tracker_Respondent
===============

Extends \MUtil_Registry_TargetAbstract with the ability to create PHP
callables by request an existing method using $this-&gt;methodName.




* Class name: Gems_Tracker_Respondent
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $_gemsData

    protected array $_gemsData





* Visibility: **protected**


### $addLoginCheck

    protected boolean $addLoginCheck = false

Allow login info to be loaded



* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $exists

    public Boolean $exists = false





* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $maxPhoneNumber

    protected integer $maxPhoneNumber = 4





* Visibility: **protected**


### $model

    protected \Gems_Model_RespondentModel $model





* Visibility: **protected**


### $organizationId

    private integer $organizationId





* Visibility: **private**


### $patientId

    private string $patientId





* Visibility: **private**


### $respondentId

    protected integer $respondentId





* Visibility: **protected**


### $respondentLanguage

    protected string $respondentLanguage





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_Respondent::__construct(string $patientId, integer $organizationId, integer $respondentId)





* Visibility: **public**


#### Arguments
* $patientId **string** - &lt;p&gt;Patient number, you can use $respondentId instead&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $respondentId **integer** - &lt;p&gt;Optional respondent id, used when patient id is empty&lt;/p&gt;



### afterRegistry

    void Gems_Tracker_Respondent::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### applyToMenuSource

    \Gems_Tracker_RespondentTrack Gems_Tracker_Respondent::applyToMenuSource(\Gems_Menu_ParameterSource $source)

Set menu parameters from this token



* Visibility: **public**


#### Arguments
* $source **[Gems_Menu_ParameterSource](Gems_Menu_ParameterSource.md)**



### getArrayCopy

    array Gems_Tracker_Respondent::getArrayCopy()

Creates a copy of the data data



* Visibility: **public**




### getBirthday

    \MUtil_Date|null Gems_Tracker_Respondent::getBirthday()

Get the birthdate



* Visibility: **public**




### getConsent

    \Gems\Util\ConsentCode Gems_Tracker_Respondent::getConsent()

Get the birthdate



* Visibility: **public**




### getEmailAddress

    string Gems_Tracker_Respondent::getEmailAddress()

Get Email adres of respondent



* Visibility: **public**




### getFirstName

    string Gems_Tracker_Respondent::getFirstName()

Get First name of respondent



* Visibility: **public**




### getFullName

    string Gems_Tracker_Respondent::getFullName()

Get the formal name of respondent



* Visibility: **public**




### getGender

    string Gems_Tracker_Respondent::getGender()

Get a single char code for the gender (normally M/F/U)



* Visibility: **public**




### getGreeting

    string Gems_Tracker_Respondent::getGreeting()

Get the propper greeting of respondent



* Visibility: **public**




### getGreetingNL

    string Gems_Tracker_Respondent::getGreetingNL()

Get the propper greeting of respondent



* Visibility: **public**




### getId

    integer Gems_Tracker_Respondent::getId()





* Visibility: **public**




### getLanguage

    string Gems_Tracker_Respondent::getLanguage()

Get the respondents prefered language



* Visibility: **public**




### getLastName

    string Gems_Tracker_Respondent::getLastName()

Get Last name of respondent



* Visibility: **public**




### getName

    string Gems_Tracker_Respondent::getName()

Get the full name (firstname, prefix and last name)



* Visibility: **public**




### getOrganization

    \Gems_User_Organization Gems_Tracker_Respondent::getOrganization()





* Visibility: **public**




### getOrganizationId

    integer Gems_Tracker_Respondent::getOrganizationId()





* Visibility: **public**




### getPatientId

    string Gems_Tracker_Respondent::getPatientId()

Get Patient number of respondent



* Visibility: **public**




### getPatientNumber

    string Gems_Tracker_Respondent::getPatientNumber()





* Visibility: **public**




### getPhonenumber

    string Gems_Tracker_Respondent::getPhonenumber()

Get the first entered phonenumber of the respondent.



* Visibility: **public**




### getRespondentModel

    \Gems_Model_RespondentModel Gems_Tracker_Respondent::getRespondentModel()





* Visibility: **public**




### getReceptionCode

    \Gems_Util_ReceptionCode Gems_Tracker_Respondent::getReceptionCode()

Return the \Gems_Util_ReceptionCode object



* Visibility: **public**




### refresh

    mixed Gems_Tracker_Respondent::refresh()

Refresh the data



* Visibility: **public**




### restoreTracks

    integer Gems_Tracker_Respondent::restoreTracks(\Gems_Util_ReceptionCode $oldCode, \Gems_Util_ReceptionCode $newCode)

Restores tracks for a respondent, when the reception code matches the given $oldCode

Used when restoring a respondent, and the restore tracks box is checked. This will
also restore all tokens in the tracks that have the same codes.

* Visibility: **public**


#### Arguments
* $oldCode **[Gems_Util_ReceptionCode](Gems_Util_ReceptionCode.md)** - &lt;p&gt;The old reception code&lt;/p&gt;
* $newCode **[Gems_Util_ReceptionCode](Gems_Util_ReceptionCode.md)** - &lt;p&gt;the new reception code&lt;/p&gt;



### setLocale

    mixed Gems_Tracker_Respondent::setLocale($locale)

Overwrite the respondents prefered language



* Visibility: **public**


#### Arguments
* $locale **mixed**



### setReceptionCode

    \Gems_Util_ReceptionCode Gems_Tracker_Respondent::setReceptionCode(string $newCode)

Set the reception code for a respondent and cascade non-success codes to the
tracks / surveys.



* Visibility: **public**


#### Arguments
* $newCode **string** - &lt;p&gt;String or \Gems_Util_ReceptionCode&lt;/p&gt;



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


