# surveyreport:add

## Name

surveyreport:add - Artisan command used to upload a survey report to the database.

## Synopsis

`php artisan surveyreport:add [surveyID] [report_file]`

## Description

This artisan command is used to upload a survey report (PDF) for a particular survey ID.  `[surveyID]` and `[report_file]` are required arguments.  

`[surveyID]` is the survey ID that the uploaded survey report will be associated with.  

`[report_file]` is the file name of the PDF file to be uploaded.  The file name should be provided with the relative or absolute path of the file (i.e. `./report_file.pdf` or `/path/to/report_file.pdf`.  The maximum size PDF file that can be uploaded is limited to the <code>post_max_size</code> and <code>upload_max_filesize</code> values set in the server's <code>php.ini</code> file.
