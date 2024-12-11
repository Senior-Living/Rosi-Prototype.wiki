## File Structure

### Static/Images
- Images must be stored in the **Static** folder for Flask.

### storageFiles
- **activities.json**: Contains the list of activities (currently used).
  - `ActivityNumber`: Primary Key (currently unused).
  - `Activity`: Describes the activity in human-readable language.
  - `Category`: Indicates if the activity is Social or Solitary (currently unused).
  - `Sub Category`: One of the 11 predefined categories for activities.

- **users.json**: Currently unused.

### Templates
Contains the HTML front-end files:

- **addActivity.html**: Not updated or functional.
- **questionnaire.html**: 
  - Displayed after the user selects that they want a prescription.
  - Contains the user demographic questionnaire and the social questionnaire.
  
- **selectActivities.html**: 
  - Routed here after the user has filled out the questionnaire.
  - Allows the user to select activities from available options.

- **endPrescriptionPage.html**: 
  - Displays the final prescription with selected activities.

### app.py
- Contains the routing functions for the application.

### algo.py
- Contains the backend algorithms, implementing the 5-step process for determining subcategories and frequency for the next steps.

### Requirements.txt
- Lists the packages required to run the application in an environment.
