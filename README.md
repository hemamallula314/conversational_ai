# AI Interview Assistant

A browser-based interview practice app. Choose a topic, hear an AI-generated interview question, and record your answer. The backend uses Google Gemini to generate questions and Murf to stream spoken audio.

## Topics

- Self Introduction
- Generative AI
- Python
- English
- HTML
- CSS

## Requirements

- Python 3.10 or later
- Google Gemini API key
- Murf API key
- A modern browser with microphone access

## Setup

### 1. Install backend dependencies

From the project directory, create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the packages used by the backend:

```powershell
pip install Flask flask-cors python-dotenv langchain langchain-google-genai langgraph requests
```

### 2. Configure API keys

Create `backend/.env` with your own keys:

```env
GOOGLE_API_KEY=your_google_api_key
MURF_API_KEY=your_murf_api_key
```

Do not commit this file or share your API keys.

### 3. Start the backend

In a terminal with the virtual environment activated:

```powershell
cd backend
python app.py
```

The Flask server runs in debug mode on `http://127.0.0.1:5000`.

### 4. Start the frontend

In a second terminal, from the project directory:

```powershell
cd frontend
py -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser and allow microphone access when prompted.

## Current status

The backend currently implements `POST /start-interview`, which starts an interview and streams the first question as audio. The frontend also contains answer-submission and feedback flows, but their API URLs are placeholders, and the backend does not yet implement those endpoints. As a result, recording and submitting answers and generating feedback are not yet fully connected.

## Project structure

```text
backend/
  app.py       Flask API and AI/audio integration
  .env         Local API keys (create this yourself)
frontend/
  index.html   Interview interface
  index.js     UI, recording, and API interaction
```
