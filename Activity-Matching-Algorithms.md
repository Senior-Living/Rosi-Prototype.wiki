# Steps to Process Activities and Engagement

## **Step 1: Determine Active Sub-Categories**

**Goal**:  
Filter out non-active domains to focus only on relevant subcategories for input.

**Function Call**:  
`activeSubCategories, allActivitiesInActiveSubCategories = determineActiveSubcategories(allActivitiesInSubCategories)`

**Sample Input**:  
_Provide sample input here_

**Sample Output**:  
_Provide sample output here_

---

## **Step 2: Count Activities Per Sub-Category**

**Goal**:  
For each subcategory, normalize the data (e.g., convert "once a month" to `12/365` per year) and apply the score multiplier per category.

**Function Call**:  
`freqPerSubCategories = countActivitiesPerSubCategories(allActivitiesInActiveSubCategories, activeSubCategories)`

**Sample Input**:  
_Provide sample input here_

**Sample Output**:  
_Provide sample output here_

---

## **Step 3: Find Primary Sub-Category**

**Goal**:  
Identify the primary subcategory based on activity frequency.  

**Purpose**:  
This step is **not used** in the current build.

**Function Call**:  
`primarySubCategories, primarySubCategoriesFreq = findPrimarySubCategories(freqPerSubCategories)`

**Sample Input**:  
_Provide sample input here_

**Sample Output**:  
_Provide sample output here_

---

## **Step 4: Determine Current Engagement Range**

**Goal**:  
Evaluate how social a person is and identify the subcategories and frequencies to prescribe.

**Purpose**:  
Generate the required subcategories and frequencies for output.

**Function Call**:  
`engagementScore, engagementRange, subCategories = determineCurrentEngagementRange(freqPerSubCategories, allSocClasDesires)`

**Sample Input**:  
_Provide sample input here_

**Sample Output**:  
_Provide sample output here_

---

## **Step 5: Map Subcategories to Activities**

**Goal**:  
Using the backend, retrieve all activities associated with the selected subcategories.

**Function Call**:  
`subCategoriesWActivities = getSubCategoriesActivities(subCategories)`

**Sample Input**:  
_Provide sample input here_

**Sample Output**:  
_Provide sample output here_
