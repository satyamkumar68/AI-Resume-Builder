# Setup and deployment

### Prerequisites

- Node.js v18+
- Python 3.10+
- MongoDB Atlas URI (or local MongoDB)
- [Groq API Key](https://console.groq.com/) (free)
- [Google Gemini API Key](https://aistudio.google.com/) (optional)
- Cloudinary account (for resume uploads)

---

### 1. Clone the Repository

```bash
git clone https://github.com/satyamkumar68/AI-Resume-Builder.git
cd AI-Resume-Builder
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
FRONTEND_URL=http://localhost:3000
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
PYTHON_API_URL=http://localhost:8000
API_KEY=your_shared_secret_key_between_backend_and_ai_engine
```

Start the backend:

```bash
node server.js
```

The backend runs at `http://localhost:5000`

---

### 3. AI Engine Setup

```bash
cd ai-engine
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Create a `.env` file in the `ai-engine/` directory:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
API_KEY=your_shared_secret_key_between_backend_and_ai_engine
```

> ⚠️ The `API_KEY` must match the one set in the backend `.env`.

Start the AI engine:

```bash
uvicorn main:app --reload --port 8000
```

The AI engine runs at `http://localhost:8000`

---

### 4. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory:

```env
REACT_APP_NODE_API_URL=http://localhost:5000/api
REACT_APP_PYTHON_API_URL=http://localhost:8000
```

Start the frontend:

```bash
npm start
```

The app runs at `http://localhost:3000`

---

## Deployment

This project includes a `render.yaml` for **one-click deployment** to [Render](https://render.com).

### Services deployed:
- `ai-resume-backend` — Node.js API on Render
- `ai-resume-nlp` — Python AI Engine via Docker on Render
- `ai-resume-frontend` — Static React build on Render (or Vercel recommended)

### Deploy to Render:

1. Fork this repository
2. Go to [render.com](https://render.com) → **New** → **Blueprint**
3. Connect your forked repo
4. Add the required environment variables (marked `sync: false` in `render.yaml`)
5. Deploy 🚀

### Deploy Frontend to Vercel (recommended):

```bash
cd frontend
npx vercel --prod
```

Set the environment variables in Vercel dashboard:
```
REACT_APP_NODE_API_URL=https://YOUR-BACKEND-HOST/api
REACT_APP_PYTHON_API_URL=https://YOUR-AI-HOST
```

---

