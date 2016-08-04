Gems_Model
===============

Central storage / access point for working with gems models.

As these classes may need setting of values this subclass implements the
checkRegistryRequestsAnswers() easy access to resources.


* Class name: Gems_Model
* Namespace: 
* Parent class: [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)



Constants
----------


### ID_TYPE

    const ID_TYPE = 'id_type'





### APPOINTMENT_ID

    const APPOINTMENT_ID = 'aid'





### FIELD_ID

    const FIELD_ID = 'fid'





### LOG_ITEM_ID

    const LOG_ITEM_ID = 'li'





### RESPONDENT_TRACK

    const RESPONDENT_TRACK = 'rt'





### ROUND_ID

    const ROUND_ID = 'rid'





### SURVEY_ID

    const SURVEY_ID = 'si'





### TRACK_ID

    const TRACK_ID = 'tr'





Properties
----------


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


### $respondentLoginIdField

    public string $respondentLoginIdField = 'gr2o_patient_nr'

Field name in respondent model containing the login id.



* Visibility: **public**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $userIdLen

    protected integer $userIdLen = 8

The length of a user id.



* Visibility: **protected**


### $util

    protected \Gems_Util $util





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


### addUserLogin

    mixed Gems_Model::addUserLogin(\Gems_Model_JoinModel $model, string $loginField, string $organizationField)

Link the model to the user_logins table.



* Visibility: **protected**


#### Arguments
* $model **[Gems_Model_JoinModel](Gems_Model_JoinModel.md)**
* $loginField **string** - &lt;p&gt;Field that links to login name field.&lt;/p&gt;
* $organizationField **string** - &lt;p&gt;Field that links to the organization field.&lt;/p&gt;



### addUserPassword

    mixed Gems_Model::addUserPassword(\Gems_Model_JoinModel $model)

Link the model to the user_passwords table.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $model **[Gems_Model_JoinModel](Gems_Model_JoinModel.md)**



### createAppointmentModel

    \Gems_Model_AppointmentModel Gems_Model::createAppointmentModel()

Load project specific application model or general Gems model otherwise



* Visibility: **public**




### createGemsUserId

    integer Gems_Model::createGemsUserId(mixed $value, boolean $isNew, string $name, array $context)

Create a Gems project wide unique user id



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### createLogModel

    \Gems\Model\LogModel Gems_Model::createLogModel()

Load project specific model or general Gems model otherwise



* Visibility: **public**




### createRespondentModel

    \Gems_Model_RespondentModel Gems_Model::createRespondentModel()

Load project specific model or general Gems model otherwise



* Visibility: **public**




### getCommLogModel

    \Gems\Model\CommLogModel Gems_Model::getCommLogModel(boolean $detailed)

Load the comm log model



* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;True when the current action is not in $summarizedActions.&lt;/p&gt;



### getCommtemplateModel

    \Gems_Model_CommtemplateModel Gems_Model::getCommtemplateModel()

Load the commtemplate model



* Visibility: **public**




### getOpenRosaFormModel

    \OpenRosa_Model_OpenRosaFormModel Gems_Model::getOpenRosaFormModel()

Returns the OpenRosaFormModel

It is special since it can show how many responses each table has

* Visibility: **public**




### getOrganizationModel

    \Gems_Model_OrganizationModel Gems_Model::getOrganizationModel(array|mixed $styles)

Load the organization model



* Visibility: **public**


#### Arguments
* $styles **array|mixed**



### getRespondentModel

    \Gems_Model_RespondentModel Gems_Model::getRespondentModel($detailed)

Load project specific respondent model or general Gems model otherwise



* Visibility: **public**


#### Arguments
* $detailed **mixed**



### getRespondentRelationModel

    \Gems_Model_RespondentRelationModel Gems_Model::getRespondentRelationModel()

Get the respondent relation model



* Visibility: **public**




### getStaffModel

    \Gems_Model_StaffModel Gems_Model::getStaffModel(boolean $addLogin)

Load the staffmodel



* Visibility: **public**


#### Arguments
* $addLogin **boolean** - &lt;p&gt;Add the login tables to the model&lt;/p&gt;



### setAsGemsUserId

    mixed Gems_Model::setAsGemsUserId(\MUtil_Model_DatabaseModelAbstract $model, string $idField)

Set a field in this model as a gems unique user id



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_DatabaseModelAbstract**
* $idField **string** - &lt;p&gt;Field that uses global id.&lt;/p&gt;



### setChangeFieldsByPrefix

    mixed Gems_Model::setChangeFieldsByPrefix(\MUtil_Model_DatabaseModelAbstract $model, string $prefix, integer $userid)

Function that automatically fills changed, changed_by, created and created_by fields with a certain prefix.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $model **MUtil_Model_DatabaseModelAbstract**
* $prefix **string** - &lt;p&gt;Three letter code&lt;/p&gt;
* $userid **integer** - &lt;p&gt;Gems user id&lt;/p&gt;



### afterRegistry

    void Gems_Loader_TargetLoaderAbstract::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**
* This method is defined by [Gems_Loader_TargetLoaderAbstract](Gems_Loader_TargetLoaderAbstract.md)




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




### __construct

    mixed Gems_Loader_LoaderAbstract::__construct(mixed $container, array $dirs)





* Visibility: **public**
* This method is defined by [Gems_Loader_LoaderAbstract](Gems_Loader_LoaderAbstract.md)


#### Arguments
* $container **mixed** - &lt;p&gt;A container acting as source for \MUtil_Registry_Source&lt;/p&gt;
* $dirs **array** - &lt;p&gt;The directories where to look for requested classes&lt;/p&gt;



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


