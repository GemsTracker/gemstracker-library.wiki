Gems_Tracker_Token_TokenLibrary
===============

Utility functions for token string functions




* Class name: Gems_Tracker_Token_TokenLibrary
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $tokenCaseSensitive

    protected mixed $tokenCaseSensitive





* Visibility: **protected**


### $tokenDisplayFormat

    protected mixed $tokenDisplayFormat





* Visibility: **protected**


### $tokenFormat

    protected mixed $tokenFormat





* Visibility: **protected**


### $tokenFrom

    protected mixed $tokenFrom





* Visibility: **protected**


### $tokenReuse

    protected mixed $tokenReuse





* Visibility: **protected**


### $tokenTo

    protected mixed $tokenTo





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Token_TokenLibrary::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### createToken

    string Gems_Tracker_Token_TokenLibrary::createToken(array $tokenData, integer $userId)

Creates a new token with a new random token Id



* Visibility: **public**


#### Arguments
* $tokenData **array**
* $userId **integer** - &lt;p&gt;Id of the user who takes the action (for logging)&lt;/p&gt;



### createTokenId

    string Gems_Tracker_Token_TokenLibrary::createTokenId()

Generates a random token and checks for uniqueness



* Visibility: **protected**




### filter

    string Gems_Tracker_Token_TokenLibrary::filter(string $token)

Removes all unacceptable characters from the input token and inserts any fixed characters left out



* Visibility: **public**


#### Arguments
* $token **string**



### getCaseSensitive

    boolean Gems_Tracker_Token_TokenLibrary::getCaseSensitive()





* Visibility: **public**




### getFormat

    string Gems_Tracker_Token_TokenLibrary::getFormat()

Display format describing token format



* Visibility: **public**




### getFrom

    string Gems_Tracker_Token_TokenLibrary::getFrom()

The characters that should not occur in a token



* Visibility: **public**




### getLength

    integer Gems_Tracker_Token_TokenLibrary::getLength()





* Visibility: **public**




### getReuse

    integer Gems_Tracker_Token_TokenLibrary::getReuse()

The number of days after completion a token can be used to look up other not completed tokens



* Visibility: **public**




### getTo

    string Gems_Tracker_Token_TokenLibrary::getTo()

The characters that replace characters that should not occur in a token



* Visibility: **public**




### hasReuse

    boolean Gems_Tracker_Token_TokenLibrary::hasReuse()

True if after completion a token can be used to look up other not completed tokens



* Visibility: **public**




### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


