Gems_Snippets_HorizontalScrollMenuSnippetAbstract
===============

Abstract class for quickly creating a tabbed bar, or rather a div that contains a number
of links, adding specific classes for display.




* Class name: Gems_Snippets_HorizontalScrollMenuSnippetAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Snippets_TabSnippetAbstract





Properties
----------


### $basepath

    protected \Gems_Util_BasePath $basepath





* Visibility: **protected**


### $class

    protected string $class = 'horizontal_scroll_menu'

Shortfix to add class attribute



* Visibility: **protected**


### $nextLabel

    protected string $nextLabel = '>'





* Visibility: **protected**


### $prevLabel

    protected string $prevLabel = '<'





* Visibility: **protected**


### $scrollFromSize

    protected integer $scrollFromSize = 4





* Visibility: **protected**


### $tabLabelLength

    protected integer $tabLabelLength = 20





* Visibility: **protected**


### $tabLabelCutOffString

    protected string $tabLabelCutOffString = '...'





* Visibility: **protected**


### $view

    protected \Zend_View $view





* Visibility: **protected**


Methods
-------


### getHtmlOutput

    \MUtil_Html_HtmlInterface Gems_Snippets_HorizontalScrollMenuSnippetAbstract::getHtmlOutput(\Zend_View_Abstract $view)

Create the snippets content

This is a stub function either override getHtmlOutput() or override render()

* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract** - &lt;p&gt;Just in case it is needed here&lt;/p&gt;


