<div align="center">
  <h1>ResQNet</h1>
  <p><em>AI-Powered, Blockchain-Verified Emergency Response & Volunteer Coordination System</em></p>
  
  ![Status](https://img.shields.io/badge/Status-In%20Development-blue)
  ![License](https://img.shields.io/badge/License-MIT-green)
  ![Ethereum](https://img.shields.io/badge/Network-Sepolia%20Testnet-627EEA?logo=ethereum)
  ![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?logo=react)
  ![Node.js](https://img.shields.io/badge/Backend-Express%20%2B%20Node-339933?logo=nodedotjs)
  ![Python](https://img.shields.io/badge/AI%2FVoice-FastAPI%20%2B%20Python-3776AB?logo=python)
</div>

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [Blockchain & Smart Contracts](#-blockchain--smart-contracts)
- [How It Works — End to End Flow](#-how-it-works--end-to-end-flow)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [Team](#-team)
- [License](#-license)

---

## 📖 Project Overview
**ResQNet** is a next-generation emergency response system that bridges the gap between distressed individuals, local volunteers, and official dispatchers. By integrating Artificial Intelligence, real-time geocoding, and Blockchain technology, ResQNet eliminates the inefficiencies of traditional manual dispatch systems.

### **Why ResQNet?**
Unlike existing 911/SOS systems that rely purely on manual operator routing, ResQNet:
1. **Understands Human Panic:** Uses AI voice transcription and NLP to extract key details from distressed callers instantly.
2. **Prioritizes Intelligently:** Uses Machine Learning to score the credibility and priority of the request, filtering out spam.
3. **Dispatches Instantly:** Automatically assigns the nearest available volunteer using Haversine distance formulas based on real-time geocoding.
4. **Ensures Accountability:** Writes all SOS request milestones to an Ethereum smart contract, guaranteeing transparency, preventing data tampering, and rewarding successful volunteer rescues with cryptocurrency micro-transactions.

---

## ✨ Key Features
- 📞 **AI-Powered Voice Call SOS:** Integration with Twilio and OpenAI Whisper transcribes emergency phone calls in real-time.
- 🧠 **Smart NLP & ML Scoring:** Google Gemini extracts location, keywords, and summary, while local Scikit-Learn ML models score the priority and credibility of the caller.
- 📍 **Automatic Volunteer Assignment:** Calculates the Haversine distance to find and assign the nearest active volunteer instantly upon SOS creation.
- 🗺️ **Intelligent Geocoding:** Automatically converts rough text locations (e.g., "near the petrol pump") into precise lat/long coordinates using Nominatim fallback logic.
- ⛓️ **Blockchain-Verified Records:** Every state change (Created, Assigned, Volunteer Reported, Completed) is permanently logged on the Ethereum Sepolia network.
- 💰 **ETH Micro-Rewards:** Volunteers are financially incentivized for verified rescues with automatic ETH payouts executed via smart contracts.
- 📊 **Real-Time Admin Dashboard:** A sleek, tactical map interface for admins to monitor live SOS requests, system health, and volunteer locations.
- 🔐 **Role-Based Access Control:** Distinct interfaces and permissions for Users, Volunteers, and Admins.
- 🛡️ **Volunteer Verification Workflow:** A multi-step verification process where volunteers report completion on the ground, and admins finalize the record to prevent fraud.

---

## 🏗 System Architecture

```text
  [Distressed User] 
        │
   (Phone Call)
        ▼
 ┌──────────────────────────────────────┐
 │         twilio + resqnet-call        │
 │  (FastAPI, Whisper, Gemini, ML)      │
 └──────────────────┬───────────────────┘
                    │ (JSON Payload: Priority, Location, Transcript)
                    ▼
 ┌──────────────────────────────────────┐       ┌────────────────────┐
 │             Backend API              │ ────► │ MongoDB (Mongoose) │
 │     (Express.js, Ethers.js, Node)    │       │ (Users, SOS, Vols) │
 └─────────┬──────────────────┬─────────┘       └────────────────────┘
           │                  │
    (Auto-Assigns Nearest)    │ (Writes Tx)
           ▼                  ▼
 ┌──────────────────┐ ┌──────────────────────────────────────────┐
 │   path Engine    │ │        Smart Contract (Ethereum)         │
 │     (OSRM)       │ │      (Logging, ETH Mcro-Rewards)         │
 └──────────────────┘ └──────────────────────────────────────────┘
           ▲
           │ (WebSocket / API Polling)
           ▼
 ┌──────────────────────────────────────┐
 │        new-frontend (React)          │
 │   (Admin Dashboard, Tactical Map)    │
 └──────────────────────────────────────┘
```

---

## 💻 Tech Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React, TypeScript, Vite, TailwindCSS | High-performance, tactical UI dashboard and component rendering |
| **Backend** | Node.js, Express, Mongoose | REST API handling, geospatial queries ($near), system orchestration |
| **Database** | MongoDB | Persistent storage for users, volunteers, and application state |
| **Blockchain** | Solidity, Ethers.js, Hardhat | Smart contract deployment and interaction on the Sepolia testnet |
| **AI / NLP** | Google Gemini (2.5 Flash), Scikit-Learn | Context extraction, emergency categorization, and priority ML scoring |
| **Voice / Speech** | Twilio, OpenAI Whisper | Handles incoming voice calls and converts speech-to-text |
| **Geocoding & Maps**| OpenStreetMap (Nominatim), Leaflet | Translating textual locations to coords, rendering the frontend Tactical Map |

---

## 📁 Project Structure

```text
GlyphCoders/
├── backend/            # Express.js API, MongoDB models, assignment logic, blockchain sync
├── contracts/          # Solidity smart contracts (ResQNetProtocol.sol)
├── new-frontend/       # React + Vite application (Admin Dashboard, SOS Feed, Tactical Map)
├── resqnet-call/       # Python FastAPI service for Twilio call handling & ML/AI inference
├── scripts/            # Hardhat deployment and verification scripts (deploy.js, verify.js)
├── test/               # Smart contract test suites (TBD)
├── hardhat.config.js   # Configuration for Ethereum network and contract deployment
└── package.json        # Main project manifest with cross-workspace npm scripts
```

---

## 🚀 Complete Local Running Guide

This guide uses Windows PowerShell. Commands assume your current directory is the `GlyphCoders` project root (the folder containing this README and root `package.json`). For macOS/Linux, replace PowerShell activation with `source .venv/bin/activate`.

### Requirements
- Node.js 18 or newer and npm
- Python 3.10 or newer (needed only for the voice/AI service)
- MongoDB Atlas connection string or local MongoDB (needed for SOS and volunteer APIs)
- Optional: Twilio account and phone number, Gemini API key, ngrok, Sepolia RPC endpoint and funded test wallet

Check installations:
```powershell
node --version
npm --version
py --version
```

### 1. Install Node dependencies
From the project root:
```powershell
npm install
npm --prefix backend install
npm --prefix new-frontend install
```

### 2. Configure environment
Copy the templates, then edit the resulting files with your own values. Do not commit `.env` files or share private keys.
```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
Copy-Item new-frontend/.env.example new-frontend/.env
Copy-Item resqnet-call/.env.example resqnet-call/.env
```

Minimum backend setup: set `MONGO_URI` in `backend/.env` to a working MongoDB connection string. `PORT=5000` and `CLIENT_URL=http://localhost:3000` are the local defaults (set them explicitly if desired). Without MongoDB the server can start and `/api/health` responds, but SOS and volunteer routes return 503.

The frontend `.env` should contain `VITE_API_URL=http://localhost:5000`. The root `.env` is only needed for Hardhat deployment/verification: set `RPC_URL`, `PRIVATE_KEY` (test wallet only), and optionally `ETHERSCAN_API_KEY`. Blockchain integration in the backend additionally needs `RPC_URL`, `PRIVATE_KEY`, and `CONTRACT_ADDRESS` in `backend/.env`. Twilio SMS requires `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and either `TWILIO_FROM_NUMBER` or `TWILIO_MESSAGING_SERVICE_SID` in `backend/.env`.

The voice/AI service is optional. Set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `GEMINI_API_KEY` and, if needed, `BACKEND_URL` in `resqnet-call/.env`. Install it on Windows:
```powershell
Set-Location resqnet-call
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Set-Location ..
```
If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process Bypass` in that terminal and activate again. Whisper also requires ffmpeg installed and available on `PATH`.

### 3. Start the application
Open three PowerShell terminals at the project root. Start each service:

Terminal 1, backend API:
```powershell
npm run backend
```

Terminal 2, web app:
```powershell
npm run frontend
```
Vite serves the app at `http://localhost:3000`.

Terminal 3, optional voice/AI API (activate its venv first):
```powershell
Set-Location resqnet-call
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```
Open `http://localhost:8000/docs` for its API page. For live Twilio calls, expose port 8000 with ngrok (`ngrok http 8000`) and set the Twilio incoming voice webhook to `https://YOUR-NGROK-DOMAIN/twilio/incoming` using POST. Keep the service and ngrok process running.

### 4. Check services
```powershell
Invoke-RestMethod http://localhost:5000/api/health
Invoke-RestMethod http://localhost:5000/
Invoke-RestMethod http://localhost:8000/health
```
The voice health endpoint only applies when that optional service is running. Open `http://localhost:3000` to use the frontend.

### Smart contracts (optional)
From project root, compile contracts:
```powershell
npm run contracts:compile
```
Deploy to Sepolia only after root `.env` has valid `RPC_URL` and a test wallet `PRIVATE_KEY` with Sepolia ETH:
```powershell
npm run contracts:deploy
```
Copy the deployed address into `CONTRACT_ADDRESS` in `backend/.env`, then restart the backend. Verification (requires Etherscan key and deployed address/config supported by `scripts/verify.js`):
```powershell
npm run contracts:verify
```

### Useful commands
```powershell
npm run build                 # build frontend
npm --prefix new-frontend run lint  # TypeScript check
npm --prefix backend start    # backend without nodemon
```

To stop a service, press `Ctrl+C` in its terminal. If a port is occupied, close the existing process using it or change the service port and matching frontend/API configuration.

---

## 🔌 API Endpoints
*Note: A complete Postman collection is TBD. Here are the core exposed endpoints handled by the Express backend.*

| Method | Route | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | System health check (DB + Blockchain connection status) | No |
| `GET` | `/api/sos` | List all SOS complaints (sorted by newest) | Yes (Admin/Vol) |
| `POST` | `/api/sos` | Create a new SOS record manually or via `resqnet-call` | No |
| `PUT` | `/api/sos/:id/assign` | Manually assign a volunteer to an SOS | Yes (Admin) |
| `GET` | `/api/sos/:id/assignment` | Get rich assignment details and volunteer distance | Yes |
| `PUT` | `/api/sos/:id/volunteer-confirm` | Volunteer marks the operation as complete on-ground | Yes (Volunteer) |
| `PUT` | `/api/sos/:id/admin-confirm` | Admin finalizes record and triggers ETH payout | Yes (Admin) |
| `POST` | `/api/volunteers` | Register a new volunteer with their Ethereum wallet | No |
| `GET` | `/api/volunteers` | List all available registered volunteers | Yes (Admin) |
| `GET` | `/api/web3/status` | Check the ResQNetProtocol contract variables | No |
| `GET` | `/api/web3/reputation/:wallet`| Fetch the resolved reputation score of a volunteer | No |

---

## ⛓️ Blockchain & Smart Contracts

The `ResQNetProtocol.sol` smart contract acts as an immutable ledger and escrow for the system.
- **Auditable Lifecycle:** When an SOS is created, assigned, updated by a volunteer, and finalized, a transaction is written to the blockchain containing a hash of the operation.
- **Financial Incentivization:** Upon successful confirmation of an emergency resolution by an Admin, the smart contract automatically transfers a predefined amount of ETH (`rewardAmount`) to the Volunteer's registered wallet.
- **Verification:** Users can independently verify the `completedTxHash` through Etherscan to guarantee that response times and records have not been altered in the central database.
- **Network:** Currently deployed on the Ethereum **Sepolia Testnet**.

---

## 🔄 How It Works — End to End Flow

1. **The Emergency Occurs:** A user urgently dials the Twilio ResQNet number. 
2. **AI Processing:** The `resqnet-call` engine engages. The caller speaks, Whisper transcribes the speech, and Gemini identifies the situation (e.g., "Fire at Alkapuri"). The local ML model cross-checks the transcript to assign a high 'Credibility' and 'Critical' priority score.
3. **Dispatch:** The Python service sends JSON to the Express Backend.
4. **Geocoding & Auto-Assignment:** The backend silently translates the text location into exact `[lat, lng]` coordinates. The system runs a geospatial query, calculates the Haversine distance, and assigns the SOS to the nearest available registered volunteer. An SMS is immediately dispatched to the volunteer.
5. **Blockchain Logging:** The Express Backend calls the `createSOS` and `assignVolunteer` functions on the Sepolia smart contract.
6. **Resolution:** The volunteer arrives at the scene, resolves the issue, and reports "Completed" via their user interface.
7. **Settlement:** The Admin reviews the volunteer's field notes on the Tactical Dashboard and clicks "Finalize Completed". The smart contract increments the Volunteer's reputation and transfers ETH micro-rewards directly to their MetaMask wallet. The volunteer is released back into the available pool.

---

## 🖼 Screenshots

*Landing Page with Project Overview*
![Landing Page](screenshots/landing.png)

*Tactical Dashboard showing live SOS Feeds and ML confidence metrics*
![Admin Dashboard](screenshots/dashboard.png)

*Detailed view of an individual SOS with map*
![SOS Request](screenshots/sos.png)

---

## 🤝 Contributing
Contributions make the open-source community an amazing place to learn, inspire, and create.
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👥 Team

| Name | Role | GitHub |
| :--- | :--- | :--- |
| **Name TBD** | Full-Stack Developer | [Link](#) |
| **Name TBD** | AI/ML Engineer | [Link](#) |
| **Name TBD** | Blockchain Specialist| [Link](#) |

---

## 📄 License
This project is licensed under the MIT License - see the `LICENSE` (or `package.json`) file for details.
