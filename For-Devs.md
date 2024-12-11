## How to Add a New Page

To add a new page, follow these steps:

1. **Route**: Add a new route in `app.py`:
    ```python
    @app.route('/desiredURL')
    def page_name():
        return render_template('desiredPage.html')
    ```
    - Replace `/desiredURL` with your desired URL.
    - Replace `desiredPage.html` with the name of your desired HTML page.

## How to Delete a Question

### Frontend:
1. Open `Questionnaire.py` and search (Control/Command + F) for the question you want to delete.
2. Delete the prompt and response portion.

### Backend:
1. Find the corresponding `name` value in the HTML for the question. For example:
    ```html
    <div class="form-group">
        <label class="section-title" for="activityPreference">11. What is your activity location preference?</label>
        <select id="activityPreference" name="activityPreference" required>
            <option value="online">Online</option>
            <option value="in-person">In-person</option>
            <option value="noPreference">No preference</option>
        </select>
    </div>
    ```
    In this example, the `name` value is `"activityPreference"`.

2. In `app.py`, search for `activityPreference` and remove the related backend logic:
    ```python
    activity_preferences = request.form.getlist('activityPreference')
    ```
    - Find where the value is being assigned and remove any code referencing it.

## How to Add a Question (Demographic)

### Frontend:
1. Find a similar question in the HTML and copy-paste it into the desired location.
    ```html
    <div class="form-group">
        <label class="section-title" for="activityPreference">11. What is your activity location preference?</label>
        <select id="activityPreference" name="activityPreference" required>
            <option value="online">Online</option>
            <option value="in-person">In-person</option>
            <option value="noPreference">No preference</option>
        </select>
    </div>
    ```
2. Update the `for`, `name`, `id`, and `value` attributes.
3. Modify the question prompt and possible response values.

### Backend:
1. Add a line in `app.py` to handle the new question. For example:
    ```python
    activity_preferences = request.form.getlist('activityPreference')
    ```
2. Ensure the backend captures the value from the frontend by matching the `name` attribute in the HTML form.


How to add a new Question (Social Classifier) 

Front-end : Copy and Paste from another Social Classifier Question, change the prompt, value, answers, etc. from questionnaire.html

Backend :

1. Get the value of the "a" section 
    socClas11aEssential = request.form.get('socClas11aEssential')  

and add a print statement 
    print(f"11a. Essential: {socClas11aEssential or 'Not provided'}")


2. 

