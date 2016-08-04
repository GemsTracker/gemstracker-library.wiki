Gems\Snippets\Export\RespondentExportSnippet
===============






* Class name: RespondentExportSnippet
* Namespace: Gems\Snippets\Export
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $export

    protected \Gems_Export_RespondentExport $export





* Visibility: **protected**


### $formTitle

    protected string $formTitle

Caption



* Visibility: **protected**


### $hideGroup

    protected boolean $hideGroup = false





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $respondent

    protected \Gems_Tracker_Respondent $respondent

The respondent



* Visibility: **protected**


### $respondentIds

    protected array $respondentIds = array()





* Visibility: **protected**


### $respondentTrack

    protected \Gems_Tracker_RespondentTrack $respondentTrack

Optional, required when editing or $respondentTrackId should be set



* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

Optional: $request or $tokenData must be set

The display data of the token shown

* Visibility: **protected**


Methods
-------


### addRespondent

    \Gems\Snippets\Export\RespondentExportSnippet Gems\Snippets\Export\RespondentExportSnippet::addRespondent(string $patientNr, integer $organizationId)





* Visibility: **protected**


#### Arguments
* $patientNr **string**
* $organizationId **integer**



### afterRegistry

    void Gems\Snippets\Export\RespondentExportSnippet::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Export\RespondentExportSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getRespondentIds

    array Gems\Snippets\Export\RespondentExportSnippet::getRespondentIds()





* Visibility: **protected**




### loadExport

    mixed Gems\Snippets\Export\RespondentExportSnippet::loadExport()





* Visibility: **protected**




### setRespondentIds

    \Gems\Snippets\Export\RespondentExportSnippet Gems\Snippets\Export\RespondentExportSnippet::setRespondentIds(array $respondents)





* Visibility: **protected**


#### Arguments
* $respondents **array**


