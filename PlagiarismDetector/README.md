# Plagiarism Detector – Web Application

## 📌 Project Overview

The **Plagiarism Detector Web Application** is a simple and effective tool that compares two text inputs to detect similarity and potential plagiarism. The application is built using **Flask and core Python logic**, without using any external plagiarism detection libraries.

It provides a clean web interface where users can enter text, submit it for comparison, and view similarity results along with highlighted matching content.

##  Features

* Compare two text inputs for plagiarism detection
* Calculates similarity percentage
* Highlights matching text segments
* User-friendly web interface
* Lightweight Flask backend
* No external text-comparison libraries used

##  Technologies Used

* **Frontend:** HTML, CSS
* **Backend:** Python, Flask
* **Logic:** Core Python text comparison algorithm

##  Project Structure

PLAGIARISMDETECTOR/
│
├── templates/
│   ├── index.html        # Home page with text input form
│   └── result.html       # Displays plagiarism results
│
├── app.py                # Flask application logic
├── requirements.txt      # Project dependencies
└── README.md             # Project documentation

### Prerequisites

* Python **3.6 or higher**
* pip package manager

##  Requirements

Python >= 3.6
Flask == 2.0.1

## 🧠 How It Works

1. User enters two text inputs on the home page
2. Flask backend processes both texts
3. A custom algorithm compares words and phrases
4. Similarity percentage is calculated
5. Matching content and results are displayed on the result page

##  Use Cases

* Academic plagiarism checking
* Content originality verification
* Learning Flask and Python text processing
* Demonstrating algorithm implementation without libraries

## License

This project is open-source and intended for educational purposes.

##  Author

Developed as a learning project to explore Flask-based web applications and text comparison algorithms.

