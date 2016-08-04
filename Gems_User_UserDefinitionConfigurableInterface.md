Gems_User_UserDefinitionConfigurableInterface
===============






* Interface name: Gems_User_UserDefinitionConfigurableInterface
* Namespace: 
* This is an **interface**






Methods
-------


### addConfigFields

    mixed Gems_User_UserDefinitionConfigurableInterface::addConfigFields(\MUtil_Model_ModelAbstract $orgModel)

Appends the needed fields for this config to the $bridge



* Visibility: **public**


#### Arguments
* $orgModel **MUtil_Model_ModelAbstract**



### getConfigChanged

    mixed Gems_User_UserDefinitionConfigurableInterface::getConfigChanged()

Should return the number of changed records for the save performed



* Visibility: **public**




### hasConfig

    boolean Gems_User_UserDefinitionConfigurableInterface::hasConfig()

Do we need to add custom config parameters to use this definition?



* Visibility: **public**




### loadConfig

    array Gems_User_UserDefinitionConfigurableInterface::loadConfig(array $data)

Handles loading the config for the given data



* Visibility: **public**


#### Arguments
* $data **array**



### saveConfig

    array Gems_User_UserDefinitionConfigurableInterface::saveConfig(array $data, array $values)

Handles saving the configvalues in $values using the $data



* Visibility: **public**


#### Arguments
* $data **array**
* $values **array**


