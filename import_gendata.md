# import:gendata

## Name

import:gendata - Artisan command used to extract generator test data from a spreadsheet and insert it into the database.

## Synopsis

`php artisan import:gendata [file]`

## Description

This Artisan command is used to extract generator test data from an Excel spreadsheet specified by `[file]`.  `[file]` can be specified using either a relative or absolute path (i.e. `./file.xlsx` or `/path/to/file.xlsx`.

The generator data is extracted from a specific location in the spreadsheet and a specific format is expected.  If the format or location of the data block that contains the generator test data is changed, this command will probably fail or produce incorrect/garbage results.