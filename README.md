# PulseLock AI

A security check that sits in front of patient data. A person, an app or an AI agent sends a request, and PulseLock decides whether to allow it, block it, redact it or quarantine it, and says why.

Built for the GNEC Hackathon 2026 Spring, on the theme of UN SDG 3 (good health and well-being). It is a prototype and must not be used with real patient data.

**[Try the browser demo](https://rajbharti06.github.io/PulseLock-AI/)** (sign in with `admin` / `admin123`)

> The online demo is a simulation. It runs entirely in your browser with example logic from `frontend/src/mockEngine.js` and does not call the backend. The real pipeline is the Python code in `backend/`.

![Threat Analyzer](docs/screenshots/threat_analyzer_page.png)

## How it works

```text
request -> clean the input -> patient data check  \
                              threat check         -> intent check -> policy -> decision + log
```

- **Patient data check:** keywords and patterns for things like SSNs, dates of birth and patient IDs.
- **Threat check:** prompt injection, phishing and bulk export.
- **Intent check:** does the request look legitimate, given where the data is going?
- **Policy:** combines those signals with the user's role, the destination, and whether zero trust mode is on.

With an `OPENROUTER_API_KEY`, a language model adds a second opinion. Without one, or if the call fails, the rules decide alone.

**What "learning" means here:** the learning cycle looks at the last 24 hours of incidents. If one threat type appears three or more times, it lowers the risk threshold by 0.05, down to a floor of 0.40, and it can add up to two phishing keywords. It is a simple feedback rule, not model training.

There is also a separate agent in `pulselock_agent/` (Google ADK and Gemini) that lets other AI agents ask for clearance and can read patient context from a FHIR server.

## Run it

You need Python 3.11+ and Node.js 20+. Start from the repo root.

```bash
git clone https://github.com/Rajbharti06/PulseLock-AI.git
cd PulseLock-AI
pip install -r backend/requirements.txt

export PYTHONPATH=. SECRET_KEY=choose-a-long-random-value
# PowerShell: $env:PYTHONPATH="."; $env:SECRET_KEY="choose-a-long-random-value"
uvicorn backend.main:app --reload --port 8000
```

The API documentation is at http://localhost:8000/docs. To run the demo interface locally:

```bash
cd frontend
npm install
npm run dev
```

| Endpoint | Purpose |
|---|---|
| `POST /scan` | Check a request |
| `POST /scan/email` | Check an email |
| `POST /scan/a2a` | Clearance for another AI agent |
| `GET /threats` | Incident log |
| `POST /intelligence/learn` | Run the learning cycle |
| `WS /ws/alerts` | Live alerts |

## Limits

- The dashboard is not connected to the backend yet.
- The backend creates a default `admin` / `admin123` account, and sign-up lets the caller choose their own role. Both must change before anyone hosts it.
- Keyword rules produce false alarms and miss reworded requests. Detection accuracy has not been measured.
- It has had no HIPAA or other compliance review, and there are no automated tests.
