Gems_Tracker_Snippets_ShowRoundSnippetAbstract
===============

Short description for class

Long description for class (if any)...


* Class name: Gems_Tracker_Snippets_ShowRoundSnippetAbstract
* Namespace: 
* Parent class: MUtil_Snippets_ModelVerticalTableSnippetAbstract





Properties
----------


### $class

    protected string $class = 'displayer'

Shortfix to add class attribute



* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader

Required



* Visibility: **protected**


### $menu

    public \Gems_Menu $menu





* Visibility: **public**


### $roundId

    protected integer $roundId





* Visibility: **protected**


### $showMenu

    protected boolean $showMenu = true

Show menu buttons below data



* Visibility: **protected**


### $showTitle

    protected boolean $showTitle = true

Show title above data



* Visibility: **protected**


### $trackEngine

    protected \Gems_Tracker_Engine_TrackEngineInterface $trackEngine

Optional, required when creating or $trackId should be set



* Visibility: **protected**


### $trackId

    protected integer $trackId

Optional, required when creating or $engine should be set



* Visibility: **protected**


### $util

    protected \Gems_Util $util





* Visibility: **protected**


Methods
-------


### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowRoundSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**




### createModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Snippets_ShowRoundSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Tracker_Snippets_ShowRoundSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getMenuList

    \Gems_Menu_MenuList Gems_Tracker_Snippets_ShowRoundSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**




### hasHtmlOutput

    boolean Gems_Tracker_Snippets_ShowRoundSnippetAbstract::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**



