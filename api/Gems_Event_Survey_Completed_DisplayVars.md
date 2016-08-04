Gems_Event_Survey_Completed_DisplayVars
===============

Displays the variables and their values to help create a new calculation

To start a new calculation you need to know the exact name of the variables returned
by the survey source. This event will show this information and the values for each
token it finds.


* Class name: Gems_Event_Survey_Completed_DisplayVars
* Namespace: 
* Parent class: [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)
* This class implements: [Gems_Event_SurveyCompletedEventInterface](Gems_Event_SurveyCompletedEventInterface.md)






Methods
-------


### getEventName

    string Gems_Event_EventInterface::getEventName()

A pretty name for use in dropdown selection boxes.



* Visibility: **public**
* This method is defined by [Gems_Event_EventInterface](Gems_Event_EventInterface.md)




### processTokenData

    array Gems_Event_SurveyCompletedEventInterface::processTokenData(\Gems_Tracker_Token $token)

Process the data and return the answers that should be changed.

Storing the changed values is handled by the calling function.

* Visibility: **public**
* This method is defined by [Gems_Event_SurveyCompletedEventInterface](Gems_Event_SurveyCompletedEventInterface.md)


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)** - &lt;p&gt;Gems token object&lt;/p&gt;



### addWhenChanged

    boolean Gems_Event_EventCalculations::addWhenChanged(string $name, mixed $value, array $results, array $tokenAnswers)

Adds value to $results when it is different from the value in $tokenAnswers.



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $name **string** - &lt;p&gt;The name of the values&lt;/p&gt;
* $value **mixed** - &lt;p&gt;The value to compare to&lt;/p&gt;
* $results **array** - &lt;p&gt;The results to add to&lt;/p&gt;
* $tokenAnswers **array** - &lt;p&gt;The answers to compare to&lt;/p&gt;



### _arrayFindName

    array Gems_Event_EventCalculations::_arrayFindName(array $tokenAnswers, string $fieldNames)

Finds those tokenAnswers array keys that contain "fieldNames" in their key.



* Visibility: **private**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $tokenAnswers **array**
* $fieldNames **string**



### averageInt

    float Gems_Event_EventCalculations::averageInt(array $tokenAnswers, mixed $fieldNames)

Returns the avarage over those $fieldNames values that exist in $tokenAnswers and are integers.



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $tokenAnswers **array** - &lt;p&gt;Array containing the answers&lt;/p&gt;
* $fieldNames **mixed** - &lt;p&gt;An array of those names that should be used or a string that should occur in all names that have to be selected.&lt;/p&gt;



### checkFloatChanged

    array Gems_Event_EventCalculations::checkFloatChanged(array $values, array $tokenAnswers)

Checks all $values for a change against $tokenAnswers as floats



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $values **array**
* $tokenAnswers **array**



### checkIntegerChanged

    array Gems_Event_EventCalculations::checkIntegerChanged(array $values, array $tokenAnswers)

Checks all $values for a change against $tokenAnswers as integer



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $values **array**
* $tokenAnswers **array**



### reverseCode

    integer Gems_Event_EventCalculations::reverseCode(integer $code, integer $min, integer $max)

Reverses the code value of an item.

Used when a code can have the values 1 to 5 or 0 to 9 and the reverse
outcome should be used, e.g.: 5 = 1, 4 = 2, 3 = 3, 2 = 4, 1 = 5.

* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $code **integer**
* $min **integer**
* $max **integer**



### roundFixed

    string Gems_Event_EventCalculations::roundFixed(\numeric $value, integer $decimals)

Rounds the value with a fixed number of decimals, padding
zeros when required.



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $value **numeric**
* $decimals **integer**



### sumInt

    integer Gems_Event_EventCalculations::sumInt(array $tokenAnswers, mixed $fieldNames)

Returns the sum over those $fieldNames values that exist in $tokenAnswers and are integers



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems_Event_EventCalculations](Gems_Event_EventCalculations.md)


#### Arguments
* $tokenAnswers **array** - &lt;p&gt;Array containing the answers&lt;/p&gt;
* $fieldNames **mixed** - &lt;p&gt;An array of those names that should be used or a string that should occur in all names that have to be selected.&lt;/p&gt;


