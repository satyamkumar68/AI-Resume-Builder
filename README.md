![AI Resume Builder](docs/cover.svg)

Build a resume in a live editor, compare it with a job description and turn gaps into practice interview questions. Track the application alongside the resume.

[Installation guide](docs/setup.md) · [React workspace](frontend/src) · [API routes](backend/routes) · [AI service](ai-engine)

## Try a sample workflow

1. **Draft** a fictional candidate profile with a React dashboard and a Python API project.
2. **Compare** it with a role asking for React, Python and SQL. Check whether the analysis distinguishes a missing keyword from experience the candidate actually has.
3. **Practice** explaining how the dashboard handles an API failure. Review any generated feedback before editing the resume.
4. **Track** the application and record its status.

Use synthetic data for testing. Provider-backed features may send text to external services. Treat match scores as writing suggestions.

<details>
<summary>Preview the local sign-in screen</summary>

![AIReady sign-in screen, rendered from the React build](docs/login.jpg)

</details>

## How the services fit together

```mermaid
flowchart LR
  UI[React editor] --> API[Express API]
  API --> DB[(MongoDB)]
  AI[FastAPI] --> NLP[spaCy and model providers]
  API -. AI requests .-> AI
```

| Service | Responsibility | Local port |
| --- | --- | ---: |
| [React](frontend) | Editor, preview and application views | 3000 |
| [Express](backend/server.js) | Accounts, resume storage and job records | 5000 |
| [FastAPI](ai-engine/main.py) | Text analysis and interview feedback | 8000 |

## Run locally

Start with [the environment and installation guide](docs/setup.md). It covers MongoDB, provider keys, the shared API key and frontend URLs. Keep service secrets out of browser variables and version control.

After installing dependencies, run each command in its own terminal from the indicated folder.

| Directory | Command |
| --- | --- |
| `backend` | `node server.js` |
| `ai-engine` | `python -m uvicorn main:app --reload --port 8000` |
| `frontend` | `npm start` |

Open [the local editor](http://localhost:3000). Check account creation and resume persistence before testing AI features. If only analysis fails, compare the shared keys and verify the model provider configuration.

**Build check** — In `frontend`, run `npm run build` to compile the production UI. This check runs independently of the database and model providers.

## API map

| Request | Code |
| --- | --- |
| `POST /api/auth/login` | [Account routes](backend/routes/authRoutes.js) |
| `GET /api/resume` and `POST /api/resume` | [Resume routes](backend/routes/resumeRoutes.js) |
| `GET /api/user/dashboard-stats` | [Dashboard analytics](backend/routes/analyticsRoutes.js) |
| `POST /analyze_resume`, `POST /generate_questions`, `POST /evaluate_answer` | [FastAPI handlers](ai-engine/main.py) |

[GitHub Actions](https://github.com/satyamkumar68/AI-Resume-Builder/actions/workflows/build.yml) checks server syntax and compiles the React app. Provider responses and authenticated requests need a configured local environment.
