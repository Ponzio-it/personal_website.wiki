# **Installation and Setup**

Follow these steps to set up the Personal Portfolio Website project on your local machine.

---

## **Prerequisites**

Ensure you have the following tools installed on your system:

1. **Python 3.x**: Required for running the Django framework.
2. **Git**: For cloning the repository.
3. **Virtual Environment**: (Optional but recommended) for managing dependencies.

---

## **Installation Steps**

1. **Clone the Repository**:
   Use Git to clone the project repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Create and Activate a Virtual Environment**:
   On Linux/Mac:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
   On Windows:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install Dependencies**:
   Install all required Python packages listed in `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

---

## **Database Setup**

1. Apply database migrations:
   ```bash
   python manage.py migrate
   ```

2. (Optional) Create a superuser for accessing the admin panel:
   ```bash
   python manage.py createsuperuser
   ```

---

## **Run the Development Server**

Start the Django development server:
```bash
python manage.py runserver
```

By default, the server runs on `http://127.0.0.1:8000/`. Open this URL in your browser to view the project.

---

## **Common Issues**

1. **Virtual Environment Not Activating**:
   - Ensure the virtual environment path is correct.
   - On Windows, you may need to allow script execution using:
     ```bash
     Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
     ```

2. **Missing Dependencies**:
   - If dependencies fail to install, ensure you are using the correct Python version (Python 3.x).

---