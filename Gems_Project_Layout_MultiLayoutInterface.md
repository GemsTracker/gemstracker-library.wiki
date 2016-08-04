Gems_Project_Layout_MultiLayoutInterface
===============

Marker interface for Pulse Projects using only multi layout

But \Gems_Project_Layout_MultiLayoutAbstract implements the functionality to use these functions.


* Interface name: Gems_Project_Layout_MultiLayoutInterface
* Namespace: 
* This is an **interface**






Methods
-------


### getStyles

    array Gems_Project_Layout_MultiLayoutInterface::getStyles()

Returns an array with descriptions of the styles that can be used in this project.



* Visibility: **public**




### layoutSwitch

    mixed Gems_Project_Layout_MultiLayoutInterface::layoutSwitch(string $style)

Performs the actual switch of the layout



* Visibility: **public**


#### Arguments
* $style **string** - &lt;p&gt;Style, when null derived from request&lt;/p&gt;


