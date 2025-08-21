# 📚 AI-Powered Personalized Learning Platform for Pakistan’s Public and Rural Schools

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/34963b3e-2c54-474e-92d7-7445028721e1" />

---

## 🌍 Project Overview
Students in Pakistan, especially in **public and rural schools**, face barriers to **quality education**. Most digital learning content is in **English**, often generic, and does not align with **provincial curricula**. Teachers are overburdened and cannot provide **personalized feedback** to every student.

This project aims to build an **AI-powered personalized learning platform** that:
- 📖 Generates **adaptive quizzes** aligned with provincial boards (Punjab, Sindh, KP) for Math & Science.  
- 🗣️ Provides a **speech-to-text engine** for **Urdu reading practice** with instant feedback.  
- 👨‍🏫 Offers a **learning dashboard** for teachers/parents to track student engagement.  
- 📱 Works **offline-first** on **low-cost devices**, ensuring accessibility in rural areas.  

---

## 🎯 Key Deliverables
1. **Adaptive Quiz Generator**  
   - Curriculum-aligned (Math & Science, Grades 5–8).  
   - Auto question generation + adaptive difficulty engine.  

2. **Speech-to-Text / Feedback Engine (Urdu)**  
   - Based on **Wav2Vec2 / Whisper fine-tuned for Urdu**.  
   - Provides **real-time feedback** for reading practice.  

3. **Teacher/Parent Dashboard**  
   - 📊 Progress tracking, performance analytics, engagement scores.  
   - Role-based access control.  

4. **Offline-First Mobile App**  
   - Lightweight app for Android devices (2GB RAM).  
   - Syncs data when internet is available.  

---

## 📅 Monthly Action Plan

### 🗓️ Week 1: Planning & Curriculum Mapping
- Collect **Math & Science syllabi** (Punjab, Sindh, KP).  
- Define **Learning Outcomes (LOs)** → Question Templates.  
- Establish **development environment** (server, tools, dataset structure).  
- **Deliverable:** Curriculum-aligned dataset schema + project blueprint.  

---

### 🗓️ Week 2: Core AI Models Development
- **Adaptive Quiz Generator** using T5/mBART for question generation.  
- **Difficulty adjustment engine** (Bayesian Knowledge Tracing / Item Response Theory).  
- **Urdu Speech-to-Text (STT)** fine-tuning (Wav2Vec2 / Whisper).  
- **Deliverable:** AI models (quiz + STT engine).  

---

### 🗓️ Week 3: App & Dashboard Development
- Build **offline-first Android app** (quiz + STT integration).  
- Develop **teacher/parent dashboard** (Django/Flask + React.js).  
- Implement **progress tracking analytics**.  
- **Deliverable:** Functional app + dashboard prototype.  

---

### 🗓️ Week 4: Integration & Testing
- Integrate **quiz + STT engine** into the app.  
- Conduct **pilot testing** with sample students & teachers.  
- Refine **UX/UI** based on feedback.  
- Draft **documentation & training guide**.  
- **Deliverable:** End-to-end functional prototype.  

---

## 📊 Gantt Chart

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title AI-Powered Personalized Learning Platform - 1 Month Plan
    section Week 1
    Planning & Curriculum Mapping       :done,    w1, 2025-08-25, 7d
    section Week 2
    Adaptive Quiz + STT Model Dev       :active,  w2, 2025-09-01, 7d
    section Week 3
    App & Dashboard Development         :         w3, 2025-09-08, 7d
    section Week 4
    Integration & Testing               :         w4, 2025-09-15, 7d

