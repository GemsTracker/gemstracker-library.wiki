Gems\Tracker\Model\AddTrackFieldsTransformer
===============






* Class name: AddTrackFieldsTransformer
* Namespace: Gems\Tracker\Model
* Parent class: MUtil_Model_ModelTransformerAbstract





Properties
----------


### $fieldsDefinition

    protected \Gems\Tracker\Engine\FieldsDefinition; $fieldsDefinition





* Visibility: **protected**


### $loader

    protected \Gems_loader $loader





* Visibility: **protected**


### $respTrackIdField

    protected string $respTrackIdField = 'gr2t_id_respondent_track'





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Model\AddTrackFieldsTransformer::__construct(\Gems_Loader; $loader, \Gems\Tracker\Engine\FieldsDefinition; $fieldsDefinition, $respTrackIdField)





* Visibility: **public**


#### Arguments
* $loader **Gems_Loader;**
* $fieldsDefinition **Gems\Tracker\Engine\FieldsDefinition;**
* $respTrackIdField **mixed** - &lt;p&gt;Overwrite the default field that contains the respondent track id (gr2t_id_respondent_track)&lt;/p&gt;



### getFieldInfo

    array Gems\Tracker\Model\AddTrackFieldsTransformer::getFieldInfo(\MUtil_Model_ModelAbstract $model)

If the transformer add's fields, these should be returned here.

Called in $model->AddTransformer(), so the transformer MUST
know which fields to add by then (optionally using the model
for that).

* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;



### transformLoad

    array Gems\Tracker\Model\AddTrackFieldsTransformer::transformLoad(\MUtil_Model_ModelAbstract $model, array $data, boolean $new, boolean $isPostData)

The transform function performs the actual transformation of the data and is called after
the loading of the data in the source model.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;
* $data **array** - &lt;p&gt;Nested array&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when loading a new item&lt;/p&gt;
* $isPostData **boolean** - &lt;p&gt;With post data, unselected multiOptions values are not set so should be added&lt;/p&gt;



### transformRowAfterSave

    array Gems\Tracker\Model\AddTrackFieldsTransformer::transformRowAfterSave(\MUtil_Model_ModelAbstract $model, array $row)

This transform function performs the actual save (if any) of the transformer data and is called after
the saving of the data in the source model.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;
* $row **array** - &lt;p&gt;Array containing row&lt;/p&gt;



### transformRowBeforeSave

    array Gems\Tracker\Model\AddTrackFieldsTransformer::transformRowBeforeSave(\MUtil_Model_ModelAbstract $model, array $row)

This transform function is called before the saving of the data in the source model and allows you to
change all data.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;
* $row **array** - &lt;p&gt;Array containing row&lt;/p&gt;



### triggerOnSaves

    boolean Gems\Tracker\Model\AddTrackFieldsTransformer::triggerOnSaves()

When true, the on save functions are triggered before passing the data on



* Visibility: **public**



