Gems\Agenda\Filter\SqlLikeAppointmentFilter
===============






* Class name: SqlLikeAppointmentFilter
* Namespace: Gems\Agenda\Filter
* Parent class: [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)



Constants
----------


### NO_MATCH_SQL

    const NO_MATCH_SQL = '1=0'





Properties
----------


### $_activities

    protected array $_activities

The activities that this filter matches or true when not matching against activities



* Visibility: **protected**


### $_procedures

    protected array $_procedures

The procdures that this filter matches or true when not matching against procdures



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $_data

    protected array $_data

Initial data settings



* Visibility: **protected**


Methods
-------


### afterLoad

    mixed Gems\Agenda\AppointmentFilterAbstract::afterLoad()

Override this function when you need to perform any actions when the data is loaded.

Test for the availability of variables as these objects can be loaded data first after
deserialization or registry variables first after normal instantiation.

That is why this function called both at the end of afterRegistry() and after exchangeArray(),
but NOT after unserialize().

After this the object should be ready for serialization

* Visibility: **protected**
* This method is defined by [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)




### getSqlWhere

    string Gems\Agenda\AppointmentFilterInterface::getSqlWhere()

Generate a where statement to filter the appointment model



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### matchAppointment

    boolean Gems\Agenda\AppointmentFilterInterface::matchAppointment(\Gems\Agenda\Gems_Agenda_Appointment $appointment)

Check a filter for a match



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)


#### Arguments
* $appointment **Gems\Agenda\Gems_Agenda_Appointment**



### afterRegistry

    void Gems\Agenda\AppointmentFilterAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)




### exchangeArray

    mixed Gems\Agenda\AppointmentFilterInterface::exchangeArray(array $data)

Load the object from a data array



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)


#### Arguments
* $data **array**



### getAppointmentFieldId

    integer Gems\Agenda\AppointmentFilterInterface::getAppointmentFieldId()

The appointment field id from gtap_id_app_field



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getFieldId

    string Gems\Agenda\AppointmentFilterInterface::getFieldId()

The field id as it is recognized be the track engine



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getFilterId

    integer Gems\Agenda\AppointmentFilterInterface::getFilterId()

The filter id



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getName

    string Gems\Agenda\AppointmentFilterInterface::getName()

The name of the filter



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getTrackAppointmentFieldId

    integer Gems\Agenda\AppointmentFilterInterface::getTrackAppointmentFieldId()

The track field id for the filter



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getTrackId

    integer Gems\Agenda\AppointmentFilterInterface::getTrackId()

The track id for the filter



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### getWaitDays

    integer Gems\Agenda\AppointmentFilterInterface::getWaitDays()

The number of days to wait between track creation



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### isCreator

    boolean Gems\Agenda\AppointmentFilterInterface::isCreator()

Should this track be created when it does not exist?



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)




### serialize

    string Gems\Agenda\AppointmentFilterAbstract::serialize()

By default only object variables starting with '_' are serialized in order to
avoid serializing any resource types loaded by
\MUtil_Translate_TranslateableAbstract



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)




### unserialize

    mixed Gems\Agenda\AppointmentFilterAbstract::unserialize(string $data)

Restore parameter values



* Visibility: **public**
* This method is defined by [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)


#### Arguments
* $data **string**


