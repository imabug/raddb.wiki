# Machine Detail page

The Machine detail page shows all of the information for a specific machine stored by the application. From this page, the entire testing history for a unit can be seen.

## Machine information
The machine information section shows the identifying information for a particular machine:
* Model
* Serial number
* Vendor site ID
* Location/Room number
* Manufacture/Install dates
* Age
* Status
* Notes

![Machine information section](https://github.com/imabug/raddb/blob/main/docs/images/MachineInfo.gif)

The edit button (pencil icon) opens the [Edit machine](https://github.com/imabug/raddb/wiki/EditMachine) page allowing changes to be made to the machine information. The delete button (red X button) marks the machine and any associated x-ray tubes as deleted in the database.

## Tube information
The x-ray tube information lists the active x-ray tubes associated with the machine:
* Housing manufacturer, model, serial number
* Insert manufacturer, model, serial number
* Focal spot sizes
* Manufacture date and age
* Notes

![X-ray tube information section](https://github.com/imabug/raddb/blob/main/docs/images/TubeInfo.gif)

The edit button (pencil icon) opens the [Edit x-ray tube](https://github.com/imabug/raddb/wiki/EditTube) page allowing changes to be made to the x-ray tube information. The delete button (red X button) marks the x-ray tubes as deleted in the database.

The [Add x-ray tube](https://github.com/imabug/raddb/wiki/AddTube) link opens a page allowing a new x-ray tube for the machine to be added.

## Operational notes
The Operational notes section shows any operational notes for the machine. These are typically notes specific to a machine, such as operating instructions, special instructions or any other notes for the machine.

![Operational notes section](https://github.com/imabug/raddb/blob/main/docs/images/OpNotes.gif)

The [Add operational note](https://github.com/imabug/raddb/wiki/AddOpNote) link opens a page allowing a new operational note for the machine to be added.

## Surveys
The Surveys section shows a list of all the surveys performed on the machine.

![Survey information section](https://github.com/imabug/raddb/blob/main/docs/images/SurveyInfo.gif)

In the Survey Report column, a file icon ![file-earmark glyph](https://github.com/imabug/raddb/blob/main/docs/images/file-earmark.png) is shown if a survey report has been stored in the database. Clicking on the icon will open or download the report (a PDF file).

## Recommendations
The survey recommendations section shows all of the recommendations stored in the database. 

![Survey recommendations section](https://github.com/imabug/raddb/blob/main/docs/images/MachineInfo_03.gif)

A resolved survey recommendation is indicated by a checkmark in the Resolved column.

In the Service Report column, a report icon ![Report icon](https://github.com/imabug/raddb/blob/main/docs/images/ReportIcon.gif) is shown if a service report has been stored in the database. Clicking on the icon will open the service report (a PDF file) in a separate browser window.