# Meeting Assistant AI

Meeting Assistant AI is a FastAPI backend that turns meeting audio and calendar information into structured meeting intelligence.

It can:

- Create meetings and Google Calendar events
- Upload and transcribe meeting audio
- Generate concise summaries
- Extract action items, decisions, unresolved questions, and topics
- Store meeting insights in a SQL database
- Push extracted action items to Trello
- Transcribe live PCM audio through a WebSocket
- Add meeting summaries to Google Calendar event descriptions

## Technology stack

- **Python**
- **FastAPI** and **Uvicorn** for the REST and WebSocket API
- **SQLAlchemy** for database access
- **Pydantic** for request and LLM-output validation
- **Groq** for speech transcription and language-model processing
- **Whisper large-v3-turbo** for audio transcription
- **Google Calendar API** for event management
- **Trello REST API** for action-item integration
- **PostgreSQL-compatible database** through `DATABASE_URL` and `psycopg2-binary`

## Project structure

```text
Meetingassistantai/
├── main.py                    # FastAPI application and API routes
├── db.py                      # SQLAlchemy database engine and sessions
├── models.py                  # Database models
├── requirements.txt           # Python dependencies
├── .gitignore
└── services/
    ├── transcription.py       # Groq/Whisper transcription
    ├── llm.py                 # Meeting insight extraction
    ├── google_calender.py     # Google Calendar authentication
    ├── task_integration.py    # Trello card creation
    ├── diarization.py         # Optional speaker diarization support
    └── merge.py               # Transcript and speaker segment merging
```

## How the application works

### 1. Create a meeting

Send meeting details to `POST /meetings`. The application:

1. Saves the meeting in the database.
2. Creates a Google Calendar event.
3. Stores the Google Calendar event ID with the meeting.

### 2. Upload meeting audio

Send an audio file to `POST /analyze/{meeting_id}`. The application:

1. Saves the uploaded file in the `data/` directory.
2. Sends the audio to Groq for transcription with Whisper.
3. Sends the transcript to an LLM for structured analysis.
4. Saves the transcript and summary.
5. Creates database records for action items, decisions, questions, and topics.

### 3. Review meeting results

Use the meeting and action-item endpoints to retrieve meeting summaries and insights or update action-item status.

### 4. Integrate with external services

- Send meeting action items to Trello.
- Fetch or update the meeting's Google Calendar event.
- Use the WebSocket endpoint for streaming live audio transcription.

## Database models

- **Meeting** — title, date, participants, meeting link, transcript, summary, and calendar event ID
- **ActionItem** — task, assignee, deadline, status, and related meeting
- **Decision** — finalized meeting decision and related meeting
- **Question** — unresolved or deferred question and related meeting
- **Topic** — key discussion topic and related meeting

`main.py` creates the database tables automatically at startup.

## Prerequisites

- Python 3.10 or later
- A PostgreSQL or PostgreSQL-compatible database
- A Groq API key
- Google Calendar service-account credentials
- Optional Trello API credentials

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/premchandlinga-sketch/Meetingassistantai.git
cd Meetingassistantai
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE
GROQ_API_KEY=your_groq_api_key

# Trello integration
TRELLO_API_KEY=your_trello_api_key
TRELLO_TOKEN=your_trello_token
TRELLO_LIST_ID=your_trello_list_id

