The Add survey report form is used to add a survey report for a survey. The file selected for upload must be a PDF file. An error will be returned if any other file is uploaded.

![Add survey report page](https://github.com/imabug/raddb/blob/main/docs/images/AddSurveyReport.gif)

Report storage is handled by the [Spatie laravel-medialibrary](https://github.com/spatie/laravel-medialibrary) package.  The survey report is stored on the server in the `/storage/app/public/SurveyReports` folder of the application.

A survey with an associated survey report is indicated by a [file](https://github.com/imabug/raddb/blob/main/resources/views/components/glyphs/file-earmark.blade.php) icon.