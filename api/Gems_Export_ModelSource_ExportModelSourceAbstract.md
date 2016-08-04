Gems_Export_ModelSource_ExportModelSourceAbstract
===============






* Class name: Gems_Export_ModelSource_ExportModelSourceAbstract
* Namespace: 
* This is an **abstract** class
* Parent class: MUtil_Translate_TranslateableAbstract





Properties
----------


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


Methods
-------


### getFormElements

    array Gems_Export_ModelSource_ExportModelSourceAbstract::getFormElements(\Gems_Form $form, array $data)

Get form elements for the specific Export



* Visibility: **public**


#### Arguments
* $form **[Gems_Form](Gems_Form.md)** - &lt;p&gt;existing form type&lt;/p&gt;
* $data **array** - &lt;p&gt;data existing options set in the form&lt;/p&gt;



### getModel

    \MUtil_Model_ModelAbstract Gems_Export_ModelSource_ExportModelSourceAbstract::getModel(array $filter, array $data)

Get the model to export



* Visibility: **public**
* This method is **abstract**.


#### Arguments
* $filter **array** - &lt;p&gt;Filter for the model&lt;/p&gt;
* $data **array** - &lt;p&gt;Data from the form options&lt;/p&gt;


