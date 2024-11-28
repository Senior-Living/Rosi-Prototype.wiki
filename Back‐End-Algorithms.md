### How the Dominant Subcategories Are Selected

For each subcategory, the activities are normalized (e.g., once a month = 12/365) and then summed. Additionally, each subcategory is given a multiplier based on its social engagement level:
- **Volunteering** is assigned a multiplier of **1.0** (highly engaging).
- **Testing People** is assigned a multiplier of **0.2** (low engagement).

---

### How the Primary Subcategory Is Selected

The primary subcategory is selected by identifying the one with the highest value after applying normalization and the engagement multiplier.

---

### How the Current Engagement Range Is Calculated

The engagement range is calculated by summing the scores of all subcategories. Based on the total score, it will be placed into a specific engagement range.

---

### What Do the Engagement Ranges Mean?

Not Engaged - 
Mildy Engaged - 
Moderately Engaged - 
Highly Engaged - 
Very Highly Engaged - 

---


### How Do the Ranges Affect Which Subcategories Are Provided?

The values are hardcoded and expertly selected, determining which subcategories are displayed based on the calculated engagement range.

---

### Where Do the Activities Associated with the Subcategory Come From?

The activities are currently sourced from the `Activities.json` file. Editing this file will modify the activities associated with each subcategory, potentially changing what is prescribed.


