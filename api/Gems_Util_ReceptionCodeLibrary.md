Gems_Util_ReceptionCodeLibrary
===============

Library functions and constants for working with reception codes.




* Class name: Gems_Util_ReceptionCodeLibrary
* Namespace: 
* Parent class: MUtil_Translate_TranslateableAbstract



Constants
----------


### APPLY_NOT

    const APPLY_NOT = 0





### APPLY_DO

    const APPLY_DO = 1





### APPLY_STOP

    const APPLY_STOP = 2





### REDO_NONE

    const REDO_NONE = 0





### REDO_ONLY

    const REDO_ONLY = 1





### REDO_COPY

    const REDO_COPY = 2





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


Methods
-------


### _getDeletionCodeSelect

    \Zend_Db_Select Gems_Util_ReceptionCodeLibrary::_getDeletionCodeSelect()





* Visibility: **protected**




### _getRestoreSelect

    \Zend_Db_Select Gems_Util_ReceptionCodeLibrary::_getRestoreSelect()





* Visibility: **protected**




### getCompletedTokenDeletionCodes

    array Gems_Util_ReceptionCodeLibrary::getCompletedTokenDeletionCodes()

Returns the token deletion reception code list.



* Visibility: **public**




### getOKString

    string Gems_Util_ReceptionCodeLibrary::getOKString()

Returns the string version of the OK code



* Visibility: **public**




### getRedoValues

    array Gems_Util_ReceptionCodeLibrary::getRedoValues()

Return the field values for the redo code.

<ul><li>0: do not redo</li>
<li>1: redo but do not copy answers</li>
<li>2: redo and copy answers</li></ul>

* Visibility: **public**




### getStopString

    string Gems_Util_ReceptionCodeLibrary::getStopString()

Returns the string version of the Stop code



* Visibility: **public**




### getSurveyApplicationValues

    array Gems_Util_ReceptionCodeLibrary::getSurveyApplicationValues()

Return the field values for surveys.

<ul><li>0: do not use</li>
<li>1: use (and cascade)</li>
<li>2: use for open rounds only</li></ul>

* Visibility: **public**




### getRespondentDeletionCodes

    array Gems_Util_ReceptionCodeLibrary::getRespondentDeletionCodes()

Returns the respondent deletion reception code list.



* Visibility: **public**




### getRespondentRestoreCodes

    array Gems_Util_ReceptionCodeLibrary::getRespondentRestoreCodes()

Returns the respondent deletion reception code list.



* Visibility: **public**




### getSingleSurveyDeletionCodes

    array Gems_Util_ReceptionCodeLibrary::getSingleSurveyDeletionCodes()

Returns the single survey deletion reception code list.



* Visibility: **public**




### getTokenRestoreCodes

    array Gems_Util_ReceptionCodeLibrary::getTokenRestoreCodes()

Returns the token deletion reception code list.



* Visibility: **public**




### getTrackDeletionCodes

    array Gems_Util_ReceptionCodeLibrary::getTrackDeletionCodes()

Returns the track deletion reception code list.



* Visibility: **public**




### getTrackRestoreCodes

    array Gems_Util_ReceptionCodeLibrary::getTrackRestoreCodes()

Returns the track deletion reception code list.



* Visibility: **public**




### getUnansweredTokenDeletionCodes

    array Gems_Util_ReceptionCodeLibrary::getUnansweredTokenDeletionCodes()

Returns the token deletion reception code list.



* Visibility: **public**



