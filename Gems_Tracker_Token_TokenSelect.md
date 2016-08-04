Gems_Tracker_Token_TokenSelect
===============

Helps building select statements for the Token model




* Class name: Gems_Tracker_Token_TokenSelect
* Namespace: 





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $sql_select

    private \Zend_Db_Select $sql_select





* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Tracker_Token_TokenSelect::__construct(\Zend_Db_Adapter_Abstract $db, \type $fields)





* Visibility: **public**


#### Arguments
* $db **Zend_Db_Adapter_Abstract** - &lt;p&gt;Adapter to use&lt;/p&gt;
* $fields **type** - &lt;p&gt;Optional select fieldlist&lt;/p&gt;



### __toString

    string Gems_Tracker_Token_TokenSelect::__toString()





* Visibility: **public**




### andConsents

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andConsents(string|array $fields)

Add consent descriptions to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**



### andReceptionCodes

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andReceptionCodes(string|array $fields)





* Visibility: **public**


#### Arguments
* $fields **string|array**



### andRespondents

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andRespondents(string|array $fields)

Add Respondent info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**



### andRespondentOrganizations

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andRespondentOrganizations(string|array $fields)

Add RespondentOrganization info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**



### andRespondentTracks

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andRespondentTracks(string|array $fields, boolean $groupBy)

Add Respondent Track info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**
* $groupBy **boolean** - &lt;p&gt;Optional, add these fields to group by statement&lt;/p&gt;



### andRounds

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andRounds(string|array $fields)

Adds round info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**



### andSurveys

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andSurveys(string|array $fields)

Add survey info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**



### andTracks

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::andTracks(string|array $fields, boolean $groupBy)

Add track info to the select statement



* Visibility: **public**


#### Arguments
* $fields **string|array**
* $groupBy **boolean** - &lt;p&gt;Optional, add these fields to group by statement&lt;/p&gt;



### fetchAll

    array Gems_Tracker_Token_TokenSelect::fetchAll()





* Visibility: **public**




### fetchOne

    mixed Gems_Tracker_Token_TokenSelect::fetchOne()





* Visibility: **public**




### fetchRow

    array Gems_Tracker_Token_TokenSelect::fetchRow()





* Visibility: **public**




### forGroupId

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forGroupId(integer $groupId)

Select only a specific group



* Visibility: **public**


#### Arguments
* $groupId **integer** - &lt;p&gt;Gems group id&lt;/p&gt;



### forNextTokenId

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forNextTokenId($tokenId)

Select the token before the current token



* Visibility: **public**


#### Arguments
* $tokenId **mixed**



### forPreviousTokenId

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forPreviousTokenId($tokenId)

Select the token before the current token



* Visibility: **public**


#### Arguments
* $tokenId **mixed**



### forRespondent

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forRespondent(string $respondentId, string $organizationId)

Select only a specific respondent



* Visibility: **public**


#### Arguments
* $respondentId **string**
* $organizationId **string** - &lt;p&gt;Optional&lt;/p&gt;



### forRespondentTrack

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forRespondentTrack(integer $respTrackId)

Select only for a specific Respondent Track ID



* Visibility: **public**


#### Arguments
* $respTrackId **integer** - &lt;p&gt;Respondent Track ID&lt;/p&gt;



### forRound

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forRound(integer $roundId)

Select only for a specific Round ID



* Visibility: **public**


#### Arguments
* $roundId **integer** - &lt;p&gt;Round ID&lt;/p&gt;



### forSurveyCode

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forSurveyCode($surveyCode)

Select only a specific surveyId



* Visibility: **public**


#### Arguments
* $surveyCode **mixed**



### forSurveyId

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forSurveyId(string $surveyId)

Select only a specific surveyId



* Visibility: **public**


#### Arguments
* $surveyId **string**



### forTokenId

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forTokenId(string $tokenId)

Select only a specific tokenId



* Visibility: **public**


#### Arguments
* $tokenId **string**



### forWhere

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::forWhere(string $cond, mixed $bind)

For adding generic where statements



* Visibility: **public**


#### Arguments
* $cond **string** - &lt;p&gt;SQL Where condition.&lt;/p&gt;
* $bind **mixed** - &lt;p&gt;optional bind values&lt;/p&gt;



### getSelect

    \Zend_Db_Select Gems_Tracker_Token_TokenSelect::getSelect()

Get the constructed select statement



* Visibility: **public**




### onlyActive

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::onlyActive(boolean $recentCheck)

Select only active tokens

Active is token already in surveyor and completiondate is null

* Visibility: **public**


#### Arguments
* $recentCheck **boolean** - &lt;p&gt;Check only tokens with recent gto_start_time&#039;s&lt;/p&gt;



### onlyCompleted

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::onlyCompleted()

Select only completed tokens

Comleted is token has a completiondate

* Visibility: **public**




### onlySucces

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::onlySucces()

Select tokens with receptioncodes with the success status 1



* Visibility: **public**




### onlyValid

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::onlyValid()

Select only valid tokens

Not answered, and valid_from/to in right range

* Visibility: **public**




### order

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::order(mixed $spec)





* Visibility: **public**


#### Arguments
* $spec **mixed** - &lt;p&gt;The column(s) and direction to order by.&lt;/p&gt;



### withoutToken

    \Gems_Tracker_Token_TokenSelect Gems_Tracker_Token_TokenSelect::withoutToken(string $tokenId)

Do not select the current token



* Visibility: **public**


#### Arguments
* $tokenId **string**


