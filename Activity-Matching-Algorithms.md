# Steps to Process Activities and Engagement

## **Step 1: Determine Active Sub-Categories**

**Goal**:  
Filter out non-active domains to focus only on relevant subcategories for input.

**Function Call**:  
`activeSubCategories, allActivitiesInActiveSubCategories = determineActiveSubcategories(allActivitiesInSubCategories)`

**Sample Input**:  

All Activities in Subcategories: [ ['never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', '1-3TimesAYear', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never'], ['onceInThreeMonths', 'never', 'onceAMonth', 'never', 'never'], ['never', 'never', 'onceInThreeMonths', 'never', 'never'], ['onceInThreeMonths', 'never', 'never', 'never'], ['never', 'never', 'never'], ['never', 'twiceInThreeMonths', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never'] ]

**Sample Output**:  

Active Sub-Categories: ['Social Dining', 'Indoor Hobbies', 'Outdoor Hobbies', 'Browsing Online', 'Phone Calls', 'Meeting People', 'Texting People']

All Activities In Active Sub-Categories: [ ['never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', '1-3TimesAYear', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['onceInThreeMonths', 'never', 'onceAMonth', 'never', 'never'], ['never', 'never', 'onceInThreeMonths', 'never', 'never'], ['onceInThreeMonths', 'never', 'never', 'never'], ['never', 'twiceInThreeMonths', 'never', 'never'] ]

---

## **Step 2: Count Activities Per Sub-Category**

**Goal**:  
For each subcategory, normalize the data (e.g., convert "once a month" to `12/365` per year) and apply the score multiplier per category.

**Function Call**:  
`freqPerSubCategories = countActivitiesPerSubCategories(allActivitiesInActiveSubCategories, activeSubCategories)`

**Sample Input**:  

All Activities In Active Sub-Categories: [ ['never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', '1-3TimesAYear', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['never', 'never', 'never', 'never', 'never', 'never', 'onceInThreeMonths', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never', 'never'], ['onceInThreeMonths', 'never', 'onceAMonth', 'never', 'never'], ['never', 'never', 'onceInThreeMonths', 'never', 'never'], ['onceInThreeMonths', 'never', 'never', 'never'], ['never', 'twiceInThreeMonths', 'never', 'never'] ]

Active Sub-Categories: ['Social Dining', 'Indoor Hobbies', 'Outdoor Hobbies', 'Browsing Online', 'Phone Calls', 'Meeting People', 'Texting People']

**Sample Output**:  

Frequency per sub categories[ ['Meeting People', 0.008767123287671234], ['Outdoor Hobbies', 0.007671232876712329], ['Social Dining', 0.006575342465753424], ['Browsing Online', 0.004383561643835617], ['Phone Calls', 0.004383561643835617], ['Texting People', 0.004383561643835617], ['Indoor Hobbies', 0.0027397260273972603] ]

---

## **Step 3: Find Primary Sub-Category**

**Goal**:  
Identify the primary subcategory based on activity frequency.  

**Purpose**:  
This step is **not used** in the current build.

**Function Call**:  
`primarySubCategories, primarySubCategoriesFreq = findPrimarySubCategories(freqPerSubCategories)`

**Sample Input**:  

Frequency per sub categories[ ['Meeting People', 0.008767123287671234], ['Outdoor Hobbies', 0.007671232876712329], ['Social Dining', 0.006575342465753424], ['Browsing Online', 0.004383561643835617], ['Phone Calls', 0.004383561643835617], ['Texting People', 0.004383561643835617], ['Indoor Hobbies', 0.0027397260273972603] ]

**Sample Output**:  

Primary SubCategories: Meeting People

Primary SubCategories Frequency: 0.008767123287671234

## **Step 4: Determine Current Engagement Range**

**Goal**:  
Evaluate how social a person is and identify the subcategories and frequencies to prescribe.

**Purpose**:  
Generate the required subcategories and frequencies for output.

**Function Call**:  
`engagementScore, engagementRange, subCategories = determineCurrentEngagementRange(freqPerSubCategories, allSocClasDesires)`

**Sample Input**:  

Frequency per sub categories[ ['Meeting People', 0.008767123287671234], ['Outdoor Hobbies', 0.007671232876712329], ['Social Dining', 0.006575342465753424], ['Browsing Online', 0.004383561643835617], ['Phone Calls', 0.004383561643835617], ['Texting People', 0.004383561643835617], ['Indoor Hobbies', 0.0027397260273972603] ]

All social class desires['No', 'Yes', 'No', 'Yes', 'No', 'No', 'No', 'No', 'No', 'No', 'No']

**Sample Output**:  

Engagement Score: 0.0389041095890411

Engagement Range: Not Engaged

Sub Categories: [('Meeting People', 'Once a Month'), ('Outdoor Hobbies', 'Twice a Month'), ('Indoor Hobbies', 'Once a Week')]


## **Step 5: Map Subcategories to Activities**

**Goal**:  
Using the backend, retrieve all activities associated with the selected subcategories.

**Function Call**:  
`subCategoriesWActivities = getSubCategoriesActivities(subCategories)`

**Sample Input**:  

Sub Categories: [('Meeting People', 'Once a Month'), ('Outdoor Hobbies', 'Twice a Month'), ('Indoor Hobbies', 'Once a Week')]

**Sample Output**:  

Sub-categories with activities: {('Meeting People', 'Once a Month'): ['Meeting friends, family or acquaintances in person at home', 'Meeting friends, family or acquaintances in person at a friend or family members home', 'Meeting friends, family or acquaintances in person at a restaurant or cafe'], ('Outdoor Hobbies', 'Twice a Month'): ['Book Clubs', 'Knitting Clubs', 'Gardening Clubs', 'Attending Exercise or Fitness Classes (e.g., yoga, Tai Chi)', 'Gentle Exercise Classes', 'Walking Groups', 'Walking Alone or With a Pet', 'Chair Exercises for Limited Mobility', 'Dancing Sessions with Music from Their Era', 'Attending Music Concerts or Performances', 'Theater or Movie Outings', 'Attending Community Center Classes (art, music, languages)', 'Trips to Museums or Art Galleries', 'Outdoor Photography Excursions', 'Dining Out (restaurants, cafes, etc.)', 'Participating in Group Travel or Day Trips', 'Short Bike Ride', 'Art and Craft Workshops', 'Educational Talks and Lectures'], ('Indoor Hobbies', 'Once a Week'): ['Reading Books or Magazines', 'Knitting or Crocheting', 'Gardening Indoors', 'Listening to Music', 'Watching Movies or TV Shows', 'Playing Puzzles or Games', 'Crafting', 'Painting', 'Cooking or Baking', 'Photography', 'Writing (journals, blogs, etc.)', 'Brain Games and Memory Exercises', 'Meditation and Relaxation Sessions', 'Indoor Bowling or Golf Putting', 'Learning New Skills (e.g., Technology)', 'Exercising at Home (yoga, weights, etc.)']}

