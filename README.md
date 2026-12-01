# NeuroSync: Adaptive Attention-Aware Learning System

NeuroSync is a privacy-first learning platform that watches **how attentive a student is** while watching a lecture, and reacts automatically. It pauses YouTube lectures when focus drops, resumes when the student looks back, and verifies real watch progress so nobody can skip through a video and claim credit.

All face analysis runs **locally inside the browser**. No camera video is ever uploaded.

---

## The Problem

- Online lecture videos keep playing even if the student is distracted, tired, or away from the screen.
- Commercial proctoring tools upload raw webcam video (1.5 to 3.5 Mbps per user), which raises privacy concerns (FERPA/GDPR).
- Most LMS video players mark a lesson "complete" if the student just drags the seek bar to the end.
- Tab-visibility checks only prove the tab is open, not that the student is actually looking.
- Attendance, assignments, doubts and certificates are usually scattered across separate portals.

## The Solution

| Feature | What it does |
|---|---|
| **Zero-upload browser vision** | MediaPipe Face Mesh (WebAssembly) runs in the browser at 30 FPS. Raw frames are discarded immediately; only small numeric scores (~0.35 KB every 5 s) are sent. |
| **Closed-loop YouTube control** | A Chrome Manifest V3 extension pauses the video within ~312 ms of sustained distraction and auto-resumes after 1 s of restored focus. |
| **Anti-skipping progress engine** | The backend merges watched segments into non-overlapping intervals and marks a lecture complete only at **95% unique watched time**. |
| **Real-time alerts** | FastAPI + WebSockets push distraction alerts to teachers in under 50 ms. |
| **Secure authentication** | bcrypt (12 rounds), HS256 JWT, Google Identity Services OAuth, server-side JTI logout blacklist, token versioning on password reset. |
| **Three-role portal** | Dashboards for Students, Teachers and Administrators (batches, attendance, homework grading, Neuro-Credits, timestamped doubts, anonymous feedback, chat, PDF certificates). |

## How Attention Is Measured

NeuroSync fuses several signals from 468 facial landmarks and 10 iris points:

- **Eye Aspect Ratio (EAR)** for eyelid closure and drowsiness
- **Iris gaze alignment** for where the student is looking
- **Head orientation (Euler angles)** for turning away
- **Blink cadence** over a 60-second window

A tri-state model with hysteresis classifies the student as **FOCUSED**, **DISTRACTED** or **AWAY**.

## Tech Stack

- **Frontend:** Dual-theme (Light/Dark) Neumorphic web application
- **Browser extension:** Chrome Manifest V3 (origin-verified `postMessage` bridge)
- **Computer vision:** Google MediaPipe Face Mesh (WASM SIMD)
- **Backend:** FastAPI (Python 3.13), asynchronous, WebSocket telemetry
- **Database:** SQLAlchemy 2.0 with SQLite (WAL mode); PostgreSQL supported
- **Auth:** bcrypt, PyJWT (HS256), Google OAuth (GIS)

## System Highlights

- 18-table database schema
- 86 API routes
- 154 automated checks
- Validated with latency profiling and 300 controlled biometric trials

## Requirements

**Minimum:** 64-bit dual-core 2.0 GHz CPU, 4 GB RAM, 720p webcam (30 FPS), 500 MB free disk space, 256 Kbps connection.
**Recommended:** Quad-core 2.8 GHz+, 8 to 16 GB RAM, 2 Mbps+ connection. No dedicated GPU needed.

## Project Structure

> *Update this section to match the actual folders in the repository.*

```
NeuroSync/
├── backend/        # FastAPI server, database models, API routes
├── frontend/       # Student / Teacher / Admin web dashboards
├── extension/      # Chrome Manifest V3 extension
├── README.md
└── .gitignore
```

## Getting Started

> *Update the commands below to match your project.*

**1. Clone the repository**
```bash
git clone https://github.com/rohitkr-dev45/NeuroSync.git
cd NeuroSync
```

**2. Set up the backend**
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux
pip install -r requirements.txt
```

**3. Configure environment variables**

Create a `.env` file (never commit it) with:
```
JWT_SECRET=your_secret_here
GOOGLE_CLIENT_ID=your_google_client_id
DATABASE_URL=sqlite:///./neurosync.db
```

**4. Run the server**
```bash
uvicorn main:app --reload
```

**5. Load the Chrome extension**
1. Open `chrome://extensions`
2. Turn on **Developer mode**
3. Click **Load unpacked** and select the `extension` folder

## Privacy

- Camera frames stay in the browser's memory and are discarded right after landmark calculation.
- Only compact numeric attention scores are sent to the server.
- No video is recorded, stored or transmitted.

## Author

**Rohit Kumar**
GitHub: [@rohitkr-dev45](https://github.com/rohitkr-dev45)

---

*NeuroSync: learning that pays attention to the learner.*
