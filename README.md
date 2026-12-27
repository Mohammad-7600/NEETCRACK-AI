# 🩺 NEETCrack AI — Class 11 & 12 Science (PCB) Study App & AI Mentor

[![Live App](https://img.shields.io/badge/Live%20App-GitHub%20Pages-0d9488?style=for-the-badge&logo=github)](https://mohammad-7600.github.io/NEETCRACK-AI/)
[![PWA Ready](https://img.shields.io/badge/PWA-Installable%20Mobile%20App-4f46e5?style=for-the-badge&logo=pwa)](https://mohammad-7600.github.io/NEETCRACK-AI/)
[![Languages](https://img.shields.io/badge/Languages-English%20%7C%20हिन्दी%20%7C%20ગુજરાતી-f59e0b?style=for-the-badge)](#multilingual-support)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=for-the-badge)](#license)

An all-in-one **Progressive Web App (PWA)**, responsive study dashboard, and **24/7 AI Doubt-Solving Mentor** built for **Class 11 & 12 Science (PCB)** students preparing for **NEET (UG)** under the official NTA 180-question (**+4 / −1**) exam pattern.

👉 **Try it live:** [https://mohammad-7600.github.io/NEETCRACK-AI/](https://mohammad-7600.github.io/NEETCRACK-AI/)

---

## ✨ Key Features

- **NTA-Pattern NEET Mock Test Simulator (+4 / −1 / 0)**
  - **50 curated NCERT-aligned MCQs** across Biology, Physics, and Chemistry (Class 11 & 12), including **Assertion-Reason** and **Statement-Based** questions.
  - Timed sprints (1 minute/question), interactive OMR Question Palette (Answered, Marked for Review, Unanswered), instant 720-scale score projection, and detailed NCERT explanations.
- **Smart Mistake Notebook (Auto Error Log)**
  - Automatically saves every wrong answer across mock tests so students can re-drill *only* their mistakes—and clears each question once answered correctly.
- **Class 11 & 12 NCERT High-Yield Syllabus Tracker**
  - Covers NMC/NTA Biology (50% / 360 marks), Physics (25% / 180 marks), and Chemistry (25% / 180 marks) with high-yield tags, mastery pills (`Not Started` → `NCERT Read` → `PYQs Done` → `Mastered`), and live Chart.js progress analytics.
- **24 Interactive Formula & NCERT Flashcards**
  - 3D flip-card deck for Physics equations, Organic named reactions, Inorganic trends, and Biology mnemonics with **Mastered / Revise Again** tracking.
- **Smart 50/25/25 Daily Study Planner & Focus Timer**
  - Generates a personalized daily NEET timetable (4–12 hrs/day) balanced to official subject weightage, paired with a built-in **25m / 50m Pomodoro Focus Timer**.
- **NEET Score & Medical College Cut-Off Estimator**
  - Interactive slider across **General (UR), EWS, OBC-NCL, SC, and ST** categories showing NTA qualifying benchmarks, indicative Government MBBS / AIIMS admission tiers, and recommended subject-wise target splits.
- **Dr. MediBot — 24/7 Voice-Enabled AI Mentor**
  - Works **offline out of the box** with a built-in NCERT knowledge engine and live progress awareness.
  - Supports **Voice Input (Mic)** and **Read-Aloud**, plus an optional client-side **Google Gemini API Key** setting for live open-ended numerical solving.
- **Aspirant XP & Rank Badges + JSON Progress Backup**
  - Gamified progression (`NEET Starter` → `Focused Aspirant` → `NCERT Scholar` → `650+ Contender` → `AIIMS Topper`) and one-click **Export / Import JSON** backup across devices.

---

## 🌐 Multilingual Support

Switch instantly between **English**, **हिन्दी (Hindi)**, and **ગુજરાતી (Gujarati)** from the top navigation bar—updating the interface, Dr. MediBot responses, and voice speech settings.

---

## 📱 Install as a Mobile App (Android & iOS)

1. Open **[https://mohammad-7600.github.io/NEETCRACK-AI/](https://mohammad-7600.github.io/NEETCRACK-AI/)** on your phone.
2. **Android (Chrome):** Tap **⋮ (Menu)** → **Add to Home screen** → **Install**.
3. **iPhone (Safari):** Tap **Share** → **Add to Home Screen** → **Add**.

---

## 🤖 Optional: Enable Live Gemini AI in Dr. MediBot

1. Create a free API key at [Google AI Studio](https://aistudio.google.com/apikey).
2. Open **NEETCrack AI**, click **`Built-in AI Engine`** (top right) or **`API Key`** inside the Dr. MediBot tab.
3. Paste your key and click **Save Key**.

> **Privacy & Security:** Your API key is stored locally in your own browser (`localStorage`) and is never committed to this repository or included in JSON progress exports.

---

## 🛠️ Tech Stack

- **Frontend:** Semantic HTML5, Tailwind CSS (CDN), Vanilla JavaScript (zero build step)
- **Visualizations & Icons:** Chart.js 4, Lucide Icons
- **PWA & Offline Support:** Web App Manifest (`manifest.json`), Service Worker (`sw.js`)
- **AI Integration:** Built-in NCERT Knowledge Engine + Optional Google Gemini API (`gemini-2.0-flash`)
- **Hosting:** GitHub Pages

---

## 📂 Repository Structure

```text
NEETCRACK-AI/
├── index.html       # Complete self-contained NEETCrack AI web app & chatbot
├── manifest.json    # PWA manifest for Android/iOS installation & PWABuilder
├── sw.js            # Offline-first Service Worker cache
├── icon-192.png     # 192×192 app icon
├── icon-512.png     # 512×512 app icon (any & maskable)
└── README.md        # Project documentation
```

---

## 👤 Author

**Mohammad Balva**  
GitHub: [@Mohammad-7600](https://github.com/Mohammad-7600)

## 📄 License

This project is open-source and available under the **MIT License**.
