Gems\Agenda\AppointmentFilterInterface
===============






* Interface name: AppointmentFilterInterface
* Namespace: Gems\Agenda
* This is an **interface**






Methods
-------


### exchangeArray

    mixed Gems\Agenda\AppointmentFilterInterface::exchangeArray(array $data)

Load the object from a data array



* Visibility: **public**


#### Arguments
* $data **array**



### getAppointmentFieldId

    integer Gems\Agenda\AppointmentFilterInterface::getAppointmentFieldId()

The appointment field id from gtap_id_app_field



* Visibility: **public**




### getFieldId

    string Gems\Agenda\AppointmentFilterInterface::getFieldId()

The field id as it is recognized be the track engine



* Visibility: **public**




### getFilterId

    integer Gems\Agenda\AppointmentFilterInterface::getFilterId()

The filter id



* Visibility: **public**




### getName

    string Gems\Agenda\AppointmentFilterInterface::getName()

The name of the filter



* Visibility: **public**




### getSqlWhere

    string Gems\Agenda\AppointmentFilterInterface::getSqlWhere()

Generate a where statement to filter the appointment model



* Visibility: **public**




### getTrackAppointmentFieldId

    integer Gems\Agenda\AppointmentFilterInterface::getTrackAppointmentFieldId()

The track field id for the filter



* Visibility: **public**




### getTrackId

    integer Gems\Agenda\AppointmentFilterInterface::getTrackId()

The track id for the filter



* Visibility: **public**




### getWaitDays

    integer Gems\Agenda\AppointmentFilterInterface::getWaitDays()

The number of days to wait between track creation



* Visibility: **public**




### isCreator

    boolean Gems\Agenda\AppointmentFilterInterface::isCreator()

Should this track be created when it does not exist?



* Visibility: **public**




### matchAppointment

    boolean Gems\Agenda\AppointmentFilterInterface::matchAppointment(\Gems\Agenda\Gems_Agenda_Appointment $appointment)

Check a filter for a match



* Visibility: **public**


#### Arguments
* $appointment **Gems\Agenda\Gems_Agenda_Appointment**


