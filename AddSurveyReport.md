The Add survey report form is used to add a survey report for a survey. The file selected for upload must be a PDF file. An error will be returned if any other file is uploaded.

![Add survey report page](https://github.com/imabug/raddb/blob/master/docs/images/AddSurveyReport.gif)

The survey report is stored on the server in the `/storage/app/public/SurveyReports` folder of the application. The uploaded file is given a unique ID for the file name and the path to the file is stored in the database. 

A survey with an associated survey report is indicated by a  icon.