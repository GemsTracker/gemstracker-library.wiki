Gems_Communication_RespondentModelWriter
===============

Writer implementation to save respondents to the database




* Class name: Gems_Communication_RespondentModelWriter
* Namespace: 
* This class implements: [Gems_Communication_RespondentWriter](Gems_Communication_RespondentWriter.md)




Properties
----------


### $_model

    private \Gems_Model_RespondentModel $_model = null





* Visibility: **private**


Methods
-------


### __construct

    mixed Gems_Communication_RespondentModelWriter::__construct()





* Visibility: **public**




### writeRespondent

    boolean Gems_Communication_RespondentWriter::writeRespondent(\Gems_Communication_RespondentContainer $respondent, integer $userId)

Writes the respondent, creating a new one or updating the existing record



* Visibility: **public**
* This method is defined by [Gems_Communication_RespondentWriter](Gems_Communication_RespondentWriter.md)


#### Arguments
* $respondent **[Gems_Communication_RespondentContainer](Gems_Communication_RespondentContainer.md)**
* $userId **integer**


