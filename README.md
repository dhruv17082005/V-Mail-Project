# V-Mail — Advanced Phishing Detection & Email Security System

V-Mail is a full-stack cybersecurity project that analyzes email content for phishing indicators and presents explainable security findings through a web dashboard. It combines an existing machine-learning classifier with rule-based security analysis, risk triage, and an SQLite-backed analysis history.

> **Important:** V-Mail is a defensive analysis and educational tool. Its risk levels and trust indicators are triage aids, not calibrated probabilities or a substitute for a secure email gateway or human review.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Data and Model Notes](#data-and-model-notes)
- [Security Scope and Limitations](#security-scope-and-limitations)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

## Overview

Users can submit email text (ideally including the complete raw headers) to receive a phishing classification, confidence value, risk level, and explainable security signals. The dashboard provides analysis history and summary analytics, with CSV export and downloadable PDF reports.

The backend also exposes additional checks for URLs and attachment filenames. These checks are static/local policy analyses: the application does not execute attachments or open submitted URLs.

## Features

### Email analysis

- Machine-learning email classification using the project's existing serialized model (`phishing_detector_latest.pkl`).
- Explainable indicators such as urgency, credential requests, financial language, suspicious URLs/IPs, and risky attachment references.
- Risk triage levels: **CRITICAL**, **HIGH**, **MEDIUM**, and **LOW**.
- Analysis identifiers, timestamps, metadata, recommendations, and detailed findings.

### Advanced security checks

- **BEC and impersonation signals:** checks for sender/reply-to or domain inconsistencies and common payment or impersonation language.
- **Email authentication parsing:** extracts available SPF, DKIM, and DMARC results from supplied email headers.
- **URL defense:** provides a local policy check for a submitted URL before a user opens it; it does not fetch or execute the URL.
- **Attachment analysis:** checks attachment filenames and extensions without executing files.
- **Data loss prevention (DLP):** identifies common sensitive-data patterns.
- **Policy-based encryption recommendation:** indicates when local policy suggests encryption based on findings and risk.
- **Post-delivery recommendations:** suggests review, quarantine, or blocking actions for elevated-risk messages; it does not itself quarantine mail.
- **Smart tracking:** creates a deterministic tracking identifier for an analyzed message.
- **Sender IP and approximate location:** extracts a public IP from supported raw email-header fields and attempts IP geolocation when possible.

### Dashboard and reporting

- Dashboard statistics and searchable analysis history.
- SQLite persistence for analysis records.
- CSV export of analysis history.
- PDF report for an individual analysis.
- Clear-history control.
- Backend health and model-information endpoints.

## How It Works

1. The user pastes email content into the React interface.
2. The frontend sends the content to the Flask `POST /predict` endpoint.
3. The backend runs the existing ML classifier and analyzes explainable behavioral/security indicators.
4. The backend combines its findings into a classification and risk-triage result with recommendations.
5. The analysis is stored in the SQLite analytics database.
6. The frontend displays the result and refreshes dashboard history and statistics.
7. Users can inspect previous analyses and export CSV/PDF reports.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Chakra UI, Axios, React Icons |
| Backend | Python, Flask, Flask-CORS |
| Machine learning | scikit-learn, serialized `.pkl` classifier |
| Storage | SQLite |
| Reporting | ReportLab (PDF), Python CSV utilities |
| Email/network parsing | dnspython and Python standard library |

## Project Structure

```text
vmail/
├── backend/
│   ├── app.py                       # Flask API and route definitions
│   ├── utils.py                     # ML inference, analysis, database and security helpers
│   ├── phishing_detector_latest.pkl # Existing trained model artifact
│   ├── requirements.txt              # Python dependencies
│   ├── Dockerfile
│   └── start_backend.bat
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   └── EmailForm.jsx
│   │   ├── App.jsx
│   │   ├── index.js
│   │   └── theme.js
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
└── README.md
```

Runtime files such as the SQLite database and prediction-history migration data may be created by the application.

## Requirements

- Python 3.10 or later (use a Python version compatible with the installed scikit-learn/model artifact).
- Node.js and npm.
- Git (optional, for cloning the repository).

## Installation and Setup

### 1. Get the project

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <REPOSITORY_FOLDER>/vmail
```

If your repository root is already the `vmail` folder, simply enter that folder.

### 2. Set up the backend

Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
cd backend
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

**macOS / Linux:**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

The backend listens on `http://127.0.0.1:5000` by default. Check `http://127.0.0.1:5000/health` to verify that it is responding.

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend` directory using `.env.example` as the template:

```env
REACT_APP_API_BASE_URL=http://127.0.0.1:5000
```

Start the React development server:

```bash
npm start
```

Open the local URL printed by Create React App (normally `http://localhost:3000`). Keep the backend running while using the frontend.

> If PowerShell blocks `npm.ps1`, use Command Prompt or run `npm.cmd install` and `npm.cmd start`.

## Configuration

| Variable | Component | Purpose | Default |
|---|---|---|---|
| `REACT_APP_API_BASE_URL` | Frontend | Base URL used for backend API requests | `http://127.0.0.1:5000` |
| `FRONTEND_ORIGIN` | Backend | Allowed CORS origin; set this to the deployed frontend origin in production | `*` |
| `RATE_LIMIT_PER_MINUTE` | Backend | Maximum prediction requests per client IP per minute | `60` |
| `PORT` | Backend | Port used by Flask | `5000` |

For production, configure CORS to allow only the trusted frontend origin and deploy the API behind a production WSGI server and HTTPS reverse proxy. Do not use Flask's development server as a production server.

## API Reference

The backend base URL is `http://127.0.0.1:5000` when running locally.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | API status and endpoint overview |
| `GET` | `/health` | Backend/model health information |
| `GET` | `/model` | Model information |
| `POST` | `/predict` | Analyze email content |
| `GET` | `/geoip/<ip>` | Look up approximate location for a public IP |
| `POST` | `/security/url-check` | Run a local policy check on a URL |
| `POST` | `/security/attachment-scan` | Analyze an attachment filename/extension |
| `GET` | `/stats` | Dashboard statistics |
| `GET` | `/history?limit=50` | Retrieve analysis history |
| `GET` | `/analysis/<id>` | Retrieve one analysis in detail |
| `GET` | `/analysis/<id>/report.pdf` | Download an analysis PDF report |
| `GET` | `/history/export.csv` | Export analysis history as CSV |
| `DELETE` | `/history` | Clear stored analysis history |

### Example: analyze an email

**Request**

```http
POST /predict
Content-Type: application/json
```

```json
{
  "email": "Paste the email body and, when available, its complete raw headers here."
}
```

**Example using cURL**

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"email":"Your email text goes here"}'
```

The response contains the analysis result produced by the application, including classification/risk information and available security findings. Exact fields depend on the analysis result.

### Example: URL policy check

```bash
curl -X POST http://127.0.0.1:5000/security/url-check \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

### Example: attachment filename check

```bash
curl -X POST http://127.0.0.1:5000/security/attachment-scan \
  -H "Content-Type: application/json" \
  -d '{"filename":"invoice.exe"}'
```

## Data and Model Notes

- The repository includes the existing `phishing_detector_latest.pkl` model artifact. The application uses it for inference; this project version does **not** retrain the model during startup.
- The explainable indicators and risk score are an additional triage layer around the existing classifier. They should not be interpreted as a newly trained or calibrated ML model.
- The backend uses SQLite for analytics/history. A legacy `prediction_history.json` file is included for migration compatibility.
- The application limits request size and prediction text length, applies a basic per-IP prediction rate limit, and adds response security headers.
- Sender location is based on approximate geolocation of a public IP found in supplied headers. It is not the sender's exact physical location. Many email providers remove or mask the originating device IP; complete raw headers improve the chance of finding a usable public IP.

## Security Scope and Limitations

This project intentionally uses safe, static analysis for several features. The following capabilities require external infrastructure and are **not implemented as fully enforced controls** in this repository:

- Real attachment detonation or malware sandbox execution.
- Browser isolation or secure remote browsing.
- Actual email quarantine, blocking, or mailbox remediation.
- Enforced message encryption.
- Enterprise DNS filtering or continuously updated URL/domain reputation feeds.
- Guaranteed identification of the original sender's device IP or exact physical location.

Do not upload confidential, personal, or production email data to an untrusted deployment. Treat automated results as indicators for further review, not definitive proof that an email is safe or malicious.

## Screenshots

Add screenshots of your running application to a `screenshots/` folder and update the paths below:

| Dashboard | Email analysis result |
|---|---|
| `screenshots/dashboard.png` | `screenshots/analysis-result.png` |

For example, after adding the images, you can embed them with:

```markdown
![V-Mail Dashboard](screenshots/dashboard.png)
![Email Analysis Result](screenshots/analysis-result.png)
```

## Future Improvements

- Add automated backend and frontend tests.
- Add authentication, authorization, and audit controls for multi-user deployments.
- Integrate trusted threat-intelligence and URL reputation services.
- Integrate a real attachment sandbox and enterprise email quarantine workflow.
- Add deployment guidance for a production WSGI server, HTTPS, and managed database backups.

## Contributing

Contributions, bug reports, and suggestions are welcome. For significant changes, open an issue first to discuss the proposed improvement, then submit a pull request with a clear description and relevant test results.

## License

No license file was present in the supplied project archive. Add a `LICENSE` file before describing this project as open source or specifying reuse permissions.