# Google Calendar: use either GOOGLE_CREDS or service_account.json
GOOGLE_CREDS={"type":"service_account",...}
# HUGGINGFACE_TOKEN=your_huggingface_token
```

### Google Calendar credentials

For local development, either:

1. Put `GOOGLE_CREDS` in `.env` with the service-account JSON, or
2. Put a `service_account.json` file in the project root.

The Google Calendar service account must have access to the target calendar. The calendar ID used by the application must be configured consistently in `main.py` and `services/google_calender.py`.

### Optional Hugging Face token

The repository contains Pyannote speaker-diarization support. If it is enabled, set `HUGGINGFACE_TOKEN` and ensure that the selected Pyannote model is available to your account.

## Run the server

```bash
uvicorn main:app --reload
```

The API is available at:

- Base URL: `http://127.0.0.1:8000`
- Swagger documentation: `http://127.0.0.1:8000/docs`
- ReDoc documentation: `http://127.0.0.1:8000/redoc`

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/meetings` | Create a meeting and Google Calendar event |
| `GET` | `/meetings` | List meetings |
| `GET` | `/meetings/{meeting_id}` | Get a meeting summary and extracted insights |
| `POST` | `/analyze/{meeting_id}` | Upload and analyze a meeting audio file |
| `GET` | `/action-items` | List all action items |
| `PUT` | `/action-items/{item_id}` | Update an action-item status |
| `POST` | `/tasks/push/{meeting_id}` | Create Trello cards for a meeting's action items |
| `POST` | `/calendar/push/{meeting_id}` | Add a meeting summary to its Google Calendar event |
| `GET` | `/calendar/fetch/{meeting_id}` | Fetch a meeting's Google Calendar event |
| `WebSocket` | `/ws/transcribe/{meeting_id}` | Stream live PCM audio and receive transcription text |

## Usage example

Create a meeting:

```bash
curl -X POST "http://127.0.0.1:8000/meetings" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Weekly Planning",
    "date": "2026-12-10T10:00:00",
    "participants": ["Alice", "Bob"],
    "meeting_link": "https://example.com/meeting"
  }'
```

The response contains a `meeting_id`.

Analyze an uploaded audio file:

```bash
curl -X POST "http://127.0.0.1:8000/analyze/1" \
  -F "file=@meeting.mp3"
```

Retrieve the processed meeting:

```bash
curl "http://127.0.0.1:8000/meetings/1"
```

Update an action item:

```bash
curl -X PUT "http://127.0.0.1:8000/action-items/1" \
  -H "Content-Type: application/json" \
  -d '{"status":"completed"}'
```

Push meeting tasks to Trello:

```bash
curl -X POST "http://127.0.0.1:8000/tasks/push/1"
```

## Live transcription

The WebSocket endpoint accepts binary PCM audio chunks. The server converts received data into 16-kHz, 16-bit mono WAV audio and sends the transcription text back to the connected client.

Example WebSocket URL:

```text
ws://127.0.0.1:8000/ws/transcribe/1
```

Live audio is buffered in `main.py` and processed after the buffer reaches the configured size.

## Current implementation notes

- Speaker diarization modules exist but are commented out in the active `POST /analyze/{meeting_id}` pipeline.
- The live transcription implementation expects 16-kHz PCM audio.
- The REST API allows all CORS origins, which is convenient for development but should be restricted before production deployment.
- Calendar event creation currently sets the end time to the same value as the start time. A future improvement is to accept an explicit meeting duration.
- Calendar routing contains hardcoded calendar IDs and could be improved with per-meeting calendar configuration.
- The project does not currently include an automated test suite or CI workflow.

## Security considerations

Before deploying publicly:

- Never commit `.env`, `service_account.json`, Groq keys, Trello credentials, or database passwords.
- Restrict CORS origins.
- Validate file names and uploaded file types and sizes.
- Add authentication and authorization to API routes.
- Store uploaded recordings securely and define a retention policy.
- Use HTTPS and secret-management tooling for environment variables.
- Restrict database and Google Calendar service-account permissions.

## Possible improvements

- Add a React or other frontend client.
- Add automated unit and integration tests.
- Enable speaker diarization in the main audio-analysis pipeline.
- Add Docker and Docker Compose support.
- Add authentication, rate limiting, pagination, and structured logging.
- Store audio metadata, language, duration, and processing status.
- Add background processing for long recordings.
- Make calendar IDs configurable instead of hardcoded.
- Add a file cleanup lifecycle for uploaded recordings.
