# 🎵 Music TransIAtor - AI Language Learning

![Python Version](https://img.shields.io/badge/python-3.13+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688.svg)
![Android](https://img.shields.io/badge/Android-Studio-3DDC84.svg)
![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

A full-stack application designed to help users learn languages through songs using Artificial Intelligence. This project features a robust RESTful API built with FastAPI that integrates Spotify and OpenAI services, paired with a native Android application for a seamless user experience.

## ✨ Key Features

* **AI-Powered Translations:** Integrates OpenAI API to provide contextual language learning through song lyrics.
* **Spotify Integration:** Fetches real-time music data, caching responses to optimize performance.
* **Secure Authentication:** Implements complete JWT authentication (JSON Web Tokens) with refresh tokens.
* **Database Management:** Supports both MongoDB for production and a Mock Database for development environments.
* **Cross-Platform Frontend:** Native Android interface interacting with the asynchronous backend.

## 🛠️ Tech Stack

**Backend (`/backend`)**
* **Framework:** FastAPI (Async web framework)
* **Language:** Python 3.13
* **Data Validation:** Pydantic v2
* **Database:** PyMongo (MongoDB client)
* **APIs:** Spotipy (Spotify API), OpenAI API
* **Security:** PyJWT

**Frontend (`/frontend`)**
* **Platform:** Android (developed via Android Studio)

## 🚀 Installation and Setup

### 1. Backend Setup

Navigate to the backend directory:
    cd backend

Create and activate a virtual environment:
    # Windows
    python -m venv venv
    .\venv\Scripts\Activate.ps1

    # macOS/Linux
    python3 -m venv venv
    source venv/bin/activate

Install dependencies:
    pip install --upgrade pip
    pip install -r requirements.txt

Environment Variables:
Copy the example file and configure your API keys (Never commit your .env file):
    cp .env.example .env

*(Add your SPOTIFY_CLIENT_ID, SPOTIFY_CLIENT_SECRET, and OPENAI_API_KEY to the .env file).*

Run the server:
    uvicorn main:app --reload

The API will be available at http://127.0.0.1:8000. You can verify the health check at /health.

### 2. Frontend Setup (Android)

1. Open **Android Studio**.
2. Select `File -> Open` and navigate to the `frontend/android/` directory of this repository.
3. **Important:** Ensure you have a system environment variable named `ANDROID_HOME` pointing to your Android SDK path so the `local.properties` file is generated correctly.
4. Sync the project with Gradle files and run it on your emulator or physical device.

## 📚 API Documentation

Once the backend server is running, you can access the interactive API documentation:
* **Swagger UI:** http://127.0.0.1:8000/docs
* **ReDoc:** http://127.0.0.1:8000/redoc

## 👨‍💻 About the Author

**David,Juan Luis,Edison,Gabriel,Emilio,Hugo** *B.S. in Computer Engineering (4th Year) - Universidad de Cádiz (UCA)*

Passionate about full-stack development, backend architectures, and API integrations. This project was developed as part of the PINF subject at UCA, showcasing practical implementation of modern software engineering principles.

* 💼 [LinkedIn Profile](https://www.linkedin.com/in/david-del-olmo-otero/)
* ✉️ Contact me via GitHub or LinkedIn.
