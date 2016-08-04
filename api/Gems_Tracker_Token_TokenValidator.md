Gems_Tracker_Token_TokenValidator
===============

Checks whether a token kan be used for the ask/forward loop




* Class name: Gems_Tracker_Token_TokenValidator
* Namespace: 
* Parent class: MUtil_Registry_TargetAbstract
* This class implements: Zend_Validate_Interface




Properties
----------


### $_messages

    protected array $_messages





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $logger

    protected \Gems_Log $logger





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Optional



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project

Required



* Visibility: **protected**


### $tracker

    protected \Gems_Tracker_TrackerInterface $tracker





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Token_TokenValidator::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getMessages

    array Gems_Tracker_Token_TokenValidator::getMessages()

Returns an array of messages that explain why the most recent isValid()
call returned false. The array keys are validation failure message identifiers,
and the array values are the corresponding human-readable message strings.

If isValid() was never called or if the most recent isValid() call
returned true, then this method returns an empty array.

* Visibility: **public**




### getRequest

    mixed Gems_Tracker_Token_TokenValidator::getRequest()





* Visibility: **protected**




### isValid

    boolean Gems_Tracker_Token_TokenValidator::isValid(mixed $value)

Returns true if and only if $value meets the validation requirements

If $value fails validation, then this method returns false, and
getMessages() will return an array of messages that explain why the
validation failed.

* Visibility: **public**


#### Arguments
* $value **mixed**



### isValidToken

    boolean Gems_Tracker_Token_TokenValidator::isValidToken(mixed $value)

Seperate the incorrect tokens from the right tokens



* Visibility: **protected**


#### Arguments
* $value **mixed**


