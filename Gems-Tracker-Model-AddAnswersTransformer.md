Gems\Tracker\Model\AddAnswersTransformer
===============






* Class name: AddAnswersTransformer
* Namespace: Gems\Tracker\Model
* Parent class: MUtil_Model_ModelTransformerAbstract





Properties
----------


### $changed

    protected mixed $changed





* Visibility: **protected**


### $source

    protected \Gems_Tracker_Source_SourceInterface $source





* Visibility: **protected**


### $survey

    protected \Gems_Tracker_Survey $survey





* Visibility: **protected**


### $tokenField

    protected string $tokenField = 'gto_id_token'





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems\Tracker\Model\AddAnswersTransformer::__construct(\Gems_Tracker_Survey $survey, \Gems_Tracker_Source_SourceInterface $source)





* Visibility: **public**


#### Arguments
* $survey **[Gems_Tracker_Survey](Gems_Tracker_Survey.md)**
* $source **[Gems_Tracker_Source_SourceInterface](Gems_Tracker_Source_SourceInterface.md)**



### getChanged

    integer Gems\Tracker\Model\AddAnswersTransformer::getChanged()

The number of item rows changed since the last save or delete



* Visibility: **public**




### transformLoad

    array Gems\Tracker\Model\AddAnswersTransformer::transformLoad(\MUtil_Model_ModelAbstract $model, array $data, boolean $new, boolean $isPostData)

The transform function performs the actual transformation of the data and is called after
the loading of the data in the source model.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;
* $data **array** - &lt;p&gt;Nested array&lt;/p&gt;
* $new **boolean** - &lt;p&gt;True when loading a new item&lt;/p&gt;
* $isPostData **boolean** - &lt;p&gt;With post data, unselected multiOptions values are not set so should be added&lt;/p&gt;



### transformRowAfterSave

    array Gems\Tracker\Model\AddAnswersTransformer::transformRowAfterSave(\MUtil_Model_ModelAbstract $model, array $row)

This transform function performs the actual save (if any) of the transformer data and is called after
the saving of the data in the source model.



* Visibility: **public**


#### Arguments
* $model **MUtil_Model_ModelAbstract** - &lt;p&gt;The parent model&lt;/p&gt;
* $row **array** - &lt;p&gt;Array containing row&lt;/p&gt;


