Gems_Export_ModelSource_AnswerExportModelSource
===============






* Class name: Gems_Export_ModelSource_AnswerExportModelSource
* Namespace: 
* Parent class: [Gems_Export_ModelSource_ExportModelSourceAbstract](Gems_Export_ModelSource_ExportModelSourceAbstract.md)





Properties
----------


### $currentUser

    protected \Gems_User_User $currentUser





* Visibility: **protected**


### $filter

    protected mixed $filter





* Visibility: **protected**


### $loader

    protected \Gems_Loader $loader





* Visibility: **protected**


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $model

    protected mixed $model





* Visibility: **protected**


Methods
-------


### getModel

    \MUtil_Model_ModelAbstract Gems_Export_ModelSource_ExportModelSourceAbstract::getModel(array $filter, array $data)

Get the model to export



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems_Export_ModelSource_ExportModelSourceAbstract](Gems_Export_ModelSource_ExportModelSourceAbstract.md)


#### Arguments
* $filter **array** - &lt;p&gt;Filter for the model&lt;/p&gt;
* $data **array** - &lt;p&gt;Data from the form options&lt;/p&gt;



### getFormElements

    array Gems_Export_ModelSource_ExportModelSourceAbstract::getFormElements(\Gems_Form $form, array $data)

Get form elements for the specific Export



* Visibility: **public**
* This method is defined by [Gems_Export_ModelSource_ExportModelSourceAbstract](Gems_Export_ModelSource_ExportModelSourceAbstract.md)


#### Arguments
* $form **[Gems_Form](Gems_Form.md)** - &lt;p&gt;existing form type&lt;/p&gt;
* $data **array** - &lt;p&gt;data existing options set in the form&lt;/p&gt;


