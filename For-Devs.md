# How-To Guide for Managing Pages, Questions, and Activities

This guide provides step-by-step instructions for modifying your project, including adding and deleting pages, questions, and activities. 

---

## Adding a New Page

### Steps:
1. **Define the Route in `app.py`**:
    ```python
    @app.route('/desiredURL')
    def page_name():
        return render_template('desiredPage.html')
    ```
    - Replace `/desiredURL` with the new URL (e.g., `/about`).
    - Replace `desiredPage.html` with the name of the corresponding HTML file.
    - Replace `page_name` with the function name that matches your page's purpose.

2. **Create the HTML File**:
   - Place the new HTML file (e.g., `desiredPage.html`) in your `templates` directory.

---

## Deleting a Question

### **Frontend**:
1. Open `Questionnaire.py` or `questionnaire.html`.
2. Use **Control/Command + F** to locate the question you want to delete.
3. Remove the prompt and associated response HTML. Example:
    ```html
    <div class="form-group">
        <label for="activityPreference">11. What is your activity location preference?</label>
        <select id="activityPreference" name="activityPreference">
            <option value="online">Online</option>
            <option value="in-person">In-person</option>
            <option value="noPreference">No preference</option>
        </select>
    </div>
    ```

### **Backend**:
1. Identify the `name` value of the question (e.g., `activityPreference`) in the HTML.
2. Search for this value in `app.py`:
    ```python
    activity_preferences = request.form.getlist('activityPreference')
    ```
3. Remove all backend logic related to this value.

---

## Adding a New Question (Demographic)

### **Frontend**:
1. Locate a similar question in `questionnaire.html` and copy-paste it.
2. Modify attributes like:
    - `id`
    - `name`
    - Response values (`<option>` or `<input>` values).
3. Example:
    ```html
    <div class="form-group">
        <label for="newQuestion">12. What is your preferred time of day for activities?</label>
        <select id="newQuestion" name="newQuestion">
            <option value="morning">Morning</option>
            <option value="afternoon">Afternoon</option>
            <option value="evening">Evening</option>
        </select>
    </div>
    ```

### **Backend**:
1. Add logic in `app.py` to handle the new question:
    ```python
    preferred_time = request.form.get('newQuestion')
    ```
2. Ensure the `name` in the HTML matches the backend key (`newQuestion`).

---

## Adding a New Question (Social Classifier)

### **Frontend**:
1. Copy an existing social classifier question in `questionnaire.html`:
    ```html
    <div class="form-group">
        <label for="socClas11aEssential">11a. How essential is this activity?</label>
        <input type="text" id="socClas11aEssential" name="socClas11aEssential">
    </div>
    ```
2. Modify the prompt, `id`, `name`, and input values as needed.

### **Backend**:
1. Capture the value in `app.py`:
    ```python
    socClas11aEssential = request.form.get('socClas11aEssential')
    print(f"11a. Essential: {socClas11aEssential or 'Not provided'}")
    ```
2. Add this value to `allSocClasDesires`:
    ```python
    allSocClasDesires = [
        socClas1aEatWOthers,
        socClas2aHobbiesInside,
        # Other questions...
        socClas11aEssential,
    ]
    ```
3. Update related variables in `algo.py`:
    - **SubCategoriesMap** (add "Essential Activities" twice):
      ```python
      SubCategoriesMap = [
          "Social Dining",
          # Other categories...
          "Essential Activities",
      ]
      ```
    - **Normalized Scores** in `countActivitiesPerSubCategories`:
      ```python
      subCatNormalizedScore = {
          # Other categories...
          "Essential Activities": 0.3,
      }
      ```
    - **Add to Engagement Logic**:
      ```python
      socClas11aEssential = allSocClasDesires[10]
      ```

---

## Adding a New Activity

### **Steps**:
1. Open `activities.json`.
2. Add a new entry with these keys:
   - `"Activity Number"`: Unique identifier (e.g., `"A11"`).
   - `"Activity"`: Name of the activity (e.g., `"Knitting or Crocheting"`).
   - `"Category"`: Either `"Social"` or `"Solitary"`.
   - `"Sub-Category"`: One of the predefined subcategories (e.g., `"Indoor Hobbies"`).

Adding an extra field at the moment won't affect the program at the current moment


### **Example**:
```json
{
    "Activity Number": "A11",
    "Activity": "Yoga",
    "Category": "Solitary",
    "Sub-Category": "Indoor Hobbies"
}

