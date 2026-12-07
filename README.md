# CrewAI Projects API

FastAPI wrapper for projects 01–10 in the parent folder's notebooks. Each endpoint takes JSON text and returns `{"output":"..."}`.

## Routes

`POST /agent1` through `POST /agent10`. Interactive API documentation is available at `/docs` after the server starts. Inputs must contain a non-empty `input` string (up to 20,000 characters); unknown JSON fields are rejected.

| Route | Project | Useful input |
| --- | --- | --- |
| `/agent1` | Blog post | Topic and audience |
| `/agent2` | Competitor analysis | Competitor names, URLs, and comparison goal |
| `/agent3` | Meeting notes | Transcript |
| `/agent4` | Data report | CSV text with `date,region,product,units,unit_price` columns |
| `/agent5` | Customer support | Customer issue |
| `/agent6` | Resume screening | Job criteria and resume text; advisory only |
| `/agent7` | Bug triage | Issue report |
| `/agent8` | Content repurposing | Article or source text |
| `/agent9` | Lead qualification | Lead details and evidence |
| `/agent10` | Approval report | Topic and source material; output remains unapproved |

## Run locally (Windows PowerShell)

```powershell
cd crewai_api
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:GEMINI_API_KEY = "your-key"
# Optional: select a model available to your Gemini API key
$env:CREWAI_MODEL = "gemini/gemini-3.1-flash-lite-preview"
uvicorn app:app --reload
```

Use Python 3.10, 3.11, 3.12, or 3.13 for this project. CrewAI releases require Python below 3.14. If you have multiple Python versions, select a compatible one explicitly when creating the virtual environment. Confirm with `python --version` after activation.

Open `http://127.0.0.1:8000/docs`, choose a route, and send e.g. `{"input":"Write a blog post about rooftop gardens for city renters."}`. A successful response is `{"output":"..."}`. The `/docs` page is a browser interface; the API itself is the backend at `http://127.0.0.1:8000`.

Equivalent request from PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/agent1 -ContentType 'application/json' -Body '{"input":"A blog post about rooftop gardens"}'
```

## Postman checklist

For each of `/agent1` through `/agent10`, create a request with method **POST**, URL `http://127.0.0.1:8000/agentN`, and **Body → raw → JSON**. Send `{"input":"..."}` with text suited to that project. Confirm a successful response has an `output` string. Repeat after deployment using the public base URL. Project 4 needs CSV text, not a prose-only prompt. The assignment asks you to test all routes before submitting.

An invalid or missing `input` gets HTTP 422. Missing server API credentials get HTTP 503. Provider or workflow failures get HTTP 502 and a safe error message. The model may take several seconds per request and consumes the model account's quota.

## Deployment

Create a Python web service from this folder in a hosting provider. Set its install command to `pip install -r requirements.txt`, start command to `uvicorn app:app --host 0.0.0.0 --port $PORT` (use the provider's port syntax), and add `GEMINI_API_KEY` as a secret environment variable. Never commit the key. Deploy, then test a POST request against the public service URL, for example `https://your-service.example/agent1`. Submit the backend base URL only if that is what your assignment requests; include the GitHub repo URL separately. Keep `/docs` enabled for evaluation unless your instructor says otherwise.

The API uses one CrewAI specialist per request to fulfill each project's main objective. The notebooks in the parent folder contain the fuller multi-agent and Flow versions. Project 4 expects CSV-formatted text; project 10 returns a draft marked for human review because an HTTP request cannot safely claim an approval that has not occurred. Provider/model availability and quotas depend on the Gemini account. Treat API keys as secrets and avoid sending sensitive personal data to a public demo.
