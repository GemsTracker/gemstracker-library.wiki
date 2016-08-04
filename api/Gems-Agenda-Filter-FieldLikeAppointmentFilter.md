Gems\Agenda\Filter\FieldLikeAppointmentFilter
===============






* Class name: FieldLikeAppointmentFilter
* Namespace: Gems\Agenda\Filter
* Parent class: [Gems\Agenda\AppointmentFilterAbstract](Gems-Agenda-AppointmentFilterAbstract.md)



Constants
----------


### NO_MATCH_SQL

    const NO_MATCH_SQL = '1=0'





Properties
----------


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $_fieldList2

    protected array $_fieldList2





* Visibility: **protected**


### $_fieldList4

    protected array $_fieldList4





* Visibility: **protected**


### $_lookupTables

    protected mixed $_lookupTables = array('gap_id_organization' => array('tableName' => 'gems__organizations', 'tableId' => 'gor_id_organization', 'tableLikeFilter' => "gor_active = 1 AND gor_name LIKE '%s'"), 'gap_id_attended_by' => array('tableName' => 'gems__agenda_staff', 'tableId' => 'gas_id_staff', 'tableLikeFilter' => "gas_active = 1 AND gas_name LIKE '%s'"), 'gap_id_referred_by' => array('tableName' => 'gems__agenda_staff', 'tableId' => 'gas_id_staff', 'tableLikeFilter' => "gas_active = 1 AND gas_name LIKE '%s'"), 'gap_id_activity' => array('tableName' => 'gems__agenda_activities', 'tableId' => 'gaa_id_activity', 'tableLikeFilter' => "gaa_active = 1 AND gaa_name LIKE '%s'"), 'gap_id_procedure' => array('tableName' => 'gems__agenda_procedures', 'tableId' => 'gapr_id_procedure', 'tableLikeFilter' => "gapr_active = 1 AND gapr_name LIKE '%s'"), 'gap_id_location' => array('tableName' => 'gems__locations', 'tableId' => 'glo_id_location', 'tableLikeFilter' => "glo_active = 1 AND glo_name LIKE '%s'"))

List of lookup tables for linked values



* Visibility: **protected**


### $db

    protected mixed $db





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




### getAppointmentFieldVale

    mixed Gems\Agenda\Filter\FieldLikeAppointmentFilter::getAppointmentFieldVale(\Gems_Agenda_Appointment $appointment, string $field)

Get the field value from an appointment object



* Visibility: **public**


#### Arguments
* $appointment **[Gems_Agenda_Appointment](Gems_Agenda_Appointment.md)**
* $field **string**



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


