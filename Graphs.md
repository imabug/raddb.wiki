# Survey Graphs

Several graphs provide a visual representation of the surveys tracked in the database.

The charts are generated using the [Google Charts API](https://developers.google.com/chart) based on test dates stored in the database. All tests are counted, including equipment calibrations. Since the amount of equipment calibration related tests is relatively small compared to the total amount of equipment, the effect of including equipment calibrations is negligible.

## Survey Count
The Survey Count Graphs page shows a set of column charts of the equipment tests tracked by the application.

![Survey graphs page](https://github.com/imabug/raddb/blob/main/docs/images/SurveyGraphs.gif)

The first graph shows the total number of tests in each year for all the tests tracked in the application.

![Number of surveys per year bar chart](https://github.com/imabug/raddb/blob/main/docs/images/SurveyGraphsAllYears.gif)

The following bar charts show the number of tests per month for each year of tests tracked in the application.

![Number of surveys per month bar charts](https://github.com/imabug/raddb/blob/main/docs/images/SurveyGraphsMonthCounts.gif)

## Survey Calendar Chart

The Daily Survey Count Calendar uses the [Google Calendar Chart](https://developers.google.com/chart/interactive/docs/gallery/calendar) to illustrate the number of surveys tracked on a daily basis throughout the year.  The shading in each cell represents the number of surveys performed on that day, with darker shades indicating a higher number of surveys.

![Daily survey count calendar chart](https://github.com/imabug/raddb/blob/main/docs/images/SurveyGraphCalendar.gif)

## Survey Category Chart

The Survey Category chart uses the [Google Pie Chart](https://developers.google.com/chart/interactive/docs/gallery/piechart) to illustrate the number of surveys performed by survey type (Routine Compliance, Major service check, Acceptance, etc).

![Survey category chart](https://github.com/imabug/raddb/blob/main/docs/images/SurveyGraphCategory.gif)
