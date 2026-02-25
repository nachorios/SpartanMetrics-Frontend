# 📊 SpartanMetrics – Frontend

### AI-Powered Sports Performance Dashboard

## 🚀 Overview

SpartanMetrics Frontend is a modern web dashboard designed for sports performance analysis.
It allows athletes and coaches to:

* Upload training videos
* Visualize biomechanical metrics
* Compare skill evaluations
* Track progress over time
* Manage teams and players

The UI is built for clarity, speed, and real-world coaching workflows.

---

## 🧠 Core Features

### 🎥 Video Analysis Interface

* Video upload with processing state feedback
* Phase visualization (pre-contact, contact, drive, etc.)
* Overlay toggles (pose landmarks, vectors, angles)

### 📈 Skill Scoring Dashboard

* Radar visualization of skill attributes (PES-style metrics)
* Per-play evaluation breakdown
* Weighted scoring system (customizable by coach role)

### 👥 Team & Player Management

* Multi-player support
* Coach → Team → Player hierarchy
* Role-based UI visibility

### 🧩 Skill Modularity

Dynamic rendering of skills from backend configuration (YAML-driven logic):

```ts
{
  skill: "tackle",
  metrics: ["pad_level", "forward_drive", "contact_timing"],
  score: 82
}
```

Frontend adapts automatically when new skills are added (e.g. reception, throwing mechanics).

---

## 🏗 Architecture

```
src/
 ├── components/
 │    ├── VideoPlayer/
 │    ├── SkillRadar/
 │    ├── MetricsPanel/
 │    └── PlayerSelector/
 ├── pages/
 │    ├── dashboard/
 │    ├── upload/
 │    └── settings/
 ├── services/
 │    └── api.ts
 ├── hooks/
 └── styles/
```

---

## ⚙️ Tech Stack

* **React / Next.js**
* **TypeScript**
* **CSS (custom minimal UI system)**
* **REST API integration**
* **Cloudflare Pages (deployment)**

---

## 🔌 Backend Integration

The frontend consumes analysis results from:

```
POST /videos/upload
GET  /videos/{id}/analysis
GET  /players/{id}/metrics
```

It renders:

* Frame-by-frame metrics
* Aggregated skill scoring
* Annotated video playback

---

## 🧪 Engineering Principles

* UI driven by backend configuration
* No hardcoded skill logic
* Clear separation between domain data and visualization
* Scalable multi-sport architecture

---

## 🌍 Vision

SpartanMetrics aims to become:

> “The Film Room meets AI Analytics”

Extensible beyond American Football:

* CrossFit
* Olympic Lifting
* Skill-based biomechanics analysis

---
