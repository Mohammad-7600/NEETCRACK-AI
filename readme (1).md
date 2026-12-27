# 🩺 NEETCrack AI v3.0 — Class 11 & 12 Science (PCB) Study App & AI Mentor

  [OWASP Top 10](https://www.google.com/search?q=.%2FOWASP_SECURITY_AUDIT.md)  

An all-in-one, **OWASP Top 10 hardened Progressive Web App (PWA)**, study dashboard, and **24/7 AI Doubt-Solving Mentor** built for **Class 11 & 12 Science (PCB)** students preparing for **NEET (UG)** under the official NTA 180-question (**+4 / −1**) exam pattern.

👉 **Try it live:** <https://mohammad-7600.github.io/NEETCRACK-AI/>

---

## ✨ Key Features

* **NTA-Pattern NEET Mock Test Simulator (+4 / −1 / 0)**
  * **75 curated NCERT & PYQ MCQs** across Biology, Physics, and Chemistry (Class 11 & 12), including **Assertion-Reason** and **Statement-Based** questions.
  * Timed sprints (1 minute/question), interactive OMR Question Palette (Answered, Marked for Review, Unanswered), instant 720-scale score projection, and detailed NCERT explanations.
* **Smart Mistake Notebook (Auto Error Log)**
  * Automatically saves every wrong answer across mock tests so students can re-drill *only* their mistakes—and clears each question once answered correctly.
* **Class 11 & 12 NCERT High-Yield Syllabus Tracker**
  * Covers NMC/NTA Biology (50% / 360 marks), Physics (25% / 180 marks), and Chemistry (25% / 180 marks) across **34 high-yield chapters** with mastery pills (`Not Started` → `NCERT Read` → `PYQs Done` → `Mastered`) and live Chart.js analytics.
* **24 Interactive Formula & NCERT Flashcards**
  * 3D flip-card deck for Physics equations, Organic named reactions, Inorganic trends, and Biology mnemonics with **Mastered / Revise Again** tracking.
* **Smart 50/25/25 Daily Study Planner & Focus Timer**
  * Generates a personalized daily NEET timetable (4–12 hrs/day) balanced to official subject weightage, paired with a built-in **25m / 50m Pomodoro Focus Timer**.
* **NEET Score & Medical College Cut-Off Estimator**
  * Interactive slider across **General (UR), EWS, OBC-NCL, SC, and ST** categories showing NTA qualifying benchmarks, indicative Government MBBS / AIIMS admission tiers, and recommended subject-wise target splits.
* **Dr. MediBot — 24/7 Voice-Enabled AI Mentor**
  * Works **offline out of the box** with full-text search across all **133 built-in NCERT entries** (75 MCQs, 24 Flashcards, 34 Chapters), interactive **`Quiz me`** mode, and a built-in NEET score calculator.
  * Supports **Voice Input (Mic)**, **Read-Aloud**, and optional BYOK **Google Gemini API (`gemini-3.8-flash`)** with a **Test Key** verifier and automatic model fallback.
* **Live Leaderboard & Cloud Sync (Firebase Firestore)**
  * Gamified Aspirant XP & Rank Badges (`NEET Starter` → `Focused Aspirant` → `NCERT Scholar` → `650+ Contender` → `AIIMS Topper`), optional real-time **Firebase Firestore REST Leaderboard**, and one-click **Export / Import JSON** backup.

---

## 🔒 Security & OWASP Top 10 Hardening

NEETCrack AI v3.0 was audited and hardened against the **OWASP Top 10 (A01–A10)**:

* **A01 & A05 (Access Control & Misconfiguration):** Production Firebase Firestore rules with strict field allowlists, `allow delete: if false`, and default-deny on unknown collections.
* **A02 (Cryptographic Failures):** BYOK Gemini & Firebase API keys are stored strictly in `sessionStorage` (auto-cleared on tab close) and excluded from JSON exports.
* **A03 & A08 (XSS & Data Integrity):** `escapeHtml()` sanitization on external leaderboard fields, regex validation at the database layer, and `sanitizeImportedState()` allowlist validation (512 KB cap) on JSON imports.
* **A04 (Insecure Design):** 2-second rate-limit cooldown on live AI calls and strict score (`0–720`) / XP (`0–100000`) bounds.

📄 **Full Audit Report & Firestore Rules:** [OWASP_SECURITY_AUDIT.md](https://www.google.com/search?q=.%2FOWASP_SECURITY_AUDIT.md)

---

## 🌐 Multilingual Support

Switch instantly between **English**, **हिन्दी (Hindi)**, and **ગુજરાતી (Gujarati)** from the top navigation bar—updating the interface, Dr. MediBot responses, and voice speech settings.

---

## 📱 Install as a Mobile App (Android & iOS)

1. Open **<https://mohammad-7600.github.io/NEETCRACK-AI/>** on your phone.
2. **Android (Chrome):** Tap **⋮ (Menu)** → **Add to Home screen** → **Install**.
3. **iPhone (Safari):** Tap **Share** → **Add to Home Screen** → **Add**.

---

## 🤖 Optional: Enable Live Gemini AI in Dr. MediBot

1. Create a free API key at [Google AI Studio](https://aistudio.google.com/apikey).
2. Open **NEETCrack AI**, click **API Key** inside the **Dr. MediBot AI** tab.
3. Paste your key, click **Test Key** to verify `gemini-3.8-flash`, and click **Save Key**.

> **Privacy & Security:** Your API key is stored only in your browser's `sessionStorage` (cleared when you close the tab) and is never committed to this repository or included in JSON progress exports.

---

## 🛠️ Tech Stack

* **Frontend:** Semantic HTML5, Tailwind CSS 3.4.17 (CDN), Vanilla JavaScript (zero build step)
* **Visualizations & Icons:** Chart.js 4.4.1, Lucide Icons 0.460.0
* **PWA & Offline Support:** Web App Manifest (`manifest.json`), Service Worker (`sw.js`)
* **AI Integration:** Built-in Offline NCERT Engine + Optional Google Gemini API (`gemini-3.8-flash` with fallback)
* **Cloud Sync:** Optional Firebase Firestore REST API with OWASP-hardened rules
* **Hosting:** GitHub Pages

---

## 📂 Repository Structure

```text
NEETCRACK-AI/
├── index.html               # Complete self-contained NEETCrack AI v3.0 web app & chatbot
├── manifest.json            # PWA manifest for Android/iOS installation & PWABuilder
├── sw.js                    # Offline-first Service Worker cache (v3.1)
├── icon-192.png             # 192×192 app icon
├── icon-512.png             # 512×512 app icon (any & maskable)
├── privacy-policy.html      # Play Store & PWA privacy policy
├── OWASP_SECURITY_AUDIT.md  # Full OWASP Top 10 (A01–A10) audit & Firestore rules
├── PLAY_STORE_GUIDE.md      # PWABuilder & Google Play Store publishing checklist
└── README.md                # Project documentation
```

---

## 👤 Author

**Mohammad Balva**\
GitHub: [@Mohammad-7600](https://github.com/Mohammad-7600)

## 📄 License

This project is open-source and available under the **MIT License**.