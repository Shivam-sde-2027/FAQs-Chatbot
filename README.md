# FAQS Chatbot 

This project is a FastAPI backend for a college admissions assistant chatbot.
It serves a frontend from `templates/index.html` and exposes a `/chat` endpoint for sending user questions to Google Gemini via the `google-genai` client.

## Requirements

- Python 3.11+ (recommended)
- `uvicorn` for running the FastAPI server
- A Google Gemini API key stored in `.env`

## Installation

1. Open a terminal in the project folder:
   ```bash
   cd C:/Users/Shivam/OneDrive/Desktop/Internship/Tasks/college-chatbot
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Environment

Create a `.env` file in the project root with the following content:

```ini
GEMINI_API_KEY=your_gemini_api_key_here
```

Replace `your_gemini_api_key_here` with your actual Gemini API key.

## Running the Backend

### Recommended (automatic reload)

Run with Uvicorn and import the app from `app.py`:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 5000 --reload
```

### Direct Python run

The backend can also be started directly with:

```bash
python app.py
```

If you get a warning about `reload` or `workers`, use the Uvicorn command above instead.

## API Endpoints

- `GET /`
  - Serves the frontend HTML at `templates/index.html`
- `POST /chat`
  - Accepts a JSON body with `message` and `history`
  - Example request:
    ```json
    {
      "message": "How can I apply for admission?",
      "history": []
    }
    ```

## Accessing the App

Open a browser and go to:

```text
http://127.0.0.1:5000/
```

## Notes

- The app uses the Gemini model through `google-genai`.
- Make sure the `.env` file is present and `GEMINI_API_KEY` is set before starting the server.
- The project structure is minimal:
  - `app.py` — FastAPI application
  - `requirements.txt` — Python dependencies
  - `templates/index.html` — frontend UI
