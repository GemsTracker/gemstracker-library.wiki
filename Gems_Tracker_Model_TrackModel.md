Gems_Tracker_Model_TrackModel
===============

Simple stub for track model, allows extension by projects and adds auto labelling




* Class name: Gems_Tracker_Model_TrackModel
* Namespace: 
* Parent class: MUtil_Model_TableModel





Properties
----------


### $_trackData

    protected array $_trackData = array()

Holds the trackData in array with key trackId, for internal caching use only



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $tracker

    protected \Gems_Tracker $tracker





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Tracker_Model_TrackModel::__construct()

Construct a track model



* Visibility: **public**




### applyFormatting

    \Gems_Tracker_Model_TrackModel Gems_Tracker_Model_TrackModel::applyFormatting(boolean $detailed, boolean $edit)

Sets the labels, format functions, etc.

..

* Visibility: **public**


#### Arguments
* $detailed **boolean** - &lt;p&gt;True when shopwing detailed information&lt;/p&gt;
* $edit **boolean** - &lt;p&gt;When true use edit settings&lt;/p&gt;



### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Model_TrackModel::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### getDefaultFields

    array Gems_Tracker_Model_TrackModel::getDefaultFields()

When this method returns something other than an empty array it will try
to add fields to a newly created track



* Visibility: **public**




### getTranslateAdapter

    \Zend_Translate_Adapter Gems_Tracker_Model_TrackModel::getTranslateAdapter()

Returns a translate adaptor



* Visibility: **protected**




### save

    mixed Gems_Tracker_Model_TrackModel::save(array $newValues, array $filter)





* Visibility: **public**


#### Arguments
* $newValues **array**
* $filter **array**


