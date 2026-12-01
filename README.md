# LifeLens

LifeLens helps students and early-career professionals think through graduate school, job offers, and startup decisions. This is my fork of [our team’s hackathon project](https://github.com/adityapathak-dev/LIfeLens). I led frontend integration. I built the React intake forms and progress indicators and connected the interface to the team’s Express API.

## Try the Job Offer form

With Node.js and npm installed, you can run the frontend without an account or model key. Tested with Node 20.11.0.

```bash
git clone --depth 1 https://github.com/hub-mayank/LIfeLens.git
cd LIfeLens/frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open http://127.0.0.1:5173, choose **Job Offer**, and enter **Frontend intern** in **Role / Job Title**. The count changes from **0/11** to **1/11**. Clear the field and it returns to **0/11**.

[Read the form](frontend/src/ContextIntake.jsx) · [Trace the API client](frontend/src/api.js) · [Inspect the Express chat route](backend/src/chatRoute.js)

### Team & my contribution

Built for the USAII® Global AI Hackathon 2026 — College Track Finalist (ranked 43/424). This repository is a fork of the team repo ([adityapathak-dev/LIfeLens](https://github.com/adityapathak-dev/LIfeLens)).

**Team:** Aditya Pathak, Parth Sarthi, Tejas Dhadich, Mayank Rajput

**My role — Integration Lead:** built the React (Vite) frontend — staggered intake forms, live progress tracking and real-time exam discovery UI — wired to the stateless Express REST API.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client [React Frontend + Vite]
        A[Decision Selector] --> B[Dynamic Context Intake]
        B -->|Staggered Load & Progress Bar| C[Interactive Chat Interface]
        C -->|Dossier Display| D[Structured Analysis Dossier]
        C -->|Distress Detection| E[Counselor Handoff Card]
    end

    subgraph Server [Node.js + Express]
        F[stateless /api/chat Route]
        G[Real-time Exam Discovery /api/exams]
        H[Idea Meter /api/idea-meter]
        I[Resume ATS Evaluator /api/resume]
    end

    subgraph LLM_Client [Swappable Inference Clients]
        J[Groq Llama 3.3 70B]
        K[OpenAI GPT-4o-Mini]
        L[Anthropic Claude 3.5 Sonnet]
    end

    Client -->|User Context + Chat History| Server
    Server -->|Context Bootstrap + Guardrails| LLM_Client
    LLM_Client -->|Structured JSON Response| Server
    Server -->|Sanitized JSON Response| Client
```

---

## ✨ Key Features

### 1. Merged Premium UI/UX
*   **Staggered Entrance Animations:** Inputs slide up with staggered fade-in sequences on mount for a fluid user experience.
*   **Dynamic Progress Tracking:** Sequential progress bars show filled/total inputs specific to the active decision path in real-time.
*   **Auto-Growing Textareas:** Text areas (Colleges, Companies, Description, and Skills) grow dynamically to fit text, eliminating scrollbars.
*   **Theme-Aware Custom Selects:** Dropdowns are backed by custom React select elements with smooth spring popovers and click-outside close handlers.

### 2. Intelligent Data Validations
*   **Real-time Exam Discovery:** Dynamic lookup based on selected country and target degree (e.g., matching JEE/BITSAT for B.Tech in India, SAT/GRE in the USA).
*   **Score Bounds Validation:** Sanitizes scores/ranks and displays instant feedback if scores are out of bounds.
*   **Preserved Master Exam Database:** Degree selection recommends specific exams (flagging them as "Best Match") without hiding others.

### 3. Human-in-the-Loop & Safety Guardrails
*   **No-Recommendation Guardrail:** The AI is strictly barred from telling you what to choose; it makes the tradeoffs visible using conditional framing.
*   **Distress Handoff:** Instantly connects the user to professional, localized academic or career counselors (UCAS in the UK, College Board in the US, iCall in India).
*   **Confidence Stamp:** Downgrades the analysis rating (`low`/`medium`/`high`) if crucial details are left empty.

---

## 📂 Project Structure

```bash
├── backend/
│   ├── src/
│   │   ├── chatPrompts.js      # System instructions for each decision path
│   │   ├── chatRoute.js        # Stateless Express chat endpoint
│   │   ├── counselors.js       # Country-to-counselor lookup directory
│   │   ├── examDatabase.js     # Master competitive exam dataset
│   │   ├── examDiscoveryRoute.js # Real-time exam lookup & recommendation logic
│   │   ├── llmClient.js        # Swappable LLM clients (Groq/OpenAI/Anthropic)
│   │   └── server.js           # Server initializer (Runs on port 4000)
├── frontend/
│   ├── src/
│   │   ├── App.jsx             # Main React entry point
│   │   ├── ChatAdvisor.jsx     # Multi-turn chat & dossier interface
│   │   ├── ContextIntake.jsx   # Staggered intake forms & progress bars
│   │   ├── CountrySelect.jsx   # Custom country autocomplete dropdown
│   │   ├── DegreeSelect.jsx    # Custom degree selector component
│   │   ├── ResumeChecker.jsx   # AI Resume ATS evaluation card
│   │   ├── IdeaMeter.jsx       # Interactive AI Startup idea validator
│   │   └── styles.css          # Premium design system & CSS rules
└── docs/                       # Technical specs & handoff documentation
```

---

## 🚀 Running the Application Locally

### 1. Run the Backend Server
1. Navigate to the `backend/` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   *Open `.env` and fill in your API key (`GROQ_API_KEY` is highly recommended and pre-configured for free-tier Llama 3.3 inference).*
4. Start the server:
   ```bash
   npm start
   ```
   *The backend will run on `http://localhost:4000`.*

### 2. Run the Frontend Development Server
1. Navigate to the `frontend/` directory:
   ```bash
   cd ../frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Launch the development server:
   ```bash
   npm run dev
   ```
   *The client will start on `http://localhost:5173` and proxy request endpoints to the Node backend.*
