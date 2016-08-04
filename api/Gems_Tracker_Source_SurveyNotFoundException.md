Gems_Tracker_Source_SurveyNotFoundException
===============

A fieldmap object adds LS source code knowledge and interpretation to the database data
about a survey. This enables the code to work with the survey object.




* Class name: Gems_Tracker_Source_SurveyNotFoundException
* Namespace: 
* Parent class: [Gems_Exception](Gems_Exception.md)





Properties
----------


### $info

    private string $info

Optional extra information on the exception



* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Exception::__construct(String $msg, integer $code, \Exception $previous, string $info)





* Visibility: **public**
* This method is defined by [Gems_Exception](Gems_Exception.md)


#### Arguments
* $msg **String** - &lt;p&gt;The message&lt;/p&gt;
* $code **integer** - &lt;p&gt;the HttpResponseCode for this exception&lt;/p&gt;
* $previous **Exception**
* $info **string** - &lt;p&gt;Optional extra information on the exception&lt;/p&gt;



### getInfo

    String Gems_Exception::getInfo()

Returns optional extra information in the exception



* Visibility: **public**
* This method is defined by [Gems_Exception](Gems_Exception.md)




### setInfo

    mixed Gems_Exception::setInfo(string $info)

Optional extra information on the exception



* Visibility: **public**
* This method is defined by [Gems_Exception](Gems_Exception.md)


#### Arguments
* $info **string**


