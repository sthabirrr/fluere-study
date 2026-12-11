# Fluere — Flowstate & Active-Recall Study Workspace

> A focused, zero-distraction study web app built for rapid subject mastery, structured module decks, and exam revision.  
> **Author:** Sthavir Kiran Kulkarni · **Source Access:** Private (View-Only on Request) · **License:** All Rights Reserved

---

## 1. Problem Statement
Studying dense technical university coursework from raw 100-page slide decks and scattered PDFs leads to passive rereading, cognitive fatigue, and poor recall under exam time pressure.

---

## 2. Proposed Solution
Design a calm, flowstate-first local study environment (`Fluere`) driven by a structured Markdown deck workflow (`WORKFLOW.md`) that turns syllabus units into scannable, interactive active-recall modules and high-yield exam revision sheets.

---

## 3. What Was Created
- **Flowstate Study Engine (`fluere.html`):** Standalone local web workspace optimized for deep focus, rapid navigation across technical units, and active-recall revision.
- **Subject-Specific Study Builds:** Dedicated flowstate builds authored for B.E. CSE subjects (Natural Language Processing, Network Programming) with clean typography and interactive pacing.
- **Structured Deck Authoring Workflow (`WORKFLOW.md` + Master Prompt):** Repeatable compilation workflow turning raw course materials into consistent `.fluere.md` study modules integrated with `Ocaso` 90-minute focus blocks.

### Interface Preview

![Fluere — Flowstate & Active-Recall Study Workspace Preview](./screenshots/preview-1.png)

---

## 4. Tools & Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Application** | `HTML5` · `CSS3` · `Vanilla JavaScript (ES6+)` · `Local-First Architecture` |
| **Content System** | `Structured Markdown (.fluere.md)` · `AI-Assisted Study Deck Compiler Workflow` |

---

## 5. Top-Level Architecture Overview
Fluere serves as the active-learning pillar inside the LUFF ecosystem — connecting structured technical study decks directly with Ocaso timed study blocks so exam preparation becomes systematic, calm, and measurable.

```mermaid
flowchart LR
    RAW["Syllabus / PYQs / Notes"] --> WF["Fluere Master Workflow (.fluere.md)"]
    WF --> APP["Fluere Flowstate Web App (Active Recall & Revision)"]
    OC["Ocaso 90-Min Focus Blocks"] -. "schedules" .-> APP
```

---

## 🔒 Protected Project Vault — Request Read-Only Access

To protect intellectual property and prevent unauthorized copying, full source repositories are kept **private**.  
Recruiters, hiring managers, and collaborators reviewing my resume can request **read-only, view-only access** (downloads and copying disabled) to curated files directly:

> **👉 [Request Read-Only Access to Curated Files & Previews](https://drive.google.com/drive/folders/1fGUVL4JiKA-uTpAHUT6ILTNVVhMItuQH?usp=sharing)**  
> *Included upon approval:* Curated interface screenshots, `.fluere.md` deck workflow documentation, and selected read-only UI excerpts.  
> *How it works:* Click the link → click **Request Access** → I review your request and click **Approve** → you receive view-only access directly.  
> *Prefer email or a live codebase walkthrough?* Reach me at [sthavirkk@gmail.com](mailto:sthavirkk@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sthavir/).

---

<sub>Copyright © 2026 Sthavir Kiran Kulkarni. All Rights Reserved. See <a href="./LICENSE">LICENSE</a>.</sub>
