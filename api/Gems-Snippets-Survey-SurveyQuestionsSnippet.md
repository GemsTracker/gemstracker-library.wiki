Gems\Snippets\Survey\SurveyQuestionsSnippet
===============

Shows the questions in a survey in a human readavle manner




* Class name: SurveyQuestionsSnippet
* Namespace: Gems\Snippets\Survey
* Parent class: MUtil_Snippets_TableSnippetAbstract





Properties
----------


### $class

    protected string $class = 'browser table'

Shortfix to add class attribute



* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $menu

    protected \Gems_Menu $menu





* Visibility: **protected**


### $request

    protected \Zend_Controller_Request_Abstract $request

Required



* Visibility: **protected**


### $showAnswersLimit

    public mixed $showAnswersLimit = 5





* Visibility: **public**


### $showAnswersNone

    public mixed $showAnswersNone = 'n/a'





* Visibility: **public**


### $showAnswersNoneEnd

    public mixed $showAnswersNoneEnd = '</em>'





* Visibility: **public**


### $showAnswersNoneStart

    public mixed $showAnswersNoneStart = '<em class="disabled">'





* Visibility: **public**


### $showAnswersRemoved

    public mixed $showAnswersRemoved = '&hellip;'





* Visibility: **public**


### $showAnswersSeparator

    public mixed $showAnswersSeparator = ' <span class="separator">|</span> '





* Visibility: **public**


### $showAnswersSepEnd

    public mixed $showAnswersSepEnd = ''





* Visibility: **public**


### $showAnswersSepStart

    public mixed $showAnswersSepStart = ''





* Visibility: **public**


### $showAnswersTranslated

    public mixed $showAnswersTranslated = false





* Visibility: **public**


### $showAnswerTypeEnd

    public mixed $showAnswerTypeEnd = '</em>'





* Visibility: **public**


### $showAnswerTypeStart

    public mixed $showAnswerTypeStart = '<em>'





* Visibility: **public**


### $survey

    protected \Gems_Tracker_Survey $survey





* Visibility: **protected**


### $surveyId

    protected integer $surveyId

Required: the id of the survey to show



* Visibility: **protected**


### $token

    protected \Gems_Tracker_Token $token

Optional: to load from token



* Visibility: **protected**


### $trackData

    protected array $trackData

Optional: alternative method for passing surveyId or trackId



* Visibility: **protected**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine

Optional, alternative way to get $trackId



* Visibility: **protected**


### $trackId

    protected integer $trackId

Alternative way to get surveyId: the id of the track whose first active round is shown



* Visibility: **protected**


Methods
-------


### addColumns

    mixed Gems\Snippets\Survey\SurveyQuestionsSnippet::addColumns(\MUtil_Html_TableElement $table)

Add the columns ot the table

This is a default implementation, overrule at will

* Visibility: **protected**


#### Arguments
* $table **MUtil_Html_TableElement**



### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Survey\SurveyQuestionsSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### hasHtmlOutput

    boolean Gems\Snippets\Survey\SurveyQuestionsSnippet::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**




### showAnswers

    mixed Gems\Snippets\Survey\SurveyQuestionsSnippet::showAnswers($answers)





* Visibility: **public**


#### Arguments
* $answers **mixed**


