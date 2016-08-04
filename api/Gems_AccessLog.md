Gems_AccessLog
===============

Logging class to log access to certaint controller/actions




* Class name: Gems_AccessLog
* Namespace: 





Properties
----------


### $_log

    private \Gems_AccessLog $_log





* Visibility: **private**
* This property is **static**.


### $_actions

    private \Gems_Util_AccessLogActions $_actions = false





* Visibility: **private**


### $_cache

    private \Zend_Cache_Core $_cache





* Visibility: **private**


### $_cacheId

    private string $_cacheId





* Visibility: **private**


### $_db

    private \Zend_Db_Adapter_Abstract $_db





* Visibility: **private**


### $_loader

    private \Gems_Loader $_loader





* Visibility: **private**


### $_messenger

    private \Zend_Controller_Action_Helper_FlashMessenger $_messenger





* Visibility: **private**


### $_organizationIdFields

    private array $_organizationIdFields = array('gr2o_id_organization', 'gr2t_id_organization', 'gap_id_organization', 'gto_id_organization', 'gor_id_organization', 'gla_organization', 'grco_organization')

Data fields that contain a organization id



* Visibility: **private**


### $_respondentId

    private integer $_respondentId

Cache for respondent id



* Visibility: **private**


### $_respondentIdFields

    private array $_respondentIdFields = array('grs_id_user', 'gr2o_id_user', 'gr2t_id_user', 'gap_id_user', 'gto_id_respondent', 'grr_id_respondent', 'gla_respondent_id', 'grco_id_to')

Data fields that contain a respondent id



* Visibility: **private**


### $_sessionStore

    private \Zend_Session_Namespace $_sessionStore





* Visibility: **private**


Methods
-------


### __call

    \Gems_AccessLog Gems_AccessLog::__call(string $name, array $arguments)

Convenience calls to the log method:

When you try to call 'log' + anything it will be interpreted as a call to the log
method where the part following log is the action and the first argument is the
respondentId. When you want to utilize the full power of the logging system, use
the log method directly.

* Visibility: **public**


#### Arguments
* $name **string**
* $arguments **array**



### __construct

    mixed Gems_AccessLog::__construct(\Zend_Cache_Core $cache, \Zend_Db_Adapter_Abstract $db, \Gems_Loader $loader)





* Visibility: **public**


#### Arguments
* $cache **Zend_Cache_Core**
* $db **Zend_Db_Adapter_Abstract**
* $loader **[Gems_Loader](Gems_Loader.md)**



### _getActionsCache

    mixed Gems_AccessLog::_getActionsCache()

Load the actions into memory from the cache



* Visibility: **private**




### _getActionsDb

    mixed Gems_AccessLog::_getActionsDb()

Load the actions into memory from the database (and cache them)



* Visibility: **private**




### _logEntry

    boolean Gems_AccessLog::_logEntry(\Zend_Controller_Request_Abstract $request, string $actionId, boolean $changed, mixed $message, mixed $data, integer $respondentId)





* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $actionId **string**
* $changed **boolean**
* $message **mixed**
* $data **mixed**
* $respondentId **integer**



### _storeLogEntry

    boolean Gems_AccessLog::_storeLogEntry(\Zend_Controller_Request_Abstract $request, array $row, boolean $force)

Stores the current log entry



* Visibility: **private**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $row **array**
* $force **boolean** - &lt;p&gt;Should we force the logentry to be inserted or should we try to skip duplicates?&lt;/p&gt;



### _toCleanArray

    mixed Gems_AccessLog::_toCleanArray(array $data)

Remove password and pwd contents and clean up message status data and single item arrays



* Visibility: **private**


#### Arguments
* $data **array**



### _toJson

    string Gems_AccessLog::_toJson(mixed $data)

Converts data types for storage



* Visibility: **private**


#### Arguments
* $data **mixed**



### _warn

    mixed Gems_AccessLog::_warn()

Send a warning, if not already done



* Visibility: **private**




### getAction

    array Gems_AccessLog::getAction(string $action)





* Visibility: **protected**


#### Arguments
* $action **string**



### getLog

    \Gems_AccessLog Gems_AccessLog::getLog()

Return an instance of the \Gems_AccesLog class



* Visibility: **public**
* This method is **static**.




### getMessages

    array Gems_AccessLog::getMessages()

The curent flash messenger messages



* Visibility: **protected**




### log

    \Gems_AccessLog Gems_AccessLog::log(string $action, \Zend_Controller_Request_Abstract $request, string $message, \<type> $respondentId, boolean $force)

Logs the action for the current user with optional message and respondent id



* Visibility: **public**


#### Arguments
* $action **string**
* $request **Zend_Controller_Request_Abstract**
* $message **string** - &lt;p&gt;An optional message to log with the action&lt;/p&gt;
* $respondentId **&lt;type&gt;**
* $force **boolean** - &lt;p&gt;Should we force the logentry to be inserted or should we try to skip duplicates? Default = false&lt;/p&gt;



### logChange

    boolean Gems_AccessLog::logChange(\Zend_Controller_Request_Abstract $request, mixed $message, mixed $data, integer $respondentId)

Logs the action for the current user with optional message and respondent id



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $message **mixed**
* $data **mixed**
* $respondentId **integer**



### logEntry

    boolean Gems_AccessLog::logEntry(\Zend_Controller_Request_Abstract $request, string $actionId, boolean $changed, mixed $message, mixed $data, integer $respondentId)





* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $actionId **string**
* $changed **boolean**
* $message **mixed**
* $data **mixed**
* $respondentId **integer**



### logRequest

    boolean Gems_AccessLog::logRequest(\Zend_Controller_Request_Abstract $request, mixed $message, mixed $data, integer $respondentId)

Logs the action for the current user with optional message and respondent id



* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**
* $message **mixed**
* $data **mixed**
* $respondentId **integer**


