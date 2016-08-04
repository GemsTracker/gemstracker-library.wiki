Gems_Agenda_Appointment
===============






* Class name: Gems_Agenda_Appointment
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $_appointmentId

    protected integer $_appointmentId





* Visibility: **protected**


### $_gemsData

    protected array $_gemsData = array()





* Visibility: **protected**


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $exists

    public boolean $exists = true

True when the token does exist.



* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Agenda_Appointment::__construct(mixed $appointmentData)

Creates the appointments object



* Visibility: **public**


#### Arguments
* $appointmentData **mixed** - &lt;p&gt;Appointment Id or array containing appointment record&lt;/p&gt;



### _ensureRespondentOrgData

    mixed Gems_Agenda_Appointment::_ensureRespondentOrgData()

Makes sure the respondent data is part of the $this->_gemsData



* Visibility: **protected**




### checkRegistryRequestsAnswers

    boolean Gems_Agenda_Appointment::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getActivityDescription

    string Gems_Agenda_Appointment::getActivityDescription()

Return the description of the current ativity



* Visibility: **public**




### getActivityId

    integer Gems_Agenda_Appointment::getActivityId()

Return the id of the current activity



* Visibility: **public**




### getAdmissionTime

    \MUtil_Date Gems_Agenda_Appointment::getAdmissionTime()

Return the admission time



* Visibility: **public**




### getAttendedById

    integer Gems_Agenda_Appointment::getAttendedById()

Get the DB id of the attending by person



* Visibility: **public**




### getComment

    string Gems_Agenda_Appointment::getComment()

The cooment to the appointment



* Visibility: **public**




### getDisplayString

    string Gems_Agenda_Appointment::getDisplayString()

Get a general description of this appointment



* Visibility: **public**




### getId

    integer Gems_Agenda_Appointment::getId()

Return the appointment id



* Visibility: **public**




### getLocationDescription

    string Gems_Agenda_Appointment::getLocationDescription()

Return the description of the current location



* Visibility: **public**




### getLocationId

    integer Gems_Agenda_Appointment::getLocationId()

Get the DB id of the location



* Visibility: **public**




### getOrganizationId

    integer Gems_Agenda_Appointment::getOrganizationId()





* Visibility: **public**




### getPatientNumber

    string Gems_Agenda_Appointment::getPatientNumber()





* Visibility: **public**




### getProcedureDescription

    string Gems_Agenda_Appointment::getProcedureDescription()

Return the description of the current procedure



* Visibility: **public**




### getProcedureId

    integer Gems_Agenda_Appointment::getProcedureId()

Return the id of the current procedure



* Visibility: **public**




### getReferredById

    integer Gems_Agenda_Appointment::getReferredById()

Get the DB id of the referred by person



* Visibility: **public**




### getRespondent

    \Gems_Tracker_Respondent Gems_Agenda_Appointment::getRespondent()

Return the respondent object



* Visibility: **public**




### getRespondentId

    integer Gems_Agenda_Appointment::getRespondentId()

Return the user / respondent id



* Visibility: **public**




### getSource

    string Gems_Agenda_Appointment::getSource()

The source of the appointment



* Visibility: **public**




### getSourceId

    string Gems_Agenda_Appointment::getSourceId()

The source id of the appointment



* Visibility: **public**




### getSubject

    string Gems_Agenda_Appointment::getSubject()

The subject of the appointment



* Visibility: **public**




### isActive

    \type Gems_Agenda_Appointment::isActive()

Return true when the satus is active



* Visibility: **public**




### refresh

    \Gems_Agenda_Appointment Gems_Agenda_Appointment::refresh(array $gemsData)





* Visibility: **public**


#### Arguments
* $gemsData **array** - &lt;p&gt;Optional, the data refresh with, otherwise refresh from database.&lt;/p&gt;



### updateTracks

    integer Gems_Agenda_Appointment::updateTracks()

Recalculate all tracks that use this appointment



* Visibility: **public**



