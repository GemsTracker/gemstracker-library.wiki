Gems\Agenda\AppointmentSelect
===============






* Class name: AppointmentSelect
* Namespace: Gems\Agenda
* Parent class: MUtil_Registry_TargetAbstract





Properties
----------


### $_select

    protected \Zend_Db_Select $_select





* Visibility: **protected**


### $agenda

    protected \Gems_Agenda $agenda





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $fields

    protected string $fields = "*"

The fields returned by the query



* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Agenda\AppointmentSelect::__construct(string|array $fields)





* Visibility: **public**


#### Arguments
* $fields **string|array** - &lt;p&gt;Optional select fieldlist&lt;/p&gt;



### afterRegistry

    void Gems\Agenda\AppointmentSelect::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### fetchAll

    array Gems\Agenda\AppointmentSelect::fetchAll()





* Visibility: **public**




### fetchOne

    mixed Gems\Agenda\AppointmentSelect::fetchOne()





* Visibility: **public**




### fetchRow

    array Gems\Agenda\AppointmentSelect::fetchRow()





* Visibility: **public**




### forFilter

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::forFilter(\Gems\Agenda\AppointmentFilterInterface $filter)

For a certain appointment filter

Add's the filter sql where and remembers the filter

* Visibility: **public**


#### Arguments
* $filter **[Gems\Agenda\AppointmentFilterInterface](Gems-Agenda-AppointmentFilterInterface.md)**



### forFilterId

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::forFilterId(integer $filterId)

For a certain appointment filter



* Visibility: **public**


#### Arguments
* $filterId **integer**



### forPeriod

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::forPeriod(\MUtil_Date $from, \MUtil_Date $until, boolean $sortAsc)





* Visibility: **public**


#### Arguments
* $from **MUtil_Date** - &lt;p&gt;Optional date after which the appointment must occur&lt;/p&gt;
* $until **MUtil_Date** - &lt;p&gt;Optional date before which the appointment must occur&lt;/p&gt;
* $sortAsc **boolean** - &lt;p&gt;Retrieve first or last appointment first&lt;/p&gt;



### forRespondent

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::forRespondent(integer $respondentId, integer $organizationId)

For a certain respondent / organization



* Visibility: **public**


#### Arguments
* $respondentId **integer**
* $organizationId **integer**



### fromDate

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::fromDate(mixed $from, string $oper)





* Visibility: **public**


#### Arguments
* $from **mixed** - &lt;p&gt;Optional date or appointment after which the appointment must occur&lt;/p&gt;
* $oper **string** - &lt;p&gt;Comparison operator for the from date: &lt;= &lt; = &gt; &gt;=&lt;/p&gt;



### getSelect

    \Zend_Db_Select Gems\Agenda\AppointmentSelect::getSelect()

Get the constructed select statement



* Visibility: **public**




### onlyActive

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::onlyActive()

Select only active agenda items



* Visibility: **public**




### order

    \Gems\Agenda\AppointmentSelect Gems\Agenda\AppointmentSelect::order(mixed $spec)





* Visibility: **public**


#### Arguments
* $spec **mixed** - &lt;p&gt;The column(s) and direction to order by.&lt;/p&gt;



### uniqueForTrackId

    mixed Gems\Agenda\AppointmentSelect::uniqueForTrackId(integer $trackId, integer $respTrackId, array $previousAppIds)

Add a filter for the appointment id's currently used in tracks with this track id



* Visibility: **public**


#### Arguments
* $trackId **integer** - &lt;p&gt;The current trrack id&lt;/p&gt;
* $respTrackId **integer** - &lt;p&gt;The current respondent track id or null for new tracks&lt;/p&gt;
* $previousAppIds **array** - &lt;p&gt;array of gap_id_appointment&lt;/p&gt;



### uniqueInTrackInstance

    mixed Gems\Agenda\AppointmentSelect::uniqueInTrackInstance(array $previousAppIds)

Add a filter for the appointment id's currently used in this track



* Visibility: **public**


#### Arguments
* $previousAppIds **array** - &lt;p&gt;array of gap_id_appointment&lt;/p&gt;


