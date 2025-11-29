# 🌾 **AgriSense AI — Mock IoT Prototype Development Plan**

## 🗓️ Project Duration: 4 Weeks (can be compressed to 2 weeks if intense)

---

## **PHASE 0 — Project Setup & Environment Configuration (Day 1–2)**

### 🎯 Objective:

Lay down the foundation on your Debian machine for backend, frontend, and database.

### 🛠️ Activities:

* Initialize Git repository and `.env` setup
* Create Flask virtual environment
* Install PostgreSQL and create database `agrisense_db`
* Set up Node.js + React + TailwindCSS frontend
* Initialize Docker (optional for later deployment)

### ⚙️ Commands (Debian-ready)

```bash
sudo apt update && sudo apt install python3-venv postgresql npm
python3 -m venv venv && source venv/bin/activate
pip install flask flask-cors psycopg2-binary scikit-learn
npx create-react-app frontend
cd frontend && npm install -D tailwindcss && npx tailwindcss init
```

### ✅ Deliverables:

* `.env` file
* Working backend and frontend skeletons
* Database schema initialized

---

## **PHASE 1 — Mock IoT Sensor Simulation (Day 3–5)**

### 🎯 Objective:

Generate continuous fake sensor readings that look real.

### 🛠️ Activities:

* Build `mock_sensor_data.py` to produce synthetic readings (moisture, pH, humidity, temp)
* Connect Flask route `/api/sensors/live` that streams JSON data
* Store values periodically in PostgreSQL (or Firebase alternative)
* Validate timestamps and units

### 📊 Expected Output:

Real-time data stream accessible via browser or API test tool.

---

## **PHASE 2 — AI Logic Simulation (Day 6–8)**

### 🎯 Objective:

Simulate AI predictions and advisory logic.

### 🛠️ Activities:

* Create simple rule-based and ML-based endpoints:

  * `/api/advice` → returns text advice
  * `/api/yield` → predicts yield score
* Use scikit-learn’s LinearRegression for mock yield prediction
* Store model in `models/` directory and integrate with Flask

### 📈 Expected Output:

Backend returns meaningful, human-readable farm advice based on sensor inputs.

---

## **PHASE 3 — React Dashboard (Day 9–13)**

### 🎯 Objective:

Build the interactive farmer dashboard.

### 🛠️ Activities:

* Create dashboard page with:

  * Real-time sensor charts (Recharts or Chart.js)
  * Advice panel (text + icons)
  * “Ask AgriSense” chatbot widget
* Integrate with Flask API endpoints using `fetch`
* Style using TailwindCSS

### 💡 Extra:

Add a fake “Capture Image” button → display pre-set AI disease classification (simulated output).

### ✅ Deliverables:

* Interactive dashboard showing live-updating mock data
* Advice panel dynamically changes as sensor data updates

---

## **PHASE 4 — Chatbot & Voice Assistant (Day 14–16)**

### 🎯 Objective:

Enable a basic text-based (and optionally voice) chatbot.

### 🛠️ Activities:

* Implement `/api/chatbot` endpoint in Flask (keyword-based logic)
* Add chat interface in frontend
* Optionally integrate Coqui.ai or Google TTS/STT for audio responses

### 🎙️ Expected Output:

Farmer can type “Should I water my crops?” and receive intelligent mock advice.

---

## **PHASE 5 — Deployment & Exhibition Prep (Day 17–20)**

### 🎯 Objective:

Host the full prototype and make it exhibition-ready.

### 🛠️ Activities:

* Host Flask backend on Render or Railway
* Host React frontend on Netlify or Vercel
* Connect endpoints correctly
* Record live demo videos showing dashboard and chatbot
* Print poster and prepare pitch deck

### ✅ Deliverables:

* Working public URLs:

  * Backend: `https://agrisense-backend.onrender.com`
  * Frontend: `https://agrisense-ai.netlify.app`
* Slide deck and poster ready for demo

---

# 🧰 **Tech Stack Summary**

| Layer                         | Tool                                | Purpose                                    |
| ----------------------------- | ----------------------------------- | ------------------------------------------ |
| **Frontend**                  | React + TailwindCSS                 | Live dashboard, charts, chatbot UI         |
| **Backend**                   | Flask (Python)                      | Mock IoT data API + AI logic               |
| **Database**                  | PostgreSQL                          | Stores synthetic sensor data & predictions |
| **ML**                        | Scikit-learn + Numpy                | Simulated AI logic                         |
| **Deployment**                | Render / Railway / Netlify / Vercel | Cloud hosting                              |
| **Visualization**             | Recharts / Chart.js                 | Real-time graphs                           |
| **Auth / Storage (optional)** | Firebase                            | If user management needed                  |
| **Version Control**           | Git + GitHub                        | Team collaboration                         |
| **OS**                        | Debian (Stable)                     | Development environment                    |

---

# 📁 **Recommended Project Tree Structure**

```
agrisense-ai/
├── backend/
│   ├── app.py
│   ├── mock_sensor_data.py
│   ├── models/
│   │   └── yield_predictor.pkl
│   ├── routes/
│   │   ├── sensors.py
│   │   ├── advice.py
│   │   └── chatbot.py
│   ├── db/
│   │   ├── schema.sql
│   │   └── connection.py
│   ├── utils/
│   │   ├── data_generator.py
│   │   └── helpers.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── SensorChart.jsx
│   │   │   ├── AdvicePanel.jsx
│   │   │   └── Chatbot.jsx
│   │   ├── pages/
│   │   │   └── Home.jsx
│   │   ├── App.jsx
│   │   ├── index.js
│   │   └── styles/
│   │       └── index.css
│   ├── public/
│   │   └── mock-data/
│   ├── tailwind.config.js
│   ├── package.json
│   └── Dockerfile
│
├── docs/
│   ├── project_timeline.md
│   ├── architecture_diagram.png
│   ├── pitch_deck.pptx
│   └── poster_design.pdf
│
├── .env
├── docker-compose.yml
└── README.md
```

---

# 🧭 **After Exhibition — Next-Stage Roadmap**

| Phase   | Upgrade                                                         |
| ------- | --------------------------------------------------------------- |
| Stage 1 | Replace mock sensor data with ESP32 real sensor nodes           |
| Stage 2 | Fine-tune real AI models (crop disease CNN, soil prediction ML) |
| Stage 3 | Integrate Twilio/Africa’s Talking for SMS advisory              |
| Stage 4 | Launch pilot with co-op farmers in Uganda                       |

---
