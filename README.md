# HackMatch — D.Y. Patil University, Ambi Campus

A 3D futuristic, dark-mode hackathon squad matching web application built specifically for solo students at **D.Y. Patil University — Ambi Campus**. HackMatch pairs solo registrants into balanced hackathon squads using a fair **First-In, First-Out (FIFO) Private Waiting Queue** and an ordered **Team Vacancy Queue**, without public waiting-list exposure or random team reshuffling.

## 🚀 Live Preview

**Try HackMatch live:**  
👉 [https://aniketchakraborty20072025-wq.github.io/HackMatch/](https://aniketchakraborty20072025-wq.github.io/HackMatch/)

---

## Key Features

### 1. Private FIFO Waiting Queue & Cancellation

- **Strict Privacy While Waiting:** Students see only their own queue position (e.g., `#1`, `#4`) and registration status—never other waiting students' names, PRNs, phone numbers, or rankings.
- **Self-Service Queue Cancellation:** Waiting students can cancel their waiting-list registration at any time before team formation; remaining waiting students retain their exact relative order.
- **Automatic Hackathon Expiration:** Once a hackathon's start timestamp is reached, open waiting entries automatically transition to `EXPIRED` and cannot be matched afterward.

### 2. Quota-Aware Squad Formation

- Forms teams chronologically from the waiting list while enforcing:
  - Configured **Team Size (`N`)**
  - **Minimum Female Participant Quota (`G`)**
  - **Program / Branch Eligibility Rules** (supporting *B.Tech CSE* specializations including Cybersecurity, AI & DS, AI & ML, plus B.Tech Engineering, BCA, MCA, BBA/MBA, and B.Des/B.Pharm)

### 3. 24-Hour Team-Leave Rules & Majority Voting

- **More than 24 Hours Before Start (`>24h`):** A matched team member can leave directly without a vote.
- **Within 24 Hours of Start (`≤24h`):** Leaving requires an active teammate vote where at least **50% of remaining teammates** vote `YES` (the member requesting to leave does not vote).

### 4. FIFO Team Vacancy Queue (No Team Reshuffling)

- When a teammate leaves a formed squad, existing teammates remain together in their squad.
- The open slot is appended to a chronological **`vacancyQueue`** (`Team A` before `Team B`).
- Vacancies are filled in creation order by selecting the earliest eligible waiting student without resetting or penalizing skipped waiting students.

### 5. Confirmed Squad Contact Privacy

- Once a team is formed, teammates can view **only** each other's **Name**, **Phone Number**, and **WhatsApp Number** (with one-tap `wa.me` chat links).
- **College PRN** and **ID Card Roll Numbers** remain hidden between teammates and are visible only to the individual student and the organizer.

### 6. Interactive 3D Dark Glassmorphism UI & Persistence

- Exclusive **Night Mode** UI powered by **Three.js** WebGL 3D geometry, interactive pointer parallax, and 3D tilt cards.
- Persistent browser `localStorage` + optional **Firebase Firestore** real-time cloud synchronization so students retain their session and status across reloads.
- Discreet organizer dashboard supporting hackathon creation/editing, live leave-request monitoring, queue simulation, WhatsApp invite generation, and CSV roster export.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES Modules)
- **3D Graphics:** Three.js (`r128`)
- **State & Persistence:** Browser `localStorage` + Firebase Auth & Cloud Firestore (`v11.6.1`)

---

## Project Structure

```graphql
├── index.html   # Complete self-contained application (UI, 3D scene, FIFO matching & vacancy engine)
└── README.md    # Project documentation
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/hackmatch-dypu-ambi.git
cd hackmatch-dypu-ambi
```

### 2. Run locally

Open `index.html` directly in any modern browser, or serve it with a local static server:

```bash
npx serve .
```

### 3. Optional Firebase Cloud Sync

By default, HackMatch persists all hackathons, student profiles, waiting queues, and teams in `localStorage`.

To enable multi-device real-time sync, inject `__firebase_config` and `__app_id` before the module script initializes.

---

## Founder

Founded by **Aniket Chakraborty** — D.Y. Patil University, Ambi Campus.
