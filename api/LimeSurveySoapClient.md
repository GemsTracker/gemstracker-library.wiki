LimeSurveySoapClient
===============

Not used anymore, checked if we could use soap connection. As soap is no longer a reliable
interface in LimeSurvey it is deprecated for now.




* Class name: LimeSurveySoapClient
* Namespace: 
* Parent class: MUtil_Validate_Url
* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.



Constants
----------


### ERROR_NO_LS_SOAP

    const ERROR_NO_LS_SOAP = 'noLimeServerSoap'



* **Warning:** this constant is **deprecated**. This means that this constant will likely be removed in a future version.




Methods
-------


### isValid

    boolean LimeSurveySoapClient::isValid(mixed $value, $context)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* $value **mixed**
* $context **mixed**


