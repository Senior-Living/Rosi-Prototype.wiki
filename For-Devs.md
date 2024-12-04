File Structure 

Static/Images 

- Images, must be in the Static folder for Flask

storageFiles 

-activities.json has the activities (used)

ActivityNumber - Primary Key, unused
Activity - Human English used to explain the activity 
Category - Social or Solitary (unused)
Sub Category - One of the 11 categories for activities 

-users.json is unused 

Templates 
- Has the HTML Front end Files

addActivity.html
- Not Updated / Functional

questionnaire.html 
- Selected after user selected that they want a prescription 
- Has the user demographic questionnaire and the social questionnaire 

selectActivities.html
- routed here after user has filled out the questionnaire.html
- User gets to select their activities from the given options 

endPrescriptionPage.html
- Has the final prescription listed 


app.py 

- Has Routing Functions 

algo.py

- Has Backend Algos which provide the 5 Step Process for getting the sub categories / freq for the next steps. 

Requirements.txt
- Has the list of packages which need to be install prior to running i an environment