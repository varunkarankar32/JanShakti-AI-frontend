# JanShakti.AI 🏛️

**AI-Powered Citizen Governance Platform** — connecting citizens, data, and leaders — end to end.

Built for India's 833M+ rural citizens across 2.5 lakh+ panchayats.

## 🚀 Features

- **Multi-Modal Input** — Voice, text, photo complaint filing
- **AI Priority Engine** — Urgency × Impact × Recurrence × Sentiment scoring
- **NLP Classification** — Auto-categorizes complaints (7 categories)
- **Sentiment Analysis** — BERT-based citizen sentiment tracking
- **YOLOv8 Vision** — Pothole/damage detection from photos
- **Whisper STT** — Speech-to-text in 12+ Indian languages
- **Leader's Dashboard** — Real-time KPIs, trend analytics, ward heatmap
- **Citizen Portal** — File complaints, track status, rate resolution
- **AI Reports** — Auto-generated weekly ward reports
- **WhatsApp Bot Integration** — Seamlessly complain and track status over WhatsApp

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, TypeScript, React, CSS |
| Backend | Python, FastAPI, SQLAlchemy, SQLite |
| AI/ML | scikit-learn, Hugging Face Transformers, Ultralytics YOLOv8, OpenAI Whisper |
| Charts | Recharts |
| Icons | Lucide React |

## ⚡ Quick Start

### 1. Backend Server (Must start first)
```bash
# Navigate to the backend directory
cd backend

# Create and activate a Virtual Environment 
# Using Miniconda Python is recommended on Windows to install binary wheels
C:\Users\varun\miniconda3\python.exe -m venv venv
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the FastAPI server
uvicorn main:app --reload --port 8000
# → API docs available at http://localhost:8000/docs
```

### 2. Frontend Application
```bash
# Open a new terminal from the project root
cd janshakti-ai

# Install dependencies (only required once)
npm install

# Run the development server
npm run dev
# → Web App available at http://localhost:3000
```

### 3. AI Model Training (Optional)
```bash
cd backend
python ml/train_classifier.py    # Text classifier
python ml/train_sentiment.py     # Sentiment model
python ml/train_yolo.py          # YOLOv8 damage detector
```

## 📁 Project Structure

```
janshakti-ai/
├── src/                    # Next.js Frontend
│   ├── app/               # Pages (landing, dashboard, citizen, analytics, etc.)
│   ├── components/        # Navbar, Footer
│   └── lib/               # Mock data
├── backend/               # FastAPI Backend
│   ├── main.py            # App entry point
│   ├── routers/           # API endpoints (complaints, nlp, priority, etc.)
│   ├── services/          # AI/ML services
│   ├── models/            # DB models + schemas
│   └── ml/                # Training scripts
└── README.md
```

## 👨‍💻 Team — !PerfectIndian (IIITA)

- Krishna Mohan
- Varun Karankar
- Aditya Kishore
- Kanishk Jain

## 📜 License

Built for Sankalp Hackathon 2026.
#   J a n S h a k t i . A I