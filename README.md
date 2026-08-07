<div align="center">

# SmartCare

### ML-Based Disease Prediction & Hospital Management System

SmartCare is a web-based healthcare platform that integrates Machine Learning with Hospital Management to provide intelligent disease prediction, appointment scheduling, prescription management, and secure role-based access for Patients, Doctors, and Administrators.

<p align="center">
<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Django-4.x-092E20?style=for-the-badge&logo=django">
<img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite">
<img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge">
</p>

</div>

---

# Overview

SmartCare is an intelligent Hospital Management System that combines Machine Learning and Natural Language Processing (NLP) to provide accurate disease prediction based on patient symptoms. The platform offers dedicated modules for Patients, Doctors, and Administrators, enabling secure authentication, appointment scheduling, prescription management, and efficient hospital operations.

The application utilizes a Random Forest classifier for disease prediction after preprocessing symptom inputs using NLP techniques such as tokenization, lemmatization, and fuzzy matching. The system demonstrates the practical integration of Artificial Intelligence into modern healthcare environments.

---

# Table of Contents

- Overview
- Features
- Technology Stack
- System Architecture
- Machine Learning Pipeline
- Project Structure
- Installation
- Configuration
- Usage
- Dataset
- Model Performance
- Screenshots
- Future Enhancements
- Contributors
- Acknowledgements
- License

---

# Features

## Patient Module

- Secure Registration & Login
- Profile Management
- Symptom Submission
- Disease Prediction
- Doctor Recommendation
- Appointment Booking
- View Prescriptions
- Medical History

---

## Doctor Module

- Doctor Dashboard
- Patient Records
- Appointment Management
- Disease Validation
- Prescription Generation
- Leave Management
- Profile Management

---

## Administrator Module

- User Management
- Doctor Approval
- Dataset Management
- Hospital Reports
- System Monitoring
- Role-Based Access Control
- Dashboard Analytics

---

# Technology Stack

| Category | Technologies |
|-----------|--------------|
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Backend | Python, Django |
| Database | SQLite |
| Machine Learning | Scikit-learn |
| NLP | NLTK, spaCy, FuzzyWuzzy |
| IDE | Visual Studio Code |
| Version Control | Git & GitHub |

---

# System Architecture

```
                        +-----------------------+
                        |      Patient          |
                        +-----------------------+
                                   |
                                   |
                          Symptom Submission
                                   |
                                   ▼
                 +----------------------------------+
                 |      NLP Preprocessing           |
                 |----------------------------------|
                 | • Tokenization                   |
                 | • Lemmatization                  |
                 | • Fuzzy Matching                 |
                 +----------------------------------+
                                   |
                                   ▼
                      +---------------------------+
                      |    Feature Engineering    |
                      +---------------------------+
                                   |
                                   ▼
                      +---------------------------+
                      | Random Forest Classifier  |
                      +---------------------------+
                                   |
                                   ▼
                         Disease Prediction
                                   |
                                   ▼
                      +---------------------------+
                      |     Doctor Validation     |
                      +---------------------------+
                                   |
                                   ▼
                     Prescription & Appointment
```

---

# Machine Learning Pipeline

```
Patient Symptoms
        │
        ▼
Data Cleaning
        │
        ▼
Tokenization
        │
        ▼
Lemmatization
        │
        ▼
Fuzzy Matching
        │
        ▼
Feature Encoding
        │
        ▼
Random Forest Model
        │
        ▼
Disease Prediction
        │
        ▼
Doctor Validation
        │
        ▼
Prescription Generation
```

---

# Project Structure

```
SmartCare/
│
├── admin_panel/
├── doctors/
├── patients/
├── prediction/
├── datasets/
├── models/
├── templates/
│
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── fonts/
│
├── media/
│
├── screenshots/
│   ├── home.png
│   ├── login.png
│   ├── patient-dashboard.png
│   ├── doctor-dashboard.png
│   ├── admin-dashboard.png
│   ├── prediction.png
│   └── appointment.png
│
├── requirements.txt
├── manage.py
├── README.md
├── LICENSE
└── .gitignore
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/SmartCare.git
```

---

## Navigate to Project

```bash
cd SmartCare
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

---

## Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## Create Superuser

```bash
python manage.py createsuperuser
```

---

## Start Development Server

```bash
python manage.py runserver
```

Open your browser:

```
http://127.0.0.1:8000/
```

---

# Configuration

Create a `.env` file in the root directory.

```
SECRET_KEY=your-secret-key

DEBUG=True

ALLOWED_HOSTS=127.0.0.1,localhost
```

---

# Usage

### Patient

- Register a new account
- Login securely
- Enter symptoms
- Receive predicted disease
- Book appointment
- View prescriptions

### Doctor

- Login
- Review appointments
- Validate disease prediction
- Generate prescriptions
- Manage patients

### Administrator

- Login
- Manage users
- Manage doctors
- View reports
- Update datasets
- Monitor hospital activities

---

# Dataset

The machine learning model was trained using a symptom–disease mapping dataset created from publicly available healthcare resources along with curated sample data for prototype development.

The preprocessing pipeline includes:

- Lowercasing
- Tokenization
- Lemmatization
- Fuzzy Matching
- Feature Encoding

---

# Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|--------|---------:|----------:|-------:|---------:|
| Random Forest | **92.4%** | **91.0%** | **92.0%** | **91.5%** |
| SVM | 87.6% | 86.0% | 88.0% | 87.0% |
| Logistic Regression | 85.9% | 86.0% | 85.0% | 85.5% |

---

# Screenshots

```
screenshots/
│
├── Home.png
├── Login.png
├── Patient Dashboard.png
├── Doctor Dashboard.png
├── Admin Dashboard.png
├── Disease Prediction.png
├── Appointment Booking.png
└── Prescription.png
```

Example:

<p align="center">
<img src="screenshots/Home.png" width="900">
</p>

---

# Future Enhancements

- Electronic Health Record (EHR) Integration
- Cloud Deployment (AWS/Azure)
- Mobile Application (Android & iOS)
- Telemedicine Support
- AI Chatbot Integration
- Explainable AI (XAI)
- Deep Learning-Based Disease Prediction
- Real-Time Clinical Dataset Integration
- Email & SMS Notifications
- Docker Containerization
- REST API Development

---

# Research Publication

**Title**

> SmartCare: ML-Based Disease Prediction and Hospital Management System

The research presents the design, implementation, and evaluation of an intelligent hospital management system integrating Machine Learning and Natural Language Processing for disease prediction and healthcare workflow automation.

---

# Contributors

| Name | Role |
|------|------|
| **Kotari Swamy** | Machine Learning, Backend Development |
| **Bugga Vinay** | Frontend Development |
| **Paladugula Sowmya** | Testing & Documentation |

---

# Acknowledgements

The authors express sincere gratitude to the Department of Computer Science and Engineering, Vardhaman College of Engineering, faculty members, mentors, and peers for their continuous guidance and support throughout the development of this project.

---

# License

This project is released under the **MIT License**.

See the `LICENSE` file for more information.

---

## Contact

**Kotari Swamy**

Email: kotariswamy1@gmail.com

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-profile

---

<div align="center">

If you found this project useful, consider giving it a ⭐ on GitHub.

</div>
