
# **Project Architecture**

## **Directory Structure**

The project is organized into the following main directories:

```
mypersonalwebsite/     # Project-level directory (Django settings and configurations)
portfolio/             # Main application directory
    ├── migrations/    # Database migration files
    ├── static/
    │   └── portfolio/
    │       ├── css/   # CSS files for styling
    │       ├── images/ # Images used in the application
    │       └── js/    # JavaScript files for interactivity
    ├── templates/     # HTML templates
    ├── tests/         # tests 
    ├── forms.py       # Custom forms logic
    ├── models.py      # Models and relationships
    ├── views.py       # Business logic and interaction with models
    ├── admin.py       # Admin panel configuration
    
```

---

## **Key Components**

1. **`views.py`**:
   - Contains the business logic of the application.
   - Responsible for importing models, processing data, and rendering templates.

2. **`models.py`**:
   - Defines the structure of the database and relationships between entities.

3. **`admin.py`**:
   - Used to configure and manage data through Django’s admin interface.

4. **Templates**:
   - HTML files that structure the UI.

5. **Static Files**:
   - **CSS**: Provides the styling for the application.
   - **JavaScript**: Adds interactivity and dynamic behavior.
   - **Images**: Assets used in the frontend.

6. **`tests.py`**:
   - Includes unit tests to ensure the reliability of the application.

---

## **Data Flow and Application Logic**

1. **Models**:
   - The database schema is defined here.
   - Relationships between different entities are created using Django ORM.

2. **Views**:
   - Business logic is implemented here.
   - Views interact with models to fetch and process data and then pass this data to templates.

3. **Templates**:
   - Templates receive data from views and render it to the user in HTML format.

4. **Static Files**:
   - CSS, JavaScript, and images enhance the user interface.

**Note**: No external APIs are used in this project.

---
