Gems_Util_TrackData
===============

Class for general track utility functions




* Class name: Gems_Util_TrackData
* Namespace: 
* Parent class: [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)



Constants
----------


### SEE_CURRENT_ONLY

    const SEE_CURRENT_ONLY = 1





### SEE_EVERYTHING

    const SEE_EVERYTHING = 2





### SEE_ALL_ACCESSIBLE

    const SEE_ALL_ACCESSIBLE = 3





Properties
----------


### $accessMode

    public integer $accessMode = self::SEE_CURRENT_ONLY

Determine what to show when displaying tokens for a respondent.

The default is only those of the current organization.

* Visibility: **public**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $source

    protected \MUtil_Registry_Source $source





* Visibility: **protected**


Methods
-------


### getActiveSurveys

    array Gems_Util_TrackData::getActiveSurveys()

Retrieve an array of key/value pairs for gsu_id_survey and gsu_survey_name
that are active



* Visibility: **public**




### getActiveTracks

    array Gems_Util_TrackData::getActiveTracks(mixed $orgs)

Retrieve an array of key/value pairs for gsu_id_survey and gsu_survey_name
that are active



* Visibility: **public**


#### Arguments
* $orgs **mixed** - &lt;p&gt;Either an array of org ids or an organization id or an sql select where statement&lt;/p&gt;



### getAllRounds

    array Gems_Util_TrackData::getAllRounds()

Returns array (id => name) of all ronds in all tracks, sorted by order



* Visibility: **public**




### getAllSurveys

    array Gems_Util_TrackData::getAllSurveys(boolean $active)

Retrieve an array of key/value pairs for gsu_id_survey and gsu_survey_name



* Visibility: **public**


#### Arguments
* $active **boolean** - &lt;p&gt;Only show active surveys Default: False&lt;/p&gt;



### getAllSurveysAndDescriptions

    array Gems_Util_TrackData::getAllSurveysAndDescriptions()

Retrieve an array of key/value pairs for gsu_id_survey and gsu_survey_name plus gsu_survey_description



* Visibility: **public**




### getAllTracks

    array Gems_Util_TrackData::getAllTracks()

Returns array (id => name) of all tracks, sorted alphabetically



* Visibility: **public**




### getDateUnitsList

    array Gems_Util_TrackData::getDateUnitsList()

Get an array of translated labels for the date units used by this engine



* Visibility: **public**




### getInsertableSurveys

    array Gems_Util_TrackData::getInsertableSurveys()

Retrieve an array of key/value pairs for gsu_id_survey and gsu_survey_name
that are active and are insertable



* Visibility: **public**




### getRespondentTokenFilter

    mixed Gems_Util_TrackData::getRespondentTokenFilter(\type $respId, \type $orgId)





* Visibility: **public**


#### Arguments
* $respId **type**
* $orgId **type**



### getRoundsFor

    array Gems_Util_TrackData::getRoundsFor(integer $trackId)

Returns array (id => name) of all ronds in a track, sorted by order



* Visibility: **public**


#### Arguments
* $trackId **integer**



### getSteppedTracks

    array Gems_Util_TrackData::getSteppedTracks()

Returns array (id => name) of all 'T' tracks, sorted alphabetically



* Visibility: **public**




### getSurveyRounds

    array Gems_Util_TrackData::getSurveyRounds(integer $surveyId)

Get the Rounds that use this survey



* Visibility: **public**


#### Arguments
* $surveyId **integer**



### getSurveysByCode

    array Gems_Util_TrackData::getSurveysByCode(string $code)

Get all the surveys for a certain code



* Visibility: **public**


#### Arguments
* $code **string**



### getSurveysFor

    array Gems_Util_TrackData::getSurveysFor(integer $organizationId)

Get all the surveys for a certain organization id



* Visibility: **public**


#### Arguments
* $organizationId **integer**



### getSurveysWithoutExportCode

    array Gems_Util_TrackData::getSurveysWithoutExportCode()

Get surveys that do not have export codes



* Visibility: **public**




### getTrackDateFields

    array Gems_Util_TrackData::getTrackDateFields(integer $trackId)

Returns array (id => name) of the track date fields for this track, sorted by order



* Visibility: **public**


#### Arguments
* $trackId **integer**



### getTracksBySurvey

    array Gems_Util_TrackData::getTracksBySurvey(integer $surveyId)

Get all the tracks for a certain survey



* Visibility: **public**


#### Arguments
* $surveyId **integer**



### getTracksDateFields

    array Gems_Util_TrackData::getTracksDateFields()

Returns array (id => name) of all track date fields, sorted alphabetically



* Visibility: **public**




### getTrackTitle

    string Gems_Util_TrackData::getTrackTitle(integer $trackId)

Returns title of the track.



* Visibility: **public**


#### Arguments
* $trackId **integer**



### __get

    \MUtil_Lazy_Call Gems\Util\UtilAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $name **string**



### _getObjectsAllCached

    array Gems\Util\UtilAbstract::_getObjectsAllCached(string $cacheId, object $object, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache into objects



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $object **object** - &lt;p&gt;The object to put the data in&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectAllCached

    array Gems\Util\UtilAbstract::_getSelectAllCached(string $cacheId, mixed $sql, array $binds, mixed $tags)

Utility function for loading a complete query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;



### _getSelectPairsCached

    array Gems\Util\UtilAbstract::_getSelectPairsCached(string $cacheId, mixed $sql, array $binds, mixed $tags, string $sort)

Utility function for loading a query paired from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;atring or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectPairsProcessedCached

    array Gems\Util\UtilAbstract::_getSelectPairsProcessedCached(string $cacheId, mixed $sql, callable $function, array $binds, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $binds **array** - &lt;p&gt;sql paramters&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _getSelectProcessedCached

    array Gems\Util\UtilAbstract::_getSelectProcessedCached(string $cacheId, mixed $sql, callable $function, string $keyField, mixed $tags, string $sort)

Utility function for loading a query from cache



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string** - &lt;p&gt;The class is prepended to this id&lt;/p&gt;
* $sql **mixed** - &lt;p&gt;string or \Zend_Db_Select&lt;/p&gt;
* $function **callable** - &lt;p&gt;The function called with each row to form the result&lt;/p&gt;
* $keyField **string** - &lt;p&gt;The field containing the key for each row&lt;/p&gt;
* $tags **mixed** - &lt;p&gt;string or array of strings&lt;/p&gt;
* $sort **string** - &lt;p&gt;Optional function to sort on, only known functions will do&lt;/p&gt;



### _sortResult

    mixed Gems\Util\UtilAbstract::_sortResult(array $result, \Gems\Util\strng $sort)

Sort the array using the specified sort function



* Visibility: **protected**
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $result **array**
* $sort **Gems\Util\strng**



### cleanupForCacheId

    string Gems\Util\UtilAbstract::cleanupForCacheId(string $cacheId)

Cleans up everything to a save cacheId



* Visibility: **public**
* This method is **static**.
* This method is defined by [Gems\Util\UtilAbstract](Gems-Util-UtilAbstract.md)


#### Arguments
* $cacheId **string**


