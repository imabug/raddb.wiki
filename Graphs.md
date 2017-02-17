# Survey Graphs

The Survey graphs page shows a set of bar charts of the equipment tests tracked by the application.

![Survey graphs page](https://github.com/imabug/raddb/blob/master/docs/images/SurveyGraphs.gif)

The first graph shows the total number of tests in each year for all the tests tracked in the application.

![Number of surveys per year bar chart](https://github.com/imabug/raddb/blob/master/docs/images/SurveyGraphsAllYears.gif)

The following bar charts show the number of tests per month for each year of tests tracked in the application.

![Number of surveys per month bar charts](https://github.com/imabug/raddb/blob/master/docs/images/SurveyGraphsMonthCounts.gif)

The bar charts are generated using the Google Charts API based on test dates stored in the database. All tests are counted, including equipment calibrations. Since the amount of equipment calibration related tests is relatively small compared to the total amount of equipment, the effect of including equipment calibrations is negligible.