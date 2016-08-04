Gems_Form_Element_CKEditor
===============

CKEditor form element.

Allows setting path to ckeditor files and setting
config variables. Default config is to have bbcode output and only a small
subset of available buttons on the toolbars.


* Class name: Gems_Form_Element_CKEditor
* Namespace: 
* Parent class: Zend_Form_Element_Textarea





Properties
----------


### $helper

    public string $helper = 'formCKEditor'

Use formTextarea view helper by default



* Visibility: **public**


### $basePath

    public string $basePath = ''

The path to the public files of the CKEditor



* Visibility: **public**


### $config

    public array $config = array('extraPlugins' => 'bbcode', 'toolbar' => array(array('Source', '-', 'Undo', 'Redo'), array('Find', 'Replace', '-', 'SelectAll', 'RemoveFormat'), array('Link', 'Unlink', 'Image', 'SpecialChar'), '/', array('Bold', 'Italic', 'Underline'), array('NumberedList', 'BulletedList', '-', 'Blockquote'), array('Maximize')))

Holds the config array for CKEditor



* Visibility: **public**


### $_elementClass

    protected string $_elementClass = 'form-control'

Bootstrap class for an input tag. Remove if you want the normal layout.



* Visibility: **protected**


Methods
-------


### __construct

    void Gems_Form_Element_CKEditor::__construct(string|array|\Zend_Config $spec, array|\Zend_Config $options)

Constructor

$spec may be:
- string: name of element
- array: options with which to configure element
- \Zend_Config: \Zend_Config with options for configuring element

* Visibility: **public**


#### Arguments
* $spec **string|array|Zend_Config**
* $options **array|Zend_Config**



### addClass

    mixed Gems_Form_Element_CKEditor::addClass(string $addClass)

Add a class to an existing class, taking care of spacing



* Visibility: **protected**


#### Arguments
* $addClass **string** - &lt;p&gt;the Class or classes to add, seperated by spaces&lt;/p&gt;



### init

    mixed Gems_Form_Element_CKEditor::init()





* Visibility: **public**




### loadDefaultDecorators

    \Zend_Form_Element Gems_Form_Element_CKEditor::loadDefaultDecorators()

Load default decorators



* Visibility: **public**




### setBasePath

    \CKEditor_Form_CKEditor Gems_Form_Element_CKEditor::setBasePath(string $basePath)

Set the path to the public files of the CKEditor



* Visibility: **public**


#### Arguments
* $basePath **string**



### setCKConfig

    mixed Gems_Form_Element_CKEditor::setCKConfig(string|array $key, mixed $value)

Set the configuration for the CKEditor

ARRAY
Use array as first parameter to set all items at once. This will
overwrite the existing config. Use false as second parameter to ADD
to the existing config

STRING
or use a string to set items one by one, the second parameter is
the value

* Visibility: **public**


#### Arguments
* $key **string|array**
* $value **mixed**



### setView

    \CKEditor_Form_CKEditor Gems_Form_Element_CKEditor::setView(\Zend_View_Interface $view)

Set the view object

Ensures that the view object has the CKEditor view helper path set.

* Visibility: **public**


#### Arguments
* $view **Zend_View_Interface**


