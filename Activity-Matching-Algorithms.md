1. Only the details specified from the Social Classifer questions are factored into the result. 
2. By default, all activities are "Never" and the user desires to partipcate in all activities

Step 1. Determine Active Sub-Categories 

Goal: The purpose of this step is to remove non-active domains which should be ignored for input. 

Step Call
activeSubCategories,allActivitiesInActiveSubCategories  = determineActiveSubcategories(allActivitiesInSubCategories)

Sample Input - 
Sample Output - 

Step 2. Determine Active Sub-Categories 

Step Call

freqPerSubCategories = countActivitiesPerSubCategories(allActivitiesInActiveSubCategories, activeSubCategories)

Goal: For each subcatoegory, normalized the data (ig, convert once a month to 12/365 per year) and apply the score multipler per category 
Sample Input - 
Sample Output - 


Step 3. Find Primary Subcategory 

Goal: Get the primary subcategory 
Purpose: Unused in the current Build 

Call:
    primarySubCategories, primarySubCategoriesFreq = findPrimarySubCategories(freqPerSubCategories)

