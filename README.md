# Gemini AI Chatbot — FastAPI Backend

A lightweight backend for a Gemini-powered chatbot, built with **FastAPI** and the **Google Gen AI SDK**. It exposes an API endpoint that accepts a message and returns the model's response.

## Tech Stack

- Python
- FastAPI
- Pydantic
- Google Gen AI SDK
- Uvicorn

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Health check |
| POST | `/chat` | Send a message and receive an AI response |

### Example request

```json
{
  "message": "Explain Python functions"
}
```

### Example response

```json
{
  "question": "Explain Python functions",
  "answer": "..."
}
```

## Run Locally

1. Clone this repository and open its folder.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Set your Gemini API key as an environment variable. Do not commit API keys to Git:

   **Windows PowerShell**
   ```powershell
   $env:GEMINI_API_KEY="your_api_key"
   ```

   **macOS / Linux**
   ```bash
   export GEMINI_API_KEY="your_api_key"
   ```

5. Start the API:

   ```bash
   uvicorn app:app --reload
   ```

6. Open `http://127.0.0.1:8000/docs` to explore the interactive API documentation.

## Project Structure

```
.
├── app.py
└── requirements.txt
```

## Future Improvements

- Add request timeouts and robust error handling.
- Validate empty messages and handle provider/API errors.
- Add automated tests for the API endpoints.

---
*Built as a learning project to practise Python backend development and API integration.*
