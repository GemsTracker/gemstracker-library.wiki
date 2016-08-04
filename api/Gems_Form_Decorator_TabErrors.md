Gems_Form_Decorator_TabErrors
===============

Takes care of rendering errors in tabbed forms

$Id$


* Class name: Gems_Form_Decorator_TabErrors
* Namespace: 
* Parent class: Zend_Form_Decorator_Abstract





Properties
----------


### $_verbose

    protected boolean $_verbose = true

By default, show verbose error messages in tabforms



* Visibility: **protected**


Methods
-------


### render

    \<type> Gems_Form_Decorator_TabErrors::render(\<type> $content)

Render the TabErrors

We don't return anything, we just add a class to the tab so it shows the errors

* Visibility: **public**


#### Arguments
* $content **&lt;type&gt;**



### getVerbose

    boolean Gems_Form_Decorator_TabErrors::getVerbose()

Should the tab errors be verbose?

Verbose means that apart from marking and selecting the tab that has errors
we also show an error above the form.

* Visibility: **public**




### _recurseForm

    string Gems_Form_Decorator_TabErrors::_recurseForm(\Zend_Form $form)

Recurse through a form object, rendering errors



* Visibility: **protected**


#### Arguments
* $form **Zend_Form**


