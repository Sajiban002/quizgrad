# QuizGrad

A web app that generates quizzes from a topic with Google Gemini, checks answers automatically and keeps a history of created quizzes.

## Features

- AI quiz generation from a topic or text (Google Gemini)
- Automatic answer checking with scoring
- Saved quizzes and a quiz page for each one
- Login and registration screens
- Light and dark themes

## API (Flask)

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /api/generate-quiz | Generate a quiz |
| POST | /api/check-quiz | Check answers |
| GET | /api/quizzes | List saved quizzes |
| GET | /api/quiz/<quiz_id> | Get one quiz |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, React Context and hooks, Tailwind CSS |
| Backend | Python, Flask, Flask-CORS |
| AI | Google Gemini (`google-generativeai`) |

## Project structure

```
backend/    Flask API
frontend/   React app (components, context, hooks, services, pages)
docs/       PlantUML use case and data flow diagrams
```

## Getting started

**Backend**

```bash
cd backend
pip install -r requirements.txt
# set GEMINI_API_KEY (backend/.env)
python app.py
```

**Frontend**

```bash
cd frontend
npm install
npm start
```

