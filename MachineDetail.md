The Machine detail page shows all of the information for a specific machine stored by the application. From this page, the entire testing history for a unit can be seen.

### Machine information
The machine information section shows the identifying information for a particular machine:
* Model
* Serial number
* Vendor site ID
* Location/Room number
* Manufacture/Install dates
* Age
* Status
* Notes

![Machine information section](https://github.com/imabug/raddb/blob/master/docs/images/MachineInfo.gif)

If a user is logged in, edit/delete buttons ![Edit/delete buttons](https://github.com/imabug/raddb/blob/master/docs/images/EditDeleteButtons.gif) are shown. The edit button (pencil icon) opens the [Edit machine](https://github.com/imabug/raddb/wiki/EditMachine) page allowing changes to be made to the machine information. The delete button (red X button) marks the machine and any associated x-ray tubes as deleted in the database.

### Tube information
The x-ray tube information lists the active x-ray tubes associated with the machine:
* Housing manufacturer, model, serial number
* Insert manufacturer, model, serial number
* Focal spot sizes
* Manufacture date and age
* Notes

![X-ray tube information section](https://github.com/imabug/raddb/blob/master/docs/images/TubeInfo.gif)

If a user is logged in, edit/delete buttons ![Edit/delete buttons](https://github.com/imabug/raddb/blob/master/docs/images/EditDeleteButtons.gif) are shown. The edit button (pencil icon) opens the [Edit x-ray tube](https://github.com/imabug/raddb/wiki/EditTube) page allowing changes to be made to the x-ray tube information. The delete button (red X button) marks the x-ray tubes as deleted in the database.

An "Add x-ray tube" link is also shown for logged in users. Clicking the link opens the [Add x-ray tube](https://github.com/imabug/raddb/wiki/AddTube) page allowing a new x-ray tube for the machine to be added.

### Operational notes
The Operational notes section shows any operational notes for the machine. These are typically notes specific to a machine, such as operating instructions, special instructions or any other notes for the machine.

![Operational notes section](https://github.com/imabug/raddb/blob/master/docs/images/OpNotes.gif)

If a user is logged in, an [Add operational note](https://github.com/imabug/raddb/wiki/AddOpNote) link is shown. Clicking on the link opens a page allowing a new operational note for the machine to be added.

### Survey information
The survey information section shows a list of all the surveys performed on the machine.

![Survey information section](https://github.com/imabug/raddb/blob/master/docs/images/SurveyInfo.gif)

Clicking on the survey ID will open the [recommendations page](https://github.com/imabug/raddb/wiki/RecommendationListing) showing any recommendations stored for that survey.

In the Survey Report column, a report icon ![Report icon](https://github.com/imabug/raddb/blob/master/docs/images/ReportIcon.gif) is shown if a survey report has been stored in the database. Clicking on the icon will open the report (a PDF file) in a separate browser window.

### Recommendations
The survey recommendations section shows all of the recommendations stored in the database. 

![Survey recommendations section](https://github.com/imabug/raddb/blob/master/docs/images/MachineInfo_03.gif)

Clicking on the survey ID will open the [recommendations page](https://github.com/imabug/raddb/wiki/RecommendationListing) showing any recommendations stored for that survey.

A resolved survey recommendation is indicated by a checkmark in the Resolved column.

In the Service Report column, a report icon ![Report icon](https://github.com/imabug/raddb/blob/master/docs/images/ReportIcon.gif) is shown if a service report has been stored in the database. Clicking on the icon will open the service report (a PDF file) in a separate browser window.