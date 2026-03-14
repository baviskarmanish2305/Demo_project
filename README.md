# 🛡️ PhishGuard: Zero-Day Threat Interception Terminal

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109.2-009688.svg)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.4.1.post1-F7931E.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**PhishGuard** is an AI-powered, proactive browser defense system designed to intercept zero-day phishing, malware, and defacement threats in real-time. Operating on a strictly zero-knowledge architecture, the system utilizes structural URL vectorization, Natural Language Processing (NLP), and Computer Vision to neutralize threats before user compromise.

### 🔴 **[Live Demo](https://phishguard-redshield.netlify.app/)** *(Click the link to test the application)*

---

*This repository contains the proprietary backend infrastructure and machine learning pipeline engineered*

---

## 🚀 The Arsenal (Core Features)

### 1. The AI Brain (Multi-Class Classifier)
* **Algorithm:** Logistic Regression with TF-IDF Vectorization.
* **Dataset:** Trained on Kaggle's premium dataset (95,000+ Phishing URLs, 96,000+ Defacement URLs).
* **Performance:** Achieves **92.12% accuracy** with inference routing completed in **<10 milliseconds** via a stateless FastAPI cloud architecture.

### 2. The Quishing Vault (Computer Vision)
* **Mechanism:** Headless `OpenCV` integration dynamically pads, processes, and extracts malicious Base64 payloads hidden inside QR codes.
* **Impact:** Neutralizes offline visual attacks (Quishing) that traditional text-based URL scanners cannot detect.

### 3. Email Wiretap Engine (NLP)
* **Psychological Profiling:** Scans email bodies for high-pressure urgency triggers and covert financial fraud requests (wire transfers, crypto).
* **Header Forensics:** Automatically detects "Reply-To" and "From" domain mismatches standard in corporate spear-phishing.

### 4. Active Browser Shield (DOM & Heuristics)
* **Time-Bomb Trap:** Injects a `MutationObserver` to monitor the DOM tree for late-loading, dynamic phishing fields.
* **Homograph Interceptor:** Translates and severs Punycode (`xn--`) attacks to prevent visual domain spoofing.
* **Zero-Latency Whitelist:** Hardcoded bypasses for verified top-tier brands and academic (`.ac.in`) domains.

### 5. Automated Damage Control Protocol
In the event of user compromise, the system generates an immediate incident response sequence (Sever WiFi, Isolate Device, Freeze Accounts, Audit Email Rules) to stop data exfiltration.

---

## 🛠️ Technology Stack

* **Machine Learning:** Scikit-Learn, Pandas, NumPy, OpenCV
* **Backend:** Python 3.11, FastAPI, Uvicorn (Deployed on Render)
* **Frontend / Extension:** HTML5, CSS3, JavaScript, Chrome Manifest V3 API
* **Deployment:** Netlify (Frontend), Render (Backend API)

---

## ⚙️ Infiltration Protocol (Local Setup)

### Backend (FastAPI Server)
1. Clone the vault:
   ```bash
   git clone [https://github.com/your-github-username/PhishGuard.git](https://github.com/your-github-username/PhishGuard.git)
   cd PhishGuard/backend
   ```
2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3. Initialize the AI Server:
    ```bash
    uvicorn app:app --reload
    ```
### Frontend (Chrome Extension)
1. Open Chromium browser and navigate to ```chrome://extensions```
2. Enable Developer mode in the top right corner.
3. Click Load unpacked and select the ```PhishGuard_Extension``` folder.

## 🔒 Privacy Architecture

PhishGuard operates on a Zero-Knowledge Paradigm. URL extraction and homograph decoding happen locally on the client. The AI model processes vectors in memory via the stateless FastAPI server and instantly purges the data. No browsing history, PII, or target data is ever logged, stored, or sold.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

### Contact

Your Name - [MANISH BAVISKAR](https://www.linkedin.com/in/manishbaviskar)