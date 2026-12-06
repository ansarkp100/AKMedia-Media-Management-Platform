# AKMedia – Media Management Platform

**AKMedia** is a Django-based web application designed to organize and manage different types of digital media content, including audio, images, videos, PDFs, and text documents.

The platform provides a structured way to store and manage media resources through dedicated modules.

## Project Overview

AKMedia is developed using Python and Django, with separate directories for different media categories and application resources.

## Features

- Audio file management
- Image management
- Video management
- PDF document management
- Text content management
- Media file storage
- Static asset management
- SQLite database integration
- Modular Django architecture

## Technology Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite3
- **Media Storage:** Django Media Files
- **Tools:** VS Code, Git, GitHub

## Project Structure

```text
AKMedia/
│
├── akmedia/       # Main Django application
├── audios/        # Audio files
├── content/       # Content management
├── images/        # Image files
├── pdfs/          # PDF documents
├── static/        # Static assets
├── videos/        # Video files
├── words/         # Text documents
│
├── db.sqlite3     # SQLite database
├── manage.py      # Django management script
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ansarkp100/AKMedia.git
```

### 2. Navigate to the Project

```bash
cd AKMedia
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open the application:

```text
http://127.0.0.1:8000/
```

## Database

The application uses SQLite3 for database storage and Django ORM for database operations.

## Author

**K ANSAR**

- GitHub: https://github.com/ansarkp100
- Portfolio: https://ansarkp10.github.io/
- Projects Portfolio: https://akprojecthub.github.io/

---

**AKMedia – Django Media Management Project**
