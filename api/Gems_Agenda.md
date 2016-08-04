Gems_Agenda
===============

TargetLoaderAbstract is used for classes that chain from \Gems_Loader but are
also a target themselves.

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_Agenda
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)





Properties
----------


### $_appointments

    private array $_appointments = array()





* Visibility: **private**


### $_filters

    private array $_filters = array()





* Visibility: **private**


### $appointmentDisplayFormat

    public string $appointmentDisplayFormat = 'dd-MM-yyyy HH:mm'





* Visibility: **public**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $cascade

    protected string $cascade = null

Allows sub classes of \Gems_Loader_LoaderAbstract to specify the subdirectory where to look for.



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


### $_dirs

    protected array $_dirs

The prefix/path location to look for classes.

The standard value is
- <Project_name> => application/classes
- Gems => library/Gems/classes

But an alternative could be:
- Demopulse => application/classes
- Pulse => application/classes
- Gems => library/Gems/classes

* Visibility: **protected**


### $_loader

    protected \MUtil_Loader_PluginLoader $_loader





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



### _

    string Gems_Agenda::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _getAppointmentSelect

    \Zend_Db_Select Gems_Agenda::_getAppointmentSelect()

Get the select statement for appointments in getAppointments()

Allows for overruling on project level

* Visibility: **protected**




### afterRegistry

    void Gems_Loader_TargetLoaderAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### createAgendaClass

    object Gems_Agenda::createAgendaClass(string $className, mixed $param1, mixed $param2)

Dynamically load and create a [Gems|Project]_Agenda_ class



* Visibility: **public**


#### Arguments
* $className **string**
* $param1 **mixed**
* $param2 **mixed**



### createAppointmentSelect

    \Gems\Agenda\AppointmentSelect Gems_Agenda::createAppointmentSelect(string|array $fields)

Create agenda select



* Visibility: **public**


#### Arguments
* $fields **string|array** - &lt;p&gt;The appointment fields to select&lt;/p&gt;



### getActiveAppointments

    integer Gems_Agenda::getActiveAppointments(integer $respondentId, integer $organizationId, string $patientNr, string $where)

Find the first appointment matching this query



* Visibility: **public**


#### Arguments
* $respondentId **integer** - &lt;p&gt;When null $patientNr is required&lt;/p&gt;
* $organizationId **integer**
* $patientNr **string** - &lt;p&gt;Optional for when $respondentId is null&lt;/p&gt;
* $where **string** - &lt;p&gt;Optional extra where statement&lt;/p&gt;



### getActivities

    array Gems_Agenda::getActivities(integer $organizationId)





* Visibility: **public**


#### Arguments
* $organizationId **integer** - &lt;p&gt;Optional&lt;/p&gt;



### getAppointmentDisplay

    string Gems_Agenda::getAppointmentDisplay(array $row)

Overrule this function to adapt the display of the agenda items for each project



* Visibility: **public**


#### Arguments
* $row **array** - &lt;p&gt;Row containing result select&lt;/p&gt;



### getAppointment

    \Gems_Agenda_Appointment Gems_Agenda::getAppointment(mixed $appointmentData)

Get an appointment object



* Visibility: **public**


#### Arguments
* $appointmentData **mixed** - &lt;p&gt;Appointment id or array containing appintment data&lt;/p&gt;



### getAppointments

    array Gems_Agenda::getAppointments(integer $respondentId, integer $organizationId, string $patientNr, string $where)

Get all appointments for a respondent



* Visibility: **public**


#### Arguments
* $respondentId **integer** - &lt;p&gt;When null $patientNr is required&lt;/p&gt;
* $organizationId **integer**
* $patientNr **string** - &lt;p&gt;Optional for when $respondentId is null&lt;/p&gt;
* $where **string** - &lt;p&gt;Optional extra where statement&lt;/p&gt;



### getFilterList

    array Gems_Agenda::getFilterList()

Load the list of assignable filters



* Visibility: **public**




### getFieldLabels

    array Gems_Agenda::getFieldLabels()

Get the field names in appontments with their labels as the value



* Visibility: **public**




### getFieldData

    array Gems_Agenda::getFieldData()

Get a structured nested array contain information on all the appointment



* Visibility: **protected**




### getFilter

    \Gems\Agenda\AppointmentFilterInterface Gems_Agenda::getFilter($filterId)

Get a filter from the database



* Visibility: **public**


#### Arguments
* $filterId **mixed** - &lt;p&gt;Id of a single filter&lt;/p&gt;



### getFilters

    array Gems_Agenda::getFilters($sql)

Get the filters from the database



* Visibility: **public**


#### Arguments
* $sql **mixed** - &lt;p&gt;SQL statement&lt;/p&gt;



### getHealthcareStaff

    array Gems_Agenda::getHealthcareStaff(integer $organizationId)





* Visibility: **public**


#### Arguments
* $organizationId **integer** - &lt;p&gt;Optional&lt;/p&gt;



### getLocations

    array Gems_Agenda::getLocations(integer $orgId)

Returns an array with identical key => value pairs containing care provision locations.



* Visibility: **public**


#### Arguments
* $orgId **integer** - &lt;p&gt;Optional to slect for single organization&lt;/p&gt;



### getProcedures

    array Gems_Agenda::getProcedures(integer $organizationId)





* Visibility: **public**


#### Arguments
* $organizationId **integer** - &lt;p&gt;Optional&lt;/p&gt;



### getStatusCodes

    array Gems_Agenda::getStatusCodes()

Get the status codes for all active agenda items



* Visibility: **public**




### getStatusCodesActive

    array Gems_Agenda::getStatusCodesActive()

Get the status codes for active agenda items



* Visibility: **public**




### getStatusCodesInactive

    array Gems_Agenda::getStatusCodesInactive()

Get the status codes for inactive agenda items



* Visibility: **public**




### getStatusKeysActive

    array Gems_Agenda::getStatusKeysActive()

Get the status keys for active agenda items



* Visibility: **public**




### getStatusKeysActiveDbQuoted

    \Zend_Db_Expr Gems_Agenda::getStatusKeysActiveDbQuoted()

Get the status keys for active agenda items as a quoted db query string for use in "x IN (?)"



* Visibility: **public**




### getStatusKeysInactive

    array Gems_Agenda::getStatusKeysInactive()

Get the status keys for inactive agenda items



* Visibility: **public**




### getStatusKeysInactiveDbQuoted

    \Zend_Db_Expr Gems_Agenda::getStatusKeysInactiveDbQuoted()

Get the status keys for active agenda items as a quoted db query string for use in "x IN (?)"



* Visibility: **public**




### getTypeCodes

    array Gems_Agenda::getTypeCodes()

Get the type codes for agenda items



* Visibility: **public**




### initTranslateable

    mixed Gems_Agenda::initTranslateable()

Function that checks the setup of this class/traight

This function is not needed if the variables have been defined correctly in the
source for this object and theose variables have been applied.

return @void

* Visibility: **protected**




### isStatusActive

    boolean Gems_Agenda::isStatusActive(string $code)

Returns true when the status code is active



* Visibility: **public**


#### Arguments
* $code **string**



### loadDefaultFilters

    array Gems_Agenda::loadDefaultFilters()

Load the filters from cache or elsewhere



* Visibility: **protected**




### matchActivity

    integer Gems_Agenda::matchActivity(string $name, integer $organizationId, boolean $create)

Find an activity code for the name and organization.



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The name to match against&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create a match when it does not exist&lt;/p&gt;



### matchFilters

    array Gems_Agenda::matchFilters(\Gems_Agenda_Appointment $appointment)





* Visibility: **public**


#### Arguments
* $appointment **[Gems_Agenda_Appointment](Gems_Agenda_Appointment.md)**



