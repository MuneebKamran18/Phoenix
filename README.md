[README.md](https://github.com/user-attachments/files/36189252/README.md)
# Phoenix: AI Grief-Support Chatbot

Phoenix is a conversational AI that offers accessible, empathetic support to people dealing with grief. It combines a LLaMA 3.1 chat model with multi-layer crisis detection, a memory feature for keeping loved ones' memories, and a small set of therapeutic tools.

Built as my final-year individual project for the BSc (Hons) Computing Science at Coventry University London (2026).

> **Important:** Phoenix is a university prototype. It is not a medical device, it is not clinically validated, and it is not a substitute for professional help. If you are in crisis in the UK, call Samaritans on **116 123** (free, 24/7) or text **SHOUT to 85258**. In an emergency call **999**.

## Why I built it

About 15-20% of bereaved people go on to develop complicated grief, yet in most countries there are fewer than five mental health professionals per 100,000 people. I wanted to explore whether an AI companion could offer safe, always-available support, with safety designed in from the start rather than added afterwards.

## Features

- **Empathetic chat** powered by LLaMA 3.1 8B through the Groq API, with intent-aware responses (grief, loneliness, anger, anxiety, gratitude and more)
- **Multi-layer crisis detection** combining keyword matching and sentiment analysis, which shows UK support resources when it detects risk
- **Memory Garden** for saving memories of a loved one; the bot recalls relevant ones in conversation using keyword-overlap scoring (based on Continuing Bonds Theory)
- **Voice input and output** using the Web Speech API, plus an experimental amplitude-based voice tone analysis prototype
- **Therapeutic games:** breathing exercise, Word Weaver and Memory Match
- **Emotion-to-art generator** that creates artwork from a chosen emotion
- **Anonymous Comfort Chain** for leaving short supportive messages
- **Dashboard** showing an emotional journey chart
- **Clear AI disclosure** at onboarding, and users can delete their stored memories

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, React Router, Axios, Chart.js, Web Speech API |
| Backend | Python, FastAPI, Uvicorn |
| LLM | LLaMA 3.1 8B via the Groq API |
| NLP | Hugging Face RoBERTa (sentiment analysis) |
| Auth and security | JWT, bcrypt, input sanitisation, CORS configuration |
| Audio | Librosa |
| Storage | JSON files (prototype) |
| Testing | Pytest, Jest, Postman, OWASP ZAP |

## Results

Measured during development (small test sets, so treat these as indicative, not conclusive):

| Measure | Result | Test set |
| --- | --- | --- |
| Crisis detection F1 score | 90% | 20 test cases |
| Sentiment analysis accuracy | 83% | 48 test cases |
| Average response time | 1.8 s | Groq API (was 10-15 s with a local Ollama model) |
| Usability (SUS) | 82 / 100 | 5 peer evaluators |
| Unit test coverage | 78% | Pytest and Jest |
| Scenario tests | 15 / 15 passed | Manual scenarios |
| Security scan | No critical findings | OWASP ZAP |

## Safety and privacy

- Crisis keywords and sentiment trigger a crisis modal with support resources
- The bot states clearly that it is an AI and not a therapist, and uses fallback messages if the API fails
- Passwords are hashed with bcrypt; sessions use JWT
- Data minimisation: voice recordings are not stored, and IP address and location are not collected
- The project passed university ethics review, using secondary data only and no real user data during development

## Getting started

> Replace the folder names and commands below with the ones in your project.

**Requirements:** Python 3.x, Node.js, and a free [Groq API key](https://console.groq.com/).

```bash
# 1. Clone the repository
git clone https://github.com/MuneebKamran18/phoenix.git
cd phoenix

# 2. Backend
cd backend
pip install -r requirements.txt
cp .env.example .env        # then add your GROQ_API_KEY
uvicorn main:app --reload

# 3. Frontend (in a second terminal)
cd frontend
npm install
npm start
```

Never commit your `.env` file. It is listed in `.gitignore`.

Note: the project was developed with `groq==0.4.2`, which fixed a compatibility issue on Python 3.13.

## Screenshots

<!-- Add screenshots here, e.g. ![Chat](docs/chat.png) -->

## Limitations and future work

- Memory recall uses keyword matching; vector embeddings would give better semantic recall
- Data is stored in JSON files; PostgreSQL would be more suitable beyond a prototype
- Voice tone analysis is amplitude-based and only a rough prototype
- Not yet deployed; planned deployment on Render and Vercel
- Evaluated with a small group of peers, not with bereaved users

## Author

**Muneeb Kamran** - BSc (Hons) Computing Science graduate, Coventry University London
[GitHub](https://github.com/MuneebKamran18)
