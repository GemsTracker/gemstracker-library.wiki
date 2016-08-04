Gems_Menu_ParameterSource
===============

ParameterSource is a central class for setting menu parameters.

As using $request to set menu items currently does not perform parameter tests,
this is the place to set variables that are used in a parameter filter.


* Class name: Gems_Menu_ParameterSource
* Namespace: 
* Parent class: ArrayObject
* This class implements: [Gems_Menu_ParameterSourceInterface](Gems_Menu_ParameterSourceInterface.md)






Methods
-------


### _setMulti

    mixed Gems_Menu_ParameterSource::_setMulti(mixed $value, string $name1, string $name2)

Helper function to set more than one array key to the same value



* Visibility: **private**


#### Arguments
* $value **mixed** - &lt;p&gt;The value to set&lt;/p&gt;
* $name1 **string** - &lt;p&gt;The first key to set&lt;/p&gt;
* $name2 **string** - &lt;p&gt;Optional, second key, number of keys is unlimited&lt;/p&gt;



### getMenuParameter

    mixed Gems_Menu_ParameterSourceInterface::getMenuParameter(string $name, mixed $default)

Returns a value to use as parameter for $name or
$default if this object does not contain the value.



* Visibility: **public**
* This method is defined by [Gems_Menu_ParameterSourceInterface](Gems_Menu_ParameterSourceInterface.md)


#### Arguments
* $name **string**
* $default **mixed**



### setAppointmentId

    mixed Gems_Menu_ParameterSource::setAppointmentId($appointmentId)





* Visibility: **public**


#### Arguments
* $appointmentId **mixed**



### setPatient

    mixed Gems_Menu_ParameterSource::setPatient($patientNumber, $organizationId)





* Visibility: **public**


#### Arguments
* $patientNumber **mixed**
* $organizationId **mixed**



### setRequestId

    mixed Gems_Menu_ParameterSource::setRequestId($requestId)





* Visibility: **public**


#### Arguments
* $requestId **mixed**



### setRespondentTrackId

    mixed Gems_Menu_ParameterSource::setRespondentTrackId($respTrackId)





* Visibility: **public**


#### Arguments
* $respTrackId **mixed**



### setRoundId

    mixed Gems_Menu_ParameterSource::setRoundId($roundId)





* Visibility: **public**


#### Arguments
* $roundId **mixed**



### setSurveyId

    mixed Gems_Menu_ParameterSource::setSurveyId($surveyId)





* Visibility: **public**


#### Arguments
* $surveyId **mixed**



### setTokenId

    mixed Gems_Menu_ParameterSource::setTokenId($tokenId)





* Visibility: **public**


#### Arguments
* $tokenId **mixed**



### setTrackId

    mixed Gems_Menu_ParameterSource::setTrackId($trackId)





* Visibility: **public**


#### Arguments
* $trackId **mixed**


