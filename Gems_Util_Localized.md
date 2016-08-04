Gems_Util_Localized
===============

Localization class, allowing for project specific overrides




* Class name: Gems_Util_Localized
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $locale

    protected \Zend_Locale $locale





* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


Methods
-------


### getCountries

    mixed Gems_Util_Localized::getCountries()





* Visibility: **public**




### getLanguages

    array Gems_Util_Localized::getLanguages()





* Visibility: **public**




### getMonthName

    mixed Gems_Util_Localized::getMonthName($month)





* Visibility: **public**


#### Arguments
* $month **mixed**



### formatNumber

    mixed Gems_Util_Localized::formatNumber($value, $precision)





* Visibility: **public**


#### Arguments
* $value **mixed**
* $precision **mixed**



### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


