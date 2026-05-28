# survey:cancel

## Name

survey:cancel - Artisan command to cancel a scheduled survey in the database.

## Synopsis

`php artisan survey:cancel`

## Description

This command is used to cancel a scheduled for a machine.  The command will prompt for a `[surveyID]`.  If `[surveyID]` exists in the database, it will be marked deleted.  If the survey is not found in the database, an error message will be returned.