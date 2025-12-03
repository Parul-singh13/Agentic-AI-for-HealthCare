# 🏥 **Agentic AI for Healthcare**

### *An AI-driven patient assistant for diagnosis support, appointment scheduling, medication management, and telehealth automation.*

## 🚀 **Overview**

**Agentic AI for Healthcare** is a full-stack intelligent healthcare assistant that helps patients manage their medical journey seamlessly.
The platform allows users to:

✔ Upload **images or symptom videos**
✔ Automatically **transcribe audio**, extract medical terms, and generate condition predictions
✔ View **AI-based skin disease severity**, top matches, and recommended next steps
✔ Automatically schedule appointments with the best doctor
✔ Manage medication refills
✔ Store and view past appointments
✔ Enable telehealth sessions with auto-prefilled notes

The app is built with **HTML + Tailwind + JavaScript (frontend)** and connects to a **Flask-based AI backend** for real-time analysis (Render-deployed).

## ✨ **Key Features**

### 🩺 **1. AI Skin Disease Screening**

* Upload an **image** or **video**
* Extracts symptoms via:

  * **Whisper-like audio transcript**
  * **Keyword-to-disease similarity matching**
* Shows:

  * Top predicted condition
  * Confidence %
  * Severity level
  * Next recommended medical action
  * Top 5 disease matches

---

### 🎙️ **2. Automated Symptom Transcription**

* Uses a Whisper-style transcript (mocked for demo)
* Extracts medical keywords
* Maps them to dermatology conditions
* Generates a structured summary auto-filled into appointment notes

---

### 📅 **3. Intelligent Appointment Scheduling**

* Auto-selects best doctor based on:

  * predicted condition
  * urgency
  * specialty match
* Shows:

  * Next available slot
  * Best match slot
* Allows one-click appointment confirmation
* Stores appointment history

### 💊 **4. Medication Refill Manager**

* Track medicines
* Request refills
* Auto-update refill status (Requested → Pending → Approved)

### 📞 **5. Telehealth Module**

* Auto-populates doctor name, time, and condition summary
* Shows shared images/videos & transcript
* Includes visit details for pre-consultation notes

## 🏗️ **Tech Stack**

### **Frontend**

* HTML5
* Tailwind CSS
* Vanilla JavaScript
* Lucide Icons
* Vercel Deployment

### **Backend**

* Python
* Flask
* Whisper-style transcript simulation
* Keyword extraction (NLP)
* Disease matching algorithm
* Deployed on Render

---

## 🧠 **AI Modules**

### 🔍 **1. Keyword-Disease Matching Engine**

Uses:

* Phrase-level matching
* Fuzzy similarity scoring
* Confidence normalization
* Severity classification

### 🖼️ **2. Image Prediction**

Randomized constructs simulate:

* Condition class
* Confidence
* Severity
* Top-5 predictions

## 🔧 **Project Structure**

```
Agentic-AI-for-HealthCare/
│
├── api.py                   # Flask backend
├── Disease_match.py         # Keyword matching logic
├── Keywords/                # Text files containing disease keywords
├── medicas.db               # Local DB for appointments (optional)
├── Raw_video1.mp4           # Sample media file
├── frontend/
│   ├── index.html           # Full UI dashboard
│   ├── assets/              # Images, CSS, etc.
│
├── requirements.txt
├── Procfile                 # For Render deployment
└── README.md
```


## 🌐 **Live Deployment**

🔗 `https://healthcare-followup-ai.vercel.app`


## 🛠️ **Installation & Running Locally**

### **1. Clone the repository**

```bash
git clone https://github.com/Disha4346/Agentic-AI-for-HealthCare.git
cd Agentic-AI-for-HealthCare
```

### **2. Set up backend**

```bash
pip install -r requirements.txt
python api.py
```

### **3. Run frontend**

Open `frontend/index.html` in your browser
(or serve with Live Server)

## 🧪 **Future Enhancements**

* Real Whisper transcription using OpenAI API
* Actual VGG19 model deployment
* Agentic AI chain for personalized diagnosis plans
* Doctor dashboard for receiving patient data
* EMR integration

## 🤝 **Contributors**

* **Prerita Saini**

* **Disha Gupta**

* **Isha Vashishtha**

* **Parul Singh**
