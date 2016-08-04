Gems_Model_TemplateModel
===============






* Class name: Gems_Model_TemplateModel
* Namespace: 
* Parent class: MUtil_Model_ArrayModelAbstract





Properties
----------


### $_modelFields

    protected mixed $_modelFields = array('name', 'path')





* Visibility: **protected**


### $_templates

    protected mixed $_templates = array()





* Visibility: **protected**


### $_template

    protected mixed $_template = ''





* Visibility: **protected**


### $_templateData

    protected mixed $_templateData = array()





* Visibility: **protected**


### $_path

    protected mixed $_path = ''





* Visibility: **protected**


### $translate

    protected \Zend_Translate_Adapter $translate





* Visibility: **protected**


### $_project

    protected \Gems_Project_ProjectSettings $_project





* Visibility: **protected**


### $_saveable

    protected mixed $_saveable = true





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Model_TemplateModel::__construct(string $modelName, \Gems_Project_ProjectSettings $project)





* Visibility: **public**


#### Arguments
* $modelName **string**
* $project **[Gems_Project_ProjectSettings](Gems_Project_ProjectSettings.md)**



### _

    string Gems_Model_TemplateModel::_(string $messageId, string|\Zend_Locale $locale)

proxy for easy access to translations



* Visibility: **private**


#### Arguments
* $messageId **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _load

    mixed Gems_Model_TemplateModel::_load(array $filter, array $sort)





* Visibility: **protected**


#### Arguments
* $filter **array**
* $sort **array**



### _loadAllTraversable

    mixed Gems_Model_TemplateModel::_loadAllTraversable()





* Visibility: **protected**




### _loadConfig

    \Zend_Config_Ini Gems_Model_TemplateModel::_loadConfig(\type $path)





* Visibility: **protected**


#### Arguments
* $path **type**



### _saveAllTraversable

    mixed Gems_Model_TemplateModel::_saveAllTraversable(array $data)





* Visibility: **protected**


#### Arguments
* $data **array**



### reset

    boolean Gems_Model_TemplateModel::reset(string $id)

Reset a template to it's default values by deleteing template-local.ini



* Visibility: **public**


#### Arguments
* $id **string**



### setTemplate

    mixed Gems_Model_TemplateModel::setTemplate($template, $path, $data)





* Visibility: **public**


#### Arguments
* $template **mixed**
* $path **mixed**
* $data **mixed**



### saveTemplate

    mixed Gems_Model_TemplateModel::saveTemplate($template, $data)





* Visibility: **public**


#### Arguments
* $template **mixed**
* $data **mixed**


