# How-To Guide for Managing Pages and Questions

## Adding a New Page

1. **Route**: Add a new route in `app.py`:
    ```python
    @app.route('/desiredURL')
    def page_name():
        return render_template('desiredPage.html')
    ```
    - Replace `/desiredURL` with the desired URL.
    - Replace `desiredPage.html` with the name of the desired HTML page.

---

## Deleting a Question

### Frontend:
1. Open `Questionnaire.py` and search for the question using Control/Command + F.
2. Delete the prompt and response portion for the question.

### Backend:
1. Identify the `name` value of the question in the HTML. Example:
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
    - The `name` value here is `"activityPreference"`.

2. Search for `"activityPreference"` in `app.py` and remove any related logic:
    ```python
    activity_preferences = request.form.getlist('activityPreference')
    ```

---

## Adding a New Question (Demographic)

### Frontend:
1. Find a similar question in the HTML and copy-paste it into the desired location:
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
3. Modify the question prompt and response options.

### Backend:
1. Add a line in `app.py` to handle the new question:
    ```python
    activity_preferences = request.form.getlist('activityPreference')
    ```
2. Ensure the `name` value in the HTML matches the one used in the backend.

---

## Adding a New Question (Social Classifier)

### Frontend:
1. Copy and paste an existing social classifier question from `questionnaire.html`.
2. Update the prompt, `value`, answers, and other relevant attributes.

### Backend:
1. Add a new variable to capture the question's value:
    ```python
    socClas11aEssential = request.form.get('socClas11aEssential')
    ```
    Add a print statement for debugging:
    ```python
    print(f"11a. Essential: {socClas11aEssential or 'Not provided'}")
    ```

2. Include the new variable in the `allSocClasDesires` list:
    ```python
    allSocClasDesires = [
        socClas1aEatWOthers,
        socClas2aHobbiesInside,
        socClas3aHobbiesOutside,
        socClas4aTV,
        socClas5aBrowsing,
        socClas6aTalkPhone,
        socClas7aMoreMeetFFA,
        socClas8aGroupConvo,
        socClas9aText,
        socClas10aVolunteer,
        socClas11aEssential,
    ]
    ```

3. Add variables for related activities in the backend:
    ```python
    socialActivity4news = request.form.get('news')
    socialActivity4tvShows = request.form.get('tvShows')
    socialActivity4documentaries = request.form.get('documentaries')
    socialActivity4movies = request.form.get('movies')
    socialActivity4sports = request.form.get('sports')
    socialActivity4youTubeVideos = request.form.get('youTubeVideos')

    socialActivities4 = [
        socialActivity4news,
        socialActivity4tvShows,
        socialActivity4documentaries,
        socialActivity4movies,
        socialActivity4sports,
        socialActivity4youTubeVideos,
    ]

    print("Question 4")
    print(f"  News: {socialActivity4news}")
    print(f"  TV Shows: {socialActivity4tvShows}")
    print(f"  Documentaries: {socialActivity4documentaries}")
    print(f"  Movies: {socialActivity4movies}")
    print(f"  Sports: {socialActivity4sports}")
    print(f"  YouTube Videos: {socialActivity4youTubeVideos}")
    ```

4. Update `algo.py`:
    - Add the new category to `SubCategoriesMap` (twice):
        ```python
        SubCategoriesMap = [
            "Social Dining",
            "Indoor Hobbies",
            "Outdoor Hobbies",
            "Watching TV",
            "Browsing Online",
            "Phone Calls",
            "Meeting People",
            "Group Conversations",
            "Texting People",
            "Volunteering",
            "Essential Activities",
        ]
        ```

    - Add a normalized score in `def countActivitiesPerSubCategories`:
        ```python
        subCatNormalizedScore = {
            "Social Dining": 0.6,
            "Indoor Hobbies": 0.5,
            "Outdoor Hobbies": 0.7,
            "Watching TV": 0,
            "Browsing Online": 0.1,
            "Phone Calls": 0.4,
            "Meeting People": 0.8,
            "Group Conversations": 0.9,
            "Texting People": 0.2,
            "Volunteering": 1,
            "Essential Activities": 0.3,
        }
        ```

    - Update `def determineCurrentEngagementRange`:
        ```python
        socClas11aEssential = allSocClasDesires[10]
        ```

---

This markdown provides clear, structured instructions for managing pages, questions, and backend logic in the project.
