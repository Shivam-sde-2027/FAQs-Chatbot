# FAQs Chatbot

A simple FastAPI backend for a college admissions assistant chatbot.

The backend serves the UI from `templates/index.html` and provides a `/chat` API endpoint that forwards questions to Google Gemini using `google-genai`.

## Requirements

- Python 3.11+ (recommended)
- `uvicorn`
- A Google Gemini API key stored in `.env`

## Installation

Open a terminal in the project folder and install dependencies:

```bash
pip install -r requirements.txt
```

## Environment

Create a `.env` file in the project root with:

```ini
GEMINI_API_KEY=your_gemini_api_key_here
```

Replace `your_gemini_api_key_here` with your actual Gemini API key.

## Run the Backend

### Recommended

Run Uvicorn with reload support:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 5000 --reload
```

### Alternative

Run the app directly:

```bash
python app.py
```

> If you see a warning about `reload` or `workers`, use the Uvicorn command above.

## API Endpoints

- `GET /`
  - Serves the frontend from `templates/index.html`
- `POST /chat`
  - Request body should include `message` and `history`

Example request:

```json
{
  "message": "How can I apply for admission?",
  "history": []
}
```

Example response:

```json
{
  "reply": "..."
}
```

## Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

## Project Structure

- `app.py` — FastAPI application and routes
- `requirements.txt` — Python dependencies
- `templates/index.html` — frontend UI
- `.env` — environment variables (not checked into GitHub)

## Notes

- This project uses the Gemini model via the `google-genai` client.
- Make sure `.env` exists before starting the server.
- The server listens on port `5000` by default.
