# Survey Status

The Survey Status dashboard shows a grid of all the equipment tracked in the database, grouped by modality, and the most recent test date for the unit.

![Survey status page](https://github.com/imabug/raddb/blob/master/docs/images/SurveyStatus.gif)

The background colour of the test date shown for each unit is colour coded according to when the next testing needs to occur. Colour codes are based on the number of days between the current date and the unit's most recent test date.

* Green - Unit is up to date with testing. Most recent test date is within one calendar year of the current date
* Light blue - Unit is due for testing within 30 days
* Yellow - Unit is overdue for testing, but still within 13 months
* Pink - Unit is overdue for testing by more than 13 months
* Dark blue - Unit has been schedule for testing, but hasn't been tested yet.

![Survey status colour legend](https://github.com/imabug/raddb/blob/master/docs/images/SurveyStatusLegend.gif)