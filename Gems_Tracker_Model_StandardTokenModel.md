Gems_Tracker_Model_StandardTokenModel
===============

The StandardTokenModel is the model used to display tokens
in e.g. browse tables. It can also be used to edit standard
tokens, though track engines may supply different models for
editing, as the SingleSurveyTokeModel does.

The standard token model combines all possible information
about the token from the tables:
- gems__groups
- gems__organizations
- gems__reception_codes
- gems__respondent2org
- gems__respondent2track
- gems__respondents
- gems__staff (on created by)
- gems__surveys
- gems__tracks

The \MUtil_Registry_TargetInterface is implemented so that
these models can take care of their own formatting.


* Class name: Gems_Tracker_Model_StandardTokenModel
* Namespace: 
* Parent class: [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)





Properties
----------


### $saveRespondentTracks

    protected boolean $saveRespondentTracks = false





* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


### $translateAdapter

    protected \Zend_Translate_Adapter $translateAdapter





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Model_JoinModel::__construct(string $name, string $startTable, string $fieldPrefix, mixed $saveable)

Create a model that joins two or more tables



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $name **string** - &lt;p&gt;A name for the model&lt;/p&gt;
* $startTable **string** - &lt;p&gt;The base table for the model&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### _checkForMailSent

    boolean Gems_Tracker_Model_StandardTokenModel::_checkForMailSent(boolean $isNew, array $context)

Function to check whether the mail_sent should be reset



* Visibility: **private**


#### Arguments
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $context **array** - &lt;p&gt;The values being saved&lt;/p&gt;



### addEditTracking

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Model_StandardTokenModel::addEditTracking()

Add tracking off manual date changes by the user



* Visibility: **public**




### afterRegistry

    void Gems_Model_JoinModel::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.

This function is no needed if the classes are setup correctly

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




### applyFormatting

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Model_StandardTokenModel::applyFormatting()

Sets the labels, format functions, etc.

..

* Visibility: **public**




### applyInsertionFormatting

    \Gems_Tracker_Model_StandardTokenModel Gems_Tracker_Model_StandardTokenModel::applyInsertionFormatting()

Sets the labels, format functions, etc.

..

* Visibility: **public**




### checkRegistryRequestsAnswers

    boolean Gems_Model_HiddenOrganizationModel::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### saveCheckedMailDate

    boolean Gems_Tracker_Model_StandardTokenModel::saveCheckedMailDate(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that can transform the saved item.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### saveCheckedMailNum

    boolean Gems_Tracker_Model_StandardTokenModel::saveCheckedMailNum(mixed $value, boolean $isNew, string $name, array $context)

A ModelAbstract->setOnSave() function that can transform the saved item.



* Visibility: **public**


#### Arguments
* $value **mixed** - &lt;p&gt;The value being saved&lt;/p&gt;
* $isNew **boolean** - &lt;p&gt;True when a new item is being saved&lt;/p&gt;
* $name **string** - &lt;p&gt;The name of the current field&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### useRespondentTrackAsKey

    mixed Gems_Tracker_Model_StandardTokenModel::useRespondentTrackAsKey()





* Visibility: **public**




### useTokenAsKey

    mixed Gems_Tracker_Model_StandardTokenModel::useTokenAsKey()





* Visibility: **public**




### applyParameters

    array Gems_Model_HiddenOrganizationModel::applyParameters(array $parameters, boolean $includeNumericFilters)

Stores the fields that can be used for sorting or filtering in the
sort / filter objects attached to this model.



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)


#### Arguments
* $parameters **array**
* $includeNumericFilters **boolean** - &lt;p&gt;When true numeric filter keys (0, 1, 2...) are added to the filter as well&lt;/p&gt;



### getCurrentOrganization

    integer Gems_Model_HiddenOrganizationModel::getCurrentOrganization()

The current organization id of the current user



* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### getKeyRef

    array Gems_Model_HiddenOrganizationModel::getKeyRef(mixed $forData, array $href, $organizationInKey)

Return an identifier the item specified by $forData

basically transforms the fieldnames ointo oan IDn => value array

* Visibility: **public**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)


#### Arguments
* $forData **mixed** - &lt;p&gt;Array value to vilter on&lt;/p&gt;
* $href **array** - &lt;p&gt;Or \ArrayObject&lt;/p&gt;
* $organizationInKey **mixed**



### getTranslateAdapter

    \Zend_Translate_Adapter Gems_Model_HiddenOrganizationModel::getTranslateAdapter()

Returns a translate adaptor



* Visibility: **protected**
* This method is defined by [Gems_Model_HiddenOrganizationModel](Gems_Model_HiddenOrganizationModel.md)




### _

    string Gems_Model_JoinModel::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _checkSaveable

    mixed Gems_Model_JoinModel::_checkSaveable(mixed $saveable, string $fieldPrefix)





* Visibility: **protected**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;



### addLeftTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addLeftTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with a left join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### addRightTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addRightTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with a right join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### addTable

    \Gems_Model_JoinModel Gems_Model_JoinModel::addTable(mixed $table, array $joinFields, string $fieldPrefix, mixed $saveable)

Add a table to the model with an inner join



* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table **mixed** - &lt;p&gt;The name of the table to join or a table object or an array(corr_name =&gt; tablename) or array(int =&gt; tablename, corr_name)&lt;/p&gt;
* $joinFields **array** - &lt;p&gt;Array of source-&gt;dest primary keys for this join&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;



### initTranslateable

    mixed Gems_Model_JoinModel::initTranslateable()

Function that checks the setup of this class/traight

This function is not needed if the variables have been defined correctly in the
source for this object and theose variables have been applied.

return @void

* Visibility: **protected**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)




### plural

    string Gems_Model_JoinModel::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### setTableSaveable

    \Gems_Model_JoinModel Gems_Model_JoinModel::setTableSaveable(string $table_name, string $fieldPrefix, mixed $saveable)





* Visibility: **public**
* This method is defined by [Gems_Model_JoinModel](Gems_Model_JoinModel.md)


#### Arguments
* $table_name **string** - &lt;p&gt;Does not test for existence&lt;/p&gt;
* $fieldPrefix **string** - &lt;p&gt;Prefix to use for change fields (date/userid), if $saveable empty sets it to true&lt;/p&gt;
* $saveable **mixed** - &lt;p&gt;Will changes to this table be saved, true or a combination of SAVE_MODE constants&lt;/p&gt;


