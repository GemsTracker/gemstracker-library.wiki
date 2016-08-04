Gems_Tracker_Snippets_AnswerNameFilterInterface
===============

Defines filters for answer display




* Interface name: Gems_Tracker_Snippets_AnswerNameFilterInterface
* Namespace: 
* This is an **interface**






Methods
-------


### filterAnswers

    array Gems_Tracker_Snippets_AnswerNameFilterInterface::filterAnswers(\MUtil_Model_Bridge_TableBridge $bridge, \MUtil_Model_ModelAbstract $model, array $currentNames)

This function is called in addBrowseTableColumns() to filter the names displayed
by AnswerModelSnippetGeneric.



* Visibility: **public**


#### Arguments
* $bridge **MUtil_Model_Bridge_TableBridge**
* $model **MUtil_Model_ModelAbstract**
* $currentNames **array** - &lt;p&gt;The current names in use (allows chaining)&lt;/p&gt;


