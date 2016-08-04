Gems\Snippets\Database\StructuralChanges
===============






* Class name: StructuralChanges
* Namespace: Gems\Snippets\Database
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $containingId

    protected string $containingId





* Visibility: **protected**


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $searchData

    protected array $searchData = false





* Visibility: **protected**


### $patchLevels

    protected array $patchLevels

Containing patch levels



* Visibility: **protected**


Methods
-------


### _getSelectForm

    \Gems_Form Gems\Snippets\Database\StructuralChanges::_getSelectForm()

The form for selecting the patch level



* Visibility: **protected**




### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Database\StructuralChanges::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;



### getStructuralPatches

    array Gems\Snippets\Database\StructuralChanges::getStructuralPatches(integer $patchLevel)

Get the structural patches for the given patch level



* Visibility: **public**


#### Arguments
* $patchLevel **integer**



### getTextOutput

    \MUtil_Html_HtmlInterface Gems\Snippets\Database\StructuralChanges::getTextOutput()

Get the content as text



* Visibility: **public**




### getPatchLevel

    integer Gems\Snippets\Database\StructuralChanges::getPatchLevel()

Current patch level



* Visibility: **protected**




### outputText

    mixed Gems\Snippets\Database\StructuralChanges::outputText(\Zend_View_Abstract $view, \Zend_Controller_Action_HelperBroker $helper)





* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract**
* $helper **Zend_Controller_Action_HelperBroker**


