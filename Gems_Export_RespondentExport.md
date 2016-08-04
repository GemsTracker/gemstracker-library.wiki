Gems_Export_RespondentExport
===============

Handles export of all tracks/surveys for a respondent




* Class name: Gems_Export_RespondentExport
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $_pdf

    protected \Gems_Pdf $_pdf





* Visibility: **protected**


### $_reportFooter

    protected string $_reportFooter = 'Export_ReportFooterSnippet'





* Visibility: **protected**


### $_reportHeader

    protected string $_reportHeader = 'Export_ReportHeaderSnippet'





* Visibility: **protected**


### $_respondentSnippet

    protected string $_respondentSnippet = 'Export_RespondentSnippet'





* Visibility: **protected**


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $escort

    protected \GemsEscort $escort





* Visibility: **protected**


### $html

    protected \MUtil_Html_Sequence $html





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu

Required



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $tokenFilter

    public array $tokenFilter = array()

Holds the optional token filter.

When set, a token needs to have all elements in the tokenFilter in order to have _isTokenInFilter
return true. The tokenFilter is an array containing an array with one or more of the following elements:
<pre>
 code            The track code
 surveyid        The survey ID
 tokenid         the token ID
</pre>

* Visibility: **public**


### $trackFilter

    public array $trackFilter = array()

Holds the optional track filter.

When set, a track needs to have all elements in the trackFilter in order to have _isTrackInFilter return true.
The trackFilter is an array containing an array with one or more of the following elements:
<pre>
 code            The track code
 trackid         The track ID
 resptrackid     The respondent-track ID
 respid          The respondent ID
</pre>

* Visibility: **public**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### _displayToken

    boolean Gems_Export_RespondentExport::_displayToken(\Gems_Tracker_Token $token)

Returns true when this token should be displayed



* Visibility: **public**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### _isTokenInFilter

    boolean Gems_Export_RespondentExport::_isTokenInFilter(\Gems_Tracker_Token $token)

Determines if this particular token should be included
in the report



* Visibility: **protected**


#### Arguments
* $token **[Gems_Tracker_Token](Gems_Tracker_Token.md)**



### _isTrackInFilter

    boolean Gems_Export_RespondentExport::_isTrackInFilter(\Gems_Tracker_RespondentTrack $track)

Determines if this particular track should be included
in the report



* Visibility: **protected**


#### Arguments
* $track **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**



### _exportTrackTokens

    mixed Gems_Export_RespondentExport::_exportTrackTokens(\Gems_Tracker_RespondentTrack $track)

Exports all the tokens of a single track, grouped by round



* Visibility: **protected**


#### Arguments
* $track **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**



### _exportTrack

    mixed Gems_Export_RespondentExport::_exportTrack(\Gems_Tracker_RespondentTrack $respTrack)

Exports a single track



* Visibility: **protected**


#### Arguments
* $respTrack **[Gems_Tracker_RespondentTrack](Gems_Tracker_RespondentTrack.md)**



### _exportRespondent

    mixed Gems_Export_RespondentExport::_exportRespondent(string $respondentId)

Exports a single respondent



* Visibility: **protected**


#### Arguments
* $respondentId **string**



### addRespondentTrackFilter

    \Gems_Export_RespondentExport Gems_Export_RespondentExport::addRespondentTrackFilter(integer $respTrackId)





* Visibility: **public**


#### Arguments
* $respTrackId **integer**



### addTokenFilter

    \Gems_Export_RespondentExport Gems_Export_RespondentExport::addTokenFilter(string $tokenId)





* Visibility: **public**


#### Arguments
* $tokenId **string**



### afterRegistry

    void Gems_Export_RespondentExport::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### getForm

    \Gems_Form_TableForm Gems_Export_RespondentExport::getForm(boolean $hideGroup)

Constructs the form



* Visibility: **public**


#### Arguments
* $hideGroup **boolean** - &lt;p&gt;When true group checkbox is hidden&lt;/p&gt;



### render

    mixed Gems_Export_RespondentExport::render($respondents, boolean $group, string $format)

Renders the entire report (including layout)



* Visibility: **public**


#### Arguments
* $respondents **mixed**
* $group **boolean** - &lt;p&gt;Group same surveys or not&lt;/p&gt;
* $format **string** - &lt;p&gt;html|pdf, the output format to use&lt;/p&gt;


