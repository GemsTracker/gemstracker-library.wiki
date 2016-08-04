Gems_JQuery_View_Helper_TabContainer
===============

Extension to allow passing what tab was selected and highlighting tabs with errors




* Class name: Gems_JQuery_View_Helper_TabContainer
* Namespace: 
* Parent class: ZendX_JQuery_View_Helper_TabContainer







Methods
-------


### tabContainer

    string|\ZendX_JQuery_View_Helper_TabsContainer Gems_JQuery_View_Helper_TabContainer::tabContainer(string $id, array $params, array $attribs)

Render TabsContainer with all the currently registered tabs.

Render all tabs to the given $id. If no arguments are given the
tabsContainer view helper object is returned and can be used
for chaining \addPane() for tab pane adding.

Only change to the normal helper is that we filter out which tab is selected
and add a class to tabs with errors

* Visibility: **public**


#### Arguments
* $id **string**
* $params **array**
* $attribs **array**


