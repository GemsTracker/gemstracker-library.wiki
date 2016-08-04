Gems_Controller_Action_Helper_SortableTable
===============

This action belper makes sorting table data that has an order field easier

Implement by adding the buttons returned by the direct method to the bottom
of the table output. Create an action that calls the ajaxRequest method.


* Class name: Gems_Controller_Action_Helper_SortableTable
* Namespace: 
* Parent class: Zend_Controller_Action_Helper_Abstract







Methods
-------


### ajaxAction

    void Gems_Controller_Action_Helper_SortableTable::ajaxAction(string $table, string $idField, string $orderField)

Handles sort in an ajax request



* Visibility: **public**


#### Arguments
* $table **string** - &lt;p&gt;The table used&lt;/p&gt;
* $idField **string** - &lt;p&gt;The name of the field with the primary key&lt;/p&gt;
* $orderField **string** - &lt;p&gt;The name of the field that holds the order&lt;/p&gt;



### direct

    \MUtil_Html_HtmlElement Gems_Controller_Action_Helper_SortableTable::direct(string $sortAction, string $urlIdParam)

Get the sort buttons to add under the table with sortable rows



* Visibility: **public**


#### Arguments
* $sortAction **string** - &lt;p&gt;The name of the ajax action&lt;/p&gt;
* $urlIdParam **string** - &lt;p&gt;The namr used to refer to the record ID in the url&lt;/p&gt;



### getView

    \Zend_View_Interface Gems_Controller_Action_Helper_SortableTable::getView()

Get the view



* Visibility: **public**



