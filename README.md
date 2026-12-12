# Khel Kadam — PE Inclusion & Wellbeing Platform (Prototype)

> **PROTOTYPE DISCLAIMER:** All school metrics, activity logs, staff profiles, and student voice clips in this repository are **invented, simulated sample records** created strictly for UI/UX flow testing and demonstration. Zero real student data or personally identifiable information (PII) is collected or stored.

## Overview
**Khel Kadam** is a lightweight, mobile-first (`360px`–`412px`) web prototype built for Indian government schools (Grades 1 to 10) in alignment with the **Dream a Dream** *Thriving Schools* initiative and the **DSERT Karnataka Physical Education Curriculum**.

Field research at government schools in Bengaluru revealed that PE periods often leave up to 80% of students sitting idle because a single, non-specialist teacher must manage 40+ mixed-ability children on uneven dirt courtyards with minimal equipment. **Khel Kadam** addresses this bottleneck by reviving traditional Indian games (*4-Zone Lagori*, *Classroom Number-Grid Hop*, and *Asymmetric Chain-Tag / Kho-Kho*) structured around zero-setup zoning and inclusive rule modifications.

---

## Key Features & Connected Entry Flows
Designed with high-contrast, sunlight-readable typography and `48px`+ touch targets:

1. **Teacher Entry (Simulated Demo Sign-In):**
   - Filter zero-equipment traditional games across **Grades 1–3**, **Grades 4–6**, and **Grades 7–10**.
   - View **Asymmetric Inclusion Rules** so quieter, younger, or disabled students participate alongside athletic peers without separate activities.
   - Log simulated class participation counts and active minutes.
2. **School Leader Entry (Simulated Demo Sign-In):**
   - Compare baseline active minutes (~5 mins/period) against 4-week zoned traditional game progress (~29 mins/period).
   - Inspect aggregated, anonymous student inclusion scores across grade bands.
3. **Student Space (Zero-Login / Strictly Anonymous):**
   - Accessible without accounts, names, roll numbers, or personal data fields.
   - Features simulated social-emotional learning (SEL) audio story prompts, anonymous classmate voice reflection clips, and one-tap anonymous check-ins.

---

## Architecture & Decoupled Sample Data
All simulated records are separated from the UI layout so activities, grade bands, wellbeing modules, and school progress metrics can be edited or extended easily:

```text
khel-kadam/
├── index.html                  # Mobile-first responsive web shell & connected role entry flows
├── data/
│   └── simulatedRecords.json   # Decoupled simulated gradeBands, activities, wellbeingModules & schoolProgress
└── README.md
