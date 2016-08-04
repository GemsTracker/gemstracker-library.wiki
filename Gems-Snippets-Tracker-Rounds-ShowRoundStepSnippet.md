Gems\Snippets\Tracker\Rounds\ShowRoundStepSnippet
===============

Short description for class

Long description for class (if any)...


* Class name: ShowRoundStepSnippet
* Namespace: Gems\Snippets\Tracker\Rounds
* Parent class: [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)





Properties
----------


### $_roundData

    private array $_roundData





* Visibility: **private**


### $bridgeMode

    protected integer $bridgeMode = \MUtil_Model_Bridge_BridgeAbstract::MODE_SINGLE_ROW

One of the \MUtil_Model_Bridge_BridgeAbstract MODE constants



* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $trackUsage

    protected boolean $trackUsage = false





* Visibility: **protected**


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


### _addIf

    mixed Gems\Snippets\Tracker\Rounds\ShowRoundStepSnippet::_addIf(array $names, \MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)





* Visibility: **private**


#### Arguments
* $names **array**
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### addShowTableRows

    void Gems\Snippets\Tracker\Rounds\ShowRoundStepSnippet::addShowTableRows(\MUtil_Model_Bridge_VerticalTableBridge $bridge, \MUtil_Model_ModelAbstract $model)

Adds rows from the model to the bridge that creates the browse table.

Overrule this function to add different columns to the browse table, without
having to recode the core table building code.

* Visibility: **protected**


#### Arguments
* $bridge **MUtil_Model_Bridge_VerticalTableBridge**
* $model **MUtil_Model_ModelAbstract**



### getRepeater

    \MUtil_Lazy_RepeatableInterface Gems\Snippets\Tracker\Rounds\ShowRoundStepSnippet::getRepeater(\MUtil_Model_ModelAbstract $model)

Function that allows for overruling the repeater loading.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract**



### checkRegistryRequestsAnswers

    boolean Gems_Tracker_Snippets_ShowRoundSnippetAbstract::checkRegistryRequestsAnswers()

Should be called after answering the request to allow the Target
to check if all required registry values have been set correctly.



* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)




### createModel

    \MUtil_Model_ModelAbstract Gems_Tracker_Snippets_ShowRoundSnippetAbstract::createModel()

Creates the model



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Tracker_Snippets_ShowRoundSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getMenuList

    \Gems_Menu_MenuList Gems_Tracker_Snippets_ShowRoundSnippetAbstract::getMenuList()

overrule to add your own buttons.



* Visibility: **protected**
* This method is defined by [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)




### hasHtmlOutput

    boolean Gems_Tracker_Snippets_ShowRoundSnippetAbstract::hasHtmlOutput()

The place to check if the data set in the snippet is valid
to generate the snippet.

When invalid data should result in an error, you can throw it
here but you can also perform the check in the
checkRegistryRequestsAnswers() function from the
\MUtil_Registry_TargetInterface.

* Visibility: **public**
* This method is defined by [Gems_Tracker_Snippets_ShowRoundSnippetAbstract](Gems_Tracker_Snippets_ShowRoundSnippetAbstract.md)



