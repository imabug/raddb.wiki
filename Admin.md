# RadDB Administration and Maintenance

Many administrative and maintenance tasks for the equipment data base can be performed from the command line using [Laravel](https://laravel.com/) [Artisan](https://laravel.com/docs/10.x/artisan) commands.  All of the available artisan commands can be displayed by using `php artisan list`.

Artisan commands specifically used for administering RadDB are listed below

## Lookup tables

* [lut:add](https://github.com/imabug/raddb/wiki/lut_add) - Add a new entry to one of the lookup tables.
* [lut:delete](https://github.com/imabug/raddb/wiki/lut_del) - Delete an entry from one of the lookup tables.
* [lut:edit](https://github.com/imabug/raddb/wiki/lut_edit) - Edit an entry in one of the lookup tables.
* [lut:list](https://github.com/imabug/raddb/wiki/lut_list) - List the entries from one of the lookup tables.

## Machines

* [machine:add](https://github.com/imabug/raddb/wiki/machine_add) - Add a new machine to the database.
* [machine:edit](https://github.com/imabug/raddb/wiki/machine_edit) - Edit a machine in the database.

## Surveys

* [survey:add](https://github.com/imabug/raddb/wiki/survey_add) - Add a new survey for a machine.
* [surveyreport:add](https://github.com/imabug/raddb/wiki/surveyrep_add) - Upload a survey report to the database.

## Tubes

* [tube:add](https://github.com/imabug/raddb/wiki/tube_add) - Add a new x-ray tube for a machine.
* [tube:edit](https://github.com/imabug/raddb/wiki/tube_edit) - Edit an x-ray tube.

## Data import

* [import:gendata](https://github.com/imabug/raddb/wiki/import_gendata) - Import generator data from a spreadsheet.
* [ import:survey](https://github.com/imabug/raddb/wiki/import_survey) - Import survey reports into the database.