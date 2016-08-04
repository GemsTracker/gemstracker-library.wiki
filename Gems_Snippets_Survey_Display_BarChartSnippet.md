Gems_Snippets_Survey_Display_BarChartSnippet
===============

The BarChart snippet provides a single dimension barchart based on one question_code for all surveys using a specific survey_code

Options are:
     $min / $max             for min and max values for the chart
     $showButtons            show buttons underneath the chart for cancel / print
     $showHeaders            show a header for the overview (chart always has a header)
     $question_code          single question code or array of questioncodes to get a grouped barchart
     $survey_code


* Class name: Gems_Snippets_Survey_Display_BarChartSnippet
* Namespace: 
* Parent class: MUtil_Snippets_SnippetAbstract





Properties
----------


### $showButtons

    protected boolean $showButtons = true

Switch to put the display of the cancel and print buttons.



* Visibility: **protected**


### $showHeaders

    protected boolean $showHeaders = true

Switch to put the display of the headers on or off



* Visibility: **protected**


### $max

    protected integer $max = 100

The maximum value



* Visibility: **protected**


### $min

    protected integer $min

Minimum value



* Visibility: **protected**


### $question_code

    public string $question_code = null

The question code to use for the chart



* Visibility: **public**


### $question_text

    public string $question_text = null

The question text to use for the chart



* Visibility: **public**


### $survey_code

    public string $survey_code = null

The survey code to select on



* Visibility: **public**


### $loader

    public \Gems_Loader $loader





* Visibility: **public**


### $request

    public \Zend_Controller_Request_Abstract $request





* Visibility: **public**


### $data

    public mixed $data





* Visibility: **public**


### $rulers

    public array $rulers = array()

Array of rulers, defaults to each 10% a ruler

percentage (0-100)
value      (between min/max)
class       positive/negative for green/red color

* Visibility: **public**


### $grid

    public boolean $grid = true

Show gridlines every 10%



* Visibility: **public**


### $token

    public \Gems_Tracker_Token $token





* Visibility: **public**


Methods
-------


### doRulers

    mixed Gems_Snippets_Survey_Display_BarChartSnippet::doRulers($chart)





* Visibility: **protected**


#### Arguments
* $chart **mixed**



### getChart

    mixed Gems_Snippets_Survey_Display_BarChartSnippet::getChart()





* Visibility: **public**




### getHtmlOutput

    \type Gems_Snippets_Survey_Display_BarChartSnippet::getHtmlOutput(\Zend_View_Abstract $view)

Copied from parent, but insert chart instead of table after commented out part



* Visibility: **public**


#### Arguments
* $view **Zend_View_Abstract**



### afterRegistry

    mixed Gems_Snippets_Survey_Display_BarChartSnippet::afterRegistry()





* Visibility: **public**




### getPercentage

    float Gems_Snippets_Survey_Display_BarChartSnippet::getPercentage(\number $value)

Return the percentage in the range between min and max for this chart



* Visibility: **private**


#### Arguments
* $value **number**