### matchHealthcareStaff

    integer Gems_Agenda::matchHealthcareStaff(string $name, integer $organizationId, boolean $create)

Find a healt care provider for the name and organization.



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The name to match against&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create a match when it does not exist&lt;/p&gt;



### matchLocation

    array Gems_Agenda::matchLocation(string $name, integer $organizationId, boolean $create)

Find a location for the name and organization.



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The name to match against&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create a match when it does not exist&lt;/p&gt;



### matchProcedure

    integer Gems_Agenda::matchProcedure(string $name, integer $organizationId, boolean $create)

Find a procedure code for the name and organization.



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The name to match against&lt;/p&gt;
* $organizationId **integer** - &lt;p&gt;Organization id&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create a match when it does not exist&lt;/p&gt;



### newFilterObject

    object Gems_Agenda::newFilterObject(string $className)

Creates a new filter class object



* Visibility: **public**


#### Arguments
* $className **string** - &lt;p&gt;The part after *_Agenda&lt;em&gt;Filter&lt;/em&gt;&lt;/p&gt;



### newFilterModel

    \Gems\Agenda\AppointmentFilterModel Gems_Agenda::newFilterModel()





* Visibility: **public**




### plural

    string Gems_Agenda::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### answerRegistryRequest

    boolean Gems_Loader_TargetLoaderAbstract::answerRegistryRequest(string $name, mixed $resource)

Allows the loader to set resources.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;Name of resource to set&lt;/p&gt;
* $resource **mixed** - &lt;p&gt;The resource.&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Loader_TargetLoaderAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### filterRequestNames

    boolean Gems_Loader_TargetLoaderAbstract::filterRequestNames(string $name)

Filters the names that should not be requested.

Can be overriden.

* Visibility: **protected**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)


#### Arguments
* $name **string**



### getRegistryRequests

    array Gems_Loader_TargetLoaderAbstract::getRegistryRequests()

Allows the loader to know the resources to set.

Returns those object variables defined by the subclass but not at the level of this definition.

Can be overruled.

* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




### __get

    mixed Gems_Loader_LoaderAbstract::__get($name)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **mixed**



### _cascadedDirs

    array Gems_Loader_LoaderAbstract::_cascadedDirs(array $dirs, string $cascade, boolean $fullClassnameFallback)

Add a subdirectory / sub name to a list of class load paths



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $dirs **array** - &lt;p&gt;prefix =&gt; path&lt;/p&gt;
* $cascade **string** - &lt;p&gt;The sub directories to cascade to&lt;/p&gt;
* $fullClassnameFallback **boolean** - &lt;p&gt;Allows full class name specification instead of just plugin name part&lt;/p&gt;



### _getClass

    mixed Gems_Loader_LoaderAbstract::_getClass(string $name, string $className, array $arguments)

Returns $this->$name, creating the item if it does not yet exist.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The $name of the variable to store this object in.&lt;/p&gt;
* $className **string** - &lt;p&gt;Class name or null if the same as $name, prepending $this-&gt;_dirs.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### _loadClass

    mixed Gems_Loader_LoaderAbstract::_loadClass(string $name, boolean $create, array $arguments)

Create or loads the class. When only loading, this function returns a StaticCall object that
can be invoked lazely.



* Visibility: **protected**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $name **string** - &lt;p&gt;The class name, minus the part in $this-&gt;_dirs.&lt;/p&gt;
* $create **boolean** - &lt;p&gt;Create the object, or only when an \MUtil_Registry_TargetInterface instance.&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Class initialization arguments.&lt;/p&gt;



### addPrefixPath

    \Gems_Loader_LoaderAbstract Gems_Loader_LoaderAbstract::addPrefixPath(string $prefix, $path, boolean $prepend)

Add prefixed paths to the registry of paths



* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $prefix **string**
* $path **mixed**
* $prepend **boolean** - &lt;p&gt;Put path at the beginning of the stack (has no effect when prefix / dir already set)&lt;/p&gt;


