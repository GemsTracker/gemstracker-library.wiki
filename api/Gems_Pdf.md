Gems_Pdf
===============

Gems standaard Pdf utility functions




* Class name: Gems_Pdf
* Namespace: 
* Parent class: [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)





Properties
----------


### $db

    protected \Zend_Db_Adapter_Abstract $db





* Visibility: **protected**


### $_pdfExportCommand

    protected string $_pdfExportCommand = ""





* Visibility: **protected**


### $pageFont

    protected string $pageFont = \Zend_Pdf_Font::FONT_COURIER

Pdf font for token



* Visibility: **protected**


### $pageFontSize

    protected integer $pageFontSize = 12

Font size for token



* Visibility: **protected**


### $pageX

    protected integer $pageX = 10

Horizontal position of token



* Visibility: **protected**


### $pageXfromLeft

    protected boolean $pageXfromLeft = true

Is the horizontal position in pixel from left or right of page



* Visibility: **protected**


### $pageY

    protected integer $pageY = 20

Vertical position of token



* Visibility: **protected**


### $pageYfromTop

    protected boolean $pageYfromTop = true

Is the vertical position in pixel from top or bottom of page



* Visibility: **protected**


### $project

    protected \Gems_Project_ProjectSettings $project





* Visibility: **protected**


### $translate

    protected \Zend_Translate $translate





* Visibility: **protected**


Methods
-------


### afterRegistry

    void Gems_Pdf::afterRegistry()

Called after the check that all required registry values
have been set correctly has run.



* Visibility: **public**




### addTokenToDocument

    mixed Gems_Pdf::addTokenToDocument(\Zend_Pdf $pdf, string $tokenId, integer $surveyId)

Add the token to every page of a pdf



* Visibility: **protected**


#### Arguments
* $pdf **Zend_Pdf**
* $tokenId **string**
* $surveyId **integer**



### addTokenToPage

    mixed Gems_Pdf::addTokenToPage(\Zend_Pdf_Page $page, string $tokenId)

Add the token to a pdf page



* Visibility: **protected**


#### Arguments
* $page **Zend_Pdf_Page**
* $tokenId **string**



### echoPdf

    mixed Gems_Pdf::echoPdf(\Zend_Pdf $pdf, string $filename, boolean $download, boolean $exit)

Echos the pdf as output with the specified filename.

When download is true the file is returned as a download link,
otherwise the pdf is shown in the browser.

* Visibility: **protected**


#### Arguments
* $pdf **Zend_Pdf**
* $filename **string**
* $download **boolean**
* $exit **boolean** - &lt;p&gt;Should the application stop running after output&lt;/p&gt;



### echoPdfContent

    mixed Gems_Pdf::echoPdfContent(string $content, string $filename, boolean $download)

Output the pdf with the right headers.



* Visibility: **public**


#### Arguments
* $content **string** - &lt;p&gt;The content to echo&lt;/p&gt;
* $filename **string** - &lt;p&gt;The filename as reported to the downloader&lt;/p&gt;
* $download **boolean** - &lt;p&gt;Download to file or when false: show in browser&lt;/p&gt;



### echoPdfBySurveyId

    mixed Gems_Pdf::echoPdfBySurveyId($surveyId)

Reads the survey pdf and outputs the result (without token id's etc.

.

* Visibility: **public**


#### Arguments
* $surveyId **mixed**



### echoPdfByTokenId

    mixed Gems_Pdf::echoPdfByTokenId(string $tokenId)

Reads the survey pdf belonging to this token, puts the token id
on de pages and outputs the result.



* Visibility: **public**


#### Arguments
* $tokenId **string**



### getSurveyPdf

    \Zend_Pdf Gems_Pdf::getSurveyPdf(integer $surveyId)





* Visibility: **protected**


#### Arguments
* $surveyId **integer**



### getSurveysDir

    string Gems_Pdf::getSurveysDir()

Returns (and optionally creates) the directory where the surveys
are stored.

Used by the Survey Controller when uploading surveys.

* Visibility: **public**




### getUploadDir

    string Gems_Pdf::getUploadDir(string $subdir)

Return upload directory, optionally with specified sub directory.

You can overrule this function to specify your own directory.

* Visibility: **public**


#### Arguments
* $subdir **string** - &lt;p&gt;Optional sub-directory, when starting with / or x:\ only $subdir is used. Function creates subdirectory if it does not exist.&lt;/p&gt;



### throwLastError

    string Gems_Pdf::throwLastError($msg)

Rename existing file.



* Visibility: **protected**


#### Arguments
* $msg **mixed**



### convertFromHtml

    string Gems_Pdf::convertFromHtml(string $content)

Calls the PDF convertor (wkhtmltopdf / phantom.js) to convert HTML to PDF



* Visibility: **public**


#### Arguments
* $content **string** - &lt;p&gt;The HTML source&lt;/p&gt;



### hasPdfExport

    boolean Gems_Pdf::hasPdfExport()





* Visibility: **public**




### __get

    Callable Gems_Registry_TargetAbstract::__get(string $name)

Returns a callable if a method is called as a variable



* Visibility: **public**
* This method is defined by [Gems_Registry_TargetAbstract](Gems_Registry_TargetAbstract.md)


#### Arguments
* $name **string**


