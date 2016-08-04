Gems_Util_Translated
===============

Provides translated strings for default options like gender and takes care of date/time formatting




* Class name: Gems_Util_Translated
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $phpDateFormatString

    protected string $phpDateFormatString = 'd-m-Y'

Format string usaed by this project date time output to site users



* Visibility: **protected**


### $dateFormatString

    public string $dateFormatString = 'yyyy-MM-dd'

Date format string usaed by this project



* Visibility: **public**


### $dateTimeFormatString

    public string $dateTimeFormatString = 'yyyy-MM-dd HH:mm:ss'

DateTime format string usaed by this project



* Visibility: **public**


### $emptyDropdownArray

    public array $emptyDropdownArray

Array representing an empty choice



* Visibility: **public**
* This property is **static**.


Methods
-------


### __get

    Callable Gems_Util_Translated::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**


#### Arguments
* $name **string**



### afterRegistry

    void Gems_Util_Translated::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### formatDate

    string|\MUtil_Html_HtmlElement Gems_Util_Translated::formatDate(\MUtil_Date $dateValue)

Get a readable version of date / time object with nearby days translated in text



* Visibility: **public**


#### Arguments
* $dateValue **MUtil_Date**



### formatDateForever

    string|\MUtil_Html_HtmlElement Gems_Util_Translated::formatDateForever(\MUtil_Date $dateValue)

Get a readable version of date / time object with nearby days translated in text
or 'forever' when null



* Visibility: **public**


#### Arguments
* $dateValue **MUtil_Date**



### formatDateNa

    string|\MUtil_Html_HtmlElement Gems_Util_Translated::formatDateNa(\MUtil_Date $dateValue)

Get a readable version of date / time object with nearby days translated in text
or 'n/a' when null



* Visibility: **public**


#### Arguments
* $dateValue **MUtil_Date**



### formatDateNever

    string|\MUtil_Html_HtmlElement Gems_Util_Translated::formatDateNever(\MUtil_Date $dateValue)

Get a readable version of date / time object with nearby days translated in text
or 'never' when null



* Visibility: **public**


#### Arguments
* $dateValue **MUtil_Date**



### formatDateUnknown

    string|\MUtil_Html_HtmlElement Gems_Util_Translated::formatDateUnknown(\MUtil_Date $dateValue)

Get a readable version of date / time object with nearby days translated in text
or 'unknown' when null



* Visibility: **public**


#### Arguments
* $dateValue **MUtil_Date**



### formatDateTime

    string Gems_Util_Translated::formatDateTime(\MUtil_Date $dateTimeValue)

Get a readable version of date / time object with nearby days translated in text



* Visibility: **public**


#### Arguments
* $dateTimeValue **MUtil_Date**



### formatTime

    string Gems_Util_Translated::formatTime(integer $dateTimeValue)

Returns the time in seconds as a display string



* Visibility: **public**


#### Arguments
* $dateTimeValue **integer**



### formatTimeUnknown

    string Gems_Util_Translated::formatTimeUnknown(integer $dateTimeValue)

Returns the time in seconds as a display string or unknown when null



* Visibility: **public**


#### Arguments
* $dateTimeValue **integer**



### getBulkMailProcessOptions

    array Gems_Util_Translated::getBulkMailProcessOptions()

The options for bulk mail token processing.



* Visibility: **public**




### getDateCalculationOptions

    array Gems_Util_Translated::getDateCalculationOptions()

The date calculation versus manual set



* Visibility: **public**




### getEmptyDropdownArray

    array Gems_Util_Translated::getEmptyDropdownArray()

Get a translated empty value for usage in dropdowns

On instantiation of the class via \Gems_Loader this variable will be populated
in checkRegistryRequestsAnswers

* Visibility: **public**




### getGenders

    array Gems_Util_Translated::getGenders(string $locale)

Returns the functional description of a gender for use in e.g. interface elements



* Visibility: **public**


#### Arguments
* $locale **string**



### getGenderGreeting

    array Gems_Util_Translated::getGenderGreeting(string $locale)

Returns the gender for use as part of a sentence, e.g. Dear Mr/Mrs

In practice: starts lowercase

* Visibility: **public**


#### Arguments
* $locale **string**



### getGenderHello

    array Gems_Util_Translated::getGenderHello(string $locale)

Returns the gender for use in stand-alone name display

In practice: starts uppercase

* Visibility: **public**


#### Arguments
* $locale **string**



### getPeriodUnits

    array Gems_Util_Translated::getPeriodUnits()

Get an array of translated labels for the date period units



* Visibility: **public**




### getYesNo

    array Gems_Util_Translated::getYesNo()

Yes / no values array



* Visibility: **public**



