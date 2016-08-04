Gems\Export\ExcelExport
===============






* Class name: ExcelExport
* Namespace: Gems\Export
* Parent class: [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)





Properties
----------


### $fileExtension

    protected string $fileExtension





* Visibility: **protected**


### $_session

    protected \Zend_Session_Namespace $_session





* Visibility: **protected**


### $batch

    protected \Gems_Task_TaskRunnerBatch $batch





* Visibility: **protected**


### $data

    protected array $data





* Visibility: **protected**


### $tempFilename

    protected string $tempFilename





* Visibility: **protected**


### $filename

    protected string $filename





* Visibility: **protected**


### $files

    protected array $files





* Visibility: **protected**


### $filter

    protected array $filter





* Visibility: **protected**


### $firstRow

    protected array $firstRow





* Visibility: **protected**


### $modelFilterAttributes

    protected array $modelFilterAttributes = array('multiOptions', 'formatFunction', 'dateFormat', 'storageFormat', 'itemDisplay')





* Visibility: **protected**


### $modelId

    protected integer $modelId





* Visibility: **protected**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $model

    protected \MUtil_Model_ModelAbstract $model





* Visibility: **protected**


### $modelFilter

    protected array $modelFilter





* Visibility: **protected**


### $rowsPerBatch

    protected integer $rowsPerBatch = 500





* Visibility: **protected**


Methods
-------


### getName

    string Gems\Export\ExportAbstract::getName()





* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### getFormElements

    array Gems\Export\ExportAbstract::getFormElements(\MUtil_Form $form, array $data)

form elements for extra options for this particular export option



* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $form **MUtil_Form** - &lt;p&gt;Current form to add the form elements&lt;/p&gt;
* $data **array** - &lt;p&gt;current options set in the form&lt;/p&gt;



### getDefaultFormValues

    array Gems\Export\ExportAbstract::getDefaultFormValues()





* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### addheader

    mixed Gems\Export\ExcelExport::addheader(string $filename)

Add headers to a specific file



* Visibility: **protected**


#### Arguments
* $filename **string** - &lt;p&gt;The temporary filename while the file is being written&lt;/p&gt;



### addRows

    mixed Gems\Export\ExportAbstract::addRows(array $data, array $modelId, string $tempFilename, array $filter)

Add model rows to file. Can be batched



* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $data **array** - &lt;p&gt;Data submitted by export form&lt;/p&gt;
* $modelId **array** - &lt;p&gt;Model Id when multiple models are passed&lt;/p&gt;
* $tempFilename **string** - &lt;p&gt;The temporary filename while the file is being written&lt;/p&gt;
* $filter **array** - &lt;p&gt;Filter (limit) to use&lt;/p&gt;



### addRowWithCount

    mixed Gems\Export\ExcelExport::addRowWithCount(array $row, $excelObject, $rowNumber)

Add a separate row to a file



* Visibility: **public**


#### Arguments
* $row **array** - &lt;p&gt;a row in the model&lt;/p&gt;
* $excelObject **mixed**
* $rowNumber **mixed**



### addRow

    mixed Gems\Export\ExportAbstract::addRow(array $row, \Gems\Export\file $file)

Add a separate row to a file



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $row **array** - &lt;p&gt;a row in the model&lt;/p&gt;
* $file **Gems\Export\file** - &lt;p&gt;The already opened file&lt;/p&gt;



### addFooter

    mixed Gems\Export\ExportAbstract::addFooter(string $filename)

Add a footer to a specific file



* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $filename **string** - &lt;p&gt;The temporary filename while the file is being written&lt;/p&gt;



### filterDateFormat

    mixed Gems\Export\ExportAbstract::filterDateFormat($value, $dateFormat, $columnName)





* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $value **mixed**
* $dateFormat **mixed**
* $columnName **mixed**



### getColumn

    mixed Gems\Export\ExcelExport::getColumn($x)





* Visibility: **protected**


#### Arguments
* $x **mixed**



### getColumnHeaders

    mixed Gems\Export\ExcelExport::getColumnHeaders()





* Visibility: **protected**




### preprocessModel

    mixed Gems\Export\ExportAbstract::preprocessModel()

Preprocess the model to add specific options



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### getLabeledColumns

    array Gems\Export\ExportAbstract::getLabeledColumns()

Returns an array of ordered columnnames that have a label



* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### addExport

    mixed Gems\Export\ExportAbstract::addExport(array $data, array $modelId)

Add an export command with specific details. Can be batched.



* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $data **array** - &lt;p&gt;Data submitted by export form&lt;/p&gt;
* $modelId **array** - &lt;p&gt;Model Id when multiple models are passed&lt;/p&gt;



### addFile

    mixed Gems\Export\ExportAbstract::addFile()

Creates a new file and adds it to the files array



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### addHeader

    mixed Gems\Export\ExportAbstract::addHeader(string $filename)

Add headers to a specific file



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $filename **string** - &lt;p&gt;The temporary filename while the file is being written&lt;/p&gt;



### cleanupName

    string Gems\Export\ExportAbstract::cleanupName(string $filename)

Clean a proposed filename up so it can be used correctly as a filename



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $filename **string** - &lt;p&gt;Proposed filename&lt;/p&gt;



### filterFormatFunction

    mixed Gems\Export\ExportAbstract::filterFormatFunction($value, $functionName)





* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $value **mixed**
* $functionName **mixed**



### filterHtml

    mixed Gems\Export\ExportAbstract::filterHtml($result)





* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $result **mixed**



### filterItemDisplay

    mixed Gems\Export\ExportAbstract::filterItemDisplay($value, $functionName)





* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $value **mixed**
* $functionName **mixed**



### filterMultiOptions

    mixed Gems\Export\ExportAbstract::filterMultiOptions($result, $multiOptions)





* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $result **mixed**
* $multiOptions **mixed**



### filterRow

    array Gems\Export\ExportAbstract::filterRow(array $row)

Filter the data in a row so that correct values are being used



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $row **array** - &lt;p&gt;a row in the model&lt;/p&gt;



### finalizeFiles

    \Gems\Export\File Gems\Export\ExportAbstract::finalizeFiles()

Finalizes the files stored in $this->files.

If it has 1 file, it will return that file, if it has more, it will return a zip containing all the files, named as the first file in the array.

* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### getFiles

    array Gems\Export\ExportAbstract::getFiles()

Returns the files array. It might be stored in the batch session or normal session.



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### getModel

    \MUtil_Model_ModelAbstract Gems\Export\ExportAbstract::getModel()

Get the model to export



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)




### getModelCount

    integer Gems\Export\ExportAbstract::getModelCount(array $filter)

Get the number of items in a specific model, using the models paginator



* Visibility: **protected**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $filter **array** - &lt;p&gt;Filter for the model&lt;/p&gt;



### setBatch

    mixed Gems\Export\ExportAbstract::setBatch(\Gems_Task_TaskRunnerBatch $batch)

Set the batch to be used by this source

Use $this->hasBatch to check for existence

* Visibility: **public**
* This method is defined by [Gems\Export\ExportAbstract](Gems-Export-ExportAbstract.md)


#### Arguments
* $batch **[Gems_Task_TaskRunnerBatch](Gems_Task_TaskRunnerBatch.md)**


