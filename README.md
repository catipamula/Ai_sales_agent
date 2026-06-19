# 🤖 AI Call Agent

An AI-powered voice sales agent that conducts intelligent phone conversations, answers student queries, promotes courses, and automates demo bookings using Twilio and Google Generative AI.

---

## 📌 Overview

AI Call Agent is designed to automate student interactions through voice calls. It can answer course-related questions, maintain multi-turn conversations, handle objections, and schedule demo classes without human intervention.

---

## ✨ Features

* 🎙️ AI-powered voice conversations
* 📞 Twilio Voice API integration
* 🧠 Intelligent question answering
* 📚 Knowledge-base-driven responses
* 📅 Automated demo booking system
* 💬 Multi-turn conversational memory
* 🎯 Sales intelligence and objection handling
* 🌐 Web dashboard for triggering calls
* 🌍 Hindi-English bilingual support
* 🔄 Simulation mode for testing

---

# 🏗 Project Structure

```text
AI_CALL/
│
├── app.py                     # Main Flask application
├── call.py                    # Outbound call handler
├── booking_system.py          # Booking management
├── course_booking.py          # Course selection flow
├── knowledge_base.py          # FAQs and course information
├── question_answerer.py       # Question classification and response generation
├── sales_intelligence.py      # Sales prompts and follow-ups
├── student_bookings.json      # Booking records
├── requirements.txt
├── templates/
├── static/
├── .env
├── .env.example
└── README.md
```

---

# 🛠 Tech Stack

### Backend

* Python
* Flask

### AI & NLP

* Google Generative AI
* Prompt Engineering
* Knowledge Base System

### Voice Processing

* Twilio Voice API

### Frontend

* HTML
* CSS
* JavaScript

### Configuration

* python-dotenv

### Testing

* Simulation Mode
* ngrok

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/catipamula/Ai_sales_agent.git

cd Ai_sales_agent
```

## Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / Mac

```bash
python -m venv venv

source venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ⚙ Environment Variables

Create a `.env` file:

```env
# Twilio Configuration
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_FROM_NUMBER=+1234567890
VOICE_WEBHOOK_URL=https://your-ngrok-url.ngrok.io/voice

# Google AI API
GOOGLE_API_KEY=your_google_api_key

# Simulation Mode
SIMULATE_MODE=false
```

---

# ▶ Running the Application

Start Flask server:

```bash
python app.py
```

Server runs on:

```text
http://localhost:5000
```

Expose it using ngrok:

```bash
ngrok http 5000
```

Update:

```env
VOICE_WEBHOOK_URL=https://your-ngrok-url.ngrok.io/voice
```

---

# 🔄 Conversation Flow

```text
Greeting
   ↓
Interest Detection
   ↓
Course Selection
   ↓
Question Answering
   ↓
Demo Interest
   ↓
Schedule Demo
   ↓
Collect Student Details
   ↓
Booking Confirmation
   ↓
Call Complete
```

Students can ask about:

* Course syllabus
* Fees
* Placements
* Projects
* Internships
* Batch timings
* Duration
* Career opportunities

---


**sales_intelligence.py**

Provides:

* Lead nurturing
* Objection handling
* Smart follow-ups
* Conversation strategies

---

## Booking System

**booking_system.py**

Handles:

* Demo scheduling
* Date validation
* Time slot management
* Booking confirmations

---

## Course Booking

**course_booking.py**

Responsible for:

* Course selection
* Student information extraction
* Demo enrollment

---

# 📊 Data Storage

Bookings are stored in:

```text
student_bookings.json
```

Includes:

* Student name
* Phone number
* Selected course
* Demo date
* Demo time
* Booking timestamp

---

# 🧪 Testing Without Twilio

Enable simulation mode:

```env
SIMULATE_MODE=true
```

Run:

```bash
python app.py
```

Trigger a call:

```bash
curl -X POST http://localhost:5000/trigger_call \
-H "Content-Type: application/json" \
-d '{"phone":"+91XXXXXXXXXX"}'
```

---

# 🚨 Troubleshooting

| Issue                        | Solution                      |
| ---------------------------- | ----------------------------- |
| Missing Twilio configuration | Verify `.env` variables       |
| Webhook not responding       | Start ngrok and update URL    |
| No speech detected           | Ask caller to repeat          |
| Booking not created          | Check `student_bookings.json` |
| Google API errors            | Verify API key                |

---

# 🔒 Security

* Never commit `.env`
* Use `.env.example`
* Keep API keys secure
* Validate user inputs
* Use HTTPS in production

