# 🗣️ Vaaku AI

### AI-Powered Tamil Language & Pronunciation Coach

**Vaaku AI** is an AI-powered Tamil language learning platform that helps users improve their **Tamil speaking, pronunciation, and communication skills** through interactive speech practice and personalized AI feedback.

Instead of simply teaching users what to say, Vaaku AI **listens to the user, analyzes their speech, identifies areas for improvement, and provides personalized coaching** — creating a more interactive and practical language-learning experience.

---

## 📌 1. Problem Statement

Learning to speak a regional language like Tamil can be challenging, especially for learners who do not have access to a native speaker or a personalized language coach.

Traditional language-learning platforms often focus on:

* Vocabulary and grammar
* Reading and writing
* Predefined lessons
* Repetitive exercises

However, they provide limited opportunities for users to **actually speak and receive personalized pronunciation feedback**.

Learners often don't know:

* Whether they are pronouncing a word correctly
* Where their pronunciation differs from the expected pronunciation
* How much they have improved over time
* What they should specifically practice next

This creates a gap between **learning a language and confidently speaking it**.

---

## 💡 2. Our Solution

**Vaaku AI** bridges this gap by combining **speech recognition, pronunciation analysis, generative AI, and text-to-speech** into a single platform.

The user speaks a Tamil word or sentence, and Vaaku AI:

1. 🎙️ Captures the user's speech
2. 📝 Transcribes the speech using **faster-whisper**
3. 🔍 Compares the user's response with the expected text
4. 📊 Calculates a pronunciation/similarity score
5. 🤖 Uses **Google Gemini AI** to generate personalized feedback
6. 🔊 Provides Tamil audio feedback using **gTTS**
7. 📈 Tracks performance and progress over time

This transforms language learning from a **passive experience into an interactive AI-powered speaking coach**.

---

## 🚀 3. Key Features

### 🎙️ Tamil Speech Recognition

Users can speak directly into the platform. Their speech is converted into text using **faster-whisper**.

### 🗣️ Pronunciation Scoring

The system analyzes the user's response using **Levenshtein distance and fuzzy matching techniques** to calculate how closely the spoken response matches the expected pronunciation/text.

### 🤖 AI-Powered Feedback

**Google Gemini AI** analyzes the user's response and provides contextual, personalized coaching rather than just marking an answer as correct or incorrect.

### 🔊 Tamil Text-to-Speech

Feedback can be converted into Tamil speech using **gTTS**, helping users hear the correct form and improve their speaking ability.

### 📊 Progress Tracking

Users can track their performance through score graphs and historical practice data.

### 👤 User Profiles

Authentication and user-specific data allow each learner to maintain their own profile and learning history.

### 🏆 Performance & Gamification

Scores and progress indicators encourage users to practice consistently and improve their performance.

### 📸 Profile Customization

Users can upload and crop profile pictures using the integrated image-cropping functionality.

---

## ⚙️ 4. How It Works

```text
             ┌──────────────────┐
             │      User        │
             │  Speaks Tamil    │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Speech Recording │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │  faster-whisper  │
             │ Speech → Text    │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Pronunciation    │
             │    Analysis      │
             │ Levenshtein/Fuzzy│
             │     Matching     │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │   Gemini AI      │
             │ Personalized     │
             │    Feedback      │
             └────────┬─────────┘
                      │
             ┌────────┴─────────┐
             ▼                  ▼
      ┌──────────────┐   ┌──────────────┐
      │ Tamil TTS    │   │ Score &      │
      │   (gTTS)     │   │ Progress     │
      └──────────────┘   └──────┬───────┘
                                │
                                ▼
                       ┌────────────────┐
                       │    Supabase    │
                       │ Database/Auth/ │
                       │    Storage     │
                       └────────────────┘
```

### User Flow

**Speak → Transcribe → Analyze → Score → AI Feedback → Listen → Improve**

The process is repeated across practice sessions, allowing the platform to build a personalized learning history for each user.

---

## 🛠️ 5. Technology Stack

### Frontend

| Technology           | Purpose                             |
| -------------------- | ----------------------------------- |
| **React + Vite**     | Frontend application                |
| **Tailwind CSS**     | UI styling                          |
| **React Router**     | Application navigation              |
| **Recharts**         | Performance and score visualization |
| **html2canvas**      | Score-card screenshot generation    |
| **react-image-crop** | Profile picture cropping            |
| **Supabase JS**      | Authentication and database client  |

### Backend

| Technology               | Purpose                          |
| ------------------------ | -------------------------------- |
| **FastAPI**              | REST API framework               |
| **faster-whisper**       | Tamil speech transcription       |
| **Google Gemini API**    | AI-powered coaching and feedback |
| **gTTS**                 | Tamil text-to-speech             |
| **Supabase Python**      | Database and storage integration |
| **Levenshtein Distance** | Pronunciation/similarity scoring |

### Infrastructure

| Service      | Purpose                                       |
| ------------ | --------------------------------------------- |
| **Vercel**   | Frontend hosting                              |
| **Render**   | Backend hosting                               |
| **Supabase** | PostgreSQL database, authentication & storage |

---

## 🏗️ 6. System Architecture

Vaaku AI follows a **client-server architecture** with a React frontend, FastAPI backend, and Supabase cloud infrastructure.

```text
                    ┌─────────────────────┐
                    │       User          │
                    │   Web Application   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ React + Vite        │
                    │ Tailwind CSS        │
                    │ React Router        │
                    └──────────┬──────────┘
                               │
                         REST API Calls
                               │
                               ▼
                    ┌─────────────────────┐
                    │      FastAPI        │
                    │      Backend        │
                    └──────────┬──────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
     │ faster-      │  │ Gemini API   │  │    gTTS      │
     │ whisper      │  │              │  │              │
     │ Speech →Text │  │ AI Feedback  │  │ Tamil Audio  │
     └──────────────┘  └──────────────┘  └──────────────┘
             │                 │                 │
             └─────────────────┼─────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      Supabase       │
                    ├─────────────────────┤
                    │ PostgreSQL Database │
                    │ Authentication      │
                    │ File Storage         │
                    └─────────────────────┘
```

### Deployment Architecture

```text
        ┌──────────────────┐
        │      Vercel      │
        │ React Frontend   │
        └────────┬─────────┘
                 │
                 │ HTTPS / REST API
                 ▼
        ┌──────────────────┐
        │     Render       │
        │ FastAPI Backend  │
        └────────┬─────────┘
                 │
                 ▼
        ┌──────────────────┐
        │    Supabase      │
        │                  │
        │ PostgreSQL       │
        │ Authentication   │
        │ Storage          │
        └──────────────────┘
```

---

## 🎯 7. Innovation & Impact

### 💡 What Makes Vaaku AI Different?

Vaaku AI goes beyond conventional language-learning applications by focusing on the **speaking experience**.

Instead of simply providing a correct answer, the system creates a feedback loop:

> **Speak → Understand → Analyze → Coach → Practice → Improve**

The combination of **Tamil speech recognition + pronunciation scoring + generative AI feedback + Tamil text-to-speech** creates an interactive learning experience tailored to the individual user.

### 🌏 Potential Impact

Vaaku AI can help:

* **Non-native Tamil learners** improve their speaking skills
* **Students** practice Tamil independently
* **Children and beginners** develop better pronunciation
* **Language enthusiasts** improve their conversational ability
* Preserve and promote **Tamil language learning through modern AI technology**

### 🔮 Future Potential

The architecture can also be extended beyond Tamil to support **multiple Indian regional languages**, creating an AI-powered platform for personalized regional-language learning and speaking practice.
