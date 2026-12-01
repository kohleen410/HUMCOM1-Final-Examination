# UX Project Proposal & Design Strategy Handoff — UB SmartSpot (ParkUB Tracker)

## 1. Project Overview & Theme
- **Project Name:** UB SmartSpot / ParkUB Tracker (University of Baguio Parking & Mobility System)
- **Campus Context:** University of Baguio along General Luna Road and Assumption Road, Baguio City
- **Chosen Theme:** University Campus Logistics, Transit, and Infrastructure Accessibility
- **Core Concept:** A mobile-responsive web application tailored for UB's campus geography and commuter modes (**Cars**, **Motorcycles**, and **Bicycles**). It combines live slot counts across campus zones, a campus map and live congestion heatmap, pass reservations (morning, afternoon, whole-day, and 4-month semester passes with a 3-per-day quota and real-time validation), spoken campus and main-gate audio wayfinding (`speechSynthesis`), and downloadable offline PNG parking pass receipts.

## 2. Why I Built It & Website Purpose
- **Why I Built It:** Commuters arriving at UB gates often face uncertainty over open parking slots or bike racks, peak-hour gate queues and vehicle idling, pre-class rush stress, and unreliable mobile signal when showing proof of a pass.
- **Website Purpose:** Give students, faculty, staff, and visitors fast pre-arrival visibility into open slots and busy zones, clear spoken and visual directions to gates and lots, straightforward pass reservations within daily limits, and saved offline pass tickets.

## 3. How I Came Up With It
- **Campus Observation:** Built around real congestion and entry patterns along General Luna Road (Gate 1) and Assumption Road (Gate 2) for daily campus commuters.
- **Unified Experience:** Designed one cohesive web flow so users can check available slots by vehicle type, inspect heatmaps on a matching campus layout, validate booking details right away, hear spoken directions, and save a PNG ticket without needing constant data at the gate.

## 4. Target Audience & Pain Points Addressed
- **Target Audience:** University of Baguio students, faculty members, staff, and campus visitors riding or driving cars, motorcycles, or bicycles.
- **Key Pain Points Addressed:**
  - Blind arrival without knowing if parking or bike racks are open
  - Gate queues, idling, and pre-class arrival stress
  - Tracking pass schedules, local weekday coding awareness, and daily booking limits
  - Needing offline pass proof when mobile signal drops near campus entrances

## 5. Explicit Interface Goals & Design Strategy
- **Accessibility:** High-contrast borders and typography, clear navigation controls, text and icon cues paired with status colors, responsive mobile layouts, and browser `speechSynthesis` audio directions for the main gate and selected zones.
- **Sustainability:** Equal support for motorcycle bays and bicycle racks alongside car slots to encourage lower-emission commuting and reduce gate idling.
- **Timely UX:** Upfront free-slot counts, clear pass tiers and daily quota counters before confirmation, real-time input validation, and instant downloadable PNG passes.

## 6. Key Benefits & Comparison with Other Apps
- **Key Benefits:** Faster pre-arrival planning, smoother gate flow and less idling, offline PNG pass proof for weak-signal areas, and support for greener commute modes.
- **How It Differs from Similar Apps:**
  - **ParkMobile, SpotHero & Passport:** Primarily North American city street and commercial garage platforms (billed in USD/CAD) focused largely on cars.
  - **Local PHP Parking Apps (e.g., LuvPark, SpotEasy, ParkinganPH):** Serve commercial or private lots and local cashless payments in PHP, whereas **UB SmartSpot** is built specifically for UB's campus gates and lots, covers cars, motorcycles, and bicycles together, provides spoken campus/main-gate wayfinding, and exports offline PNG pass tickets.

## 7. Key Functional & UI Components
- **Authentication, Profile & Support:** Guest and UB Student/Faculty/Driver access modal with input validation, profile photo upload, account details, and a UB Parking Support inquiry form.
- **Campus Map, Zone Selection & Audio Wayfinding:** Vehicle switcher (`Car`, `Motorcycle`, `Bicycle`), interactive zone pins and status list, turn directions per zone, and audio controls (`Main Gate Audio`, `Hear Selected Zone`, `Play Directions Audio`, and `Stop Audio`).
- **Reservations & Offline PNG Pass:** Pass plan selector (including 4-month semester pass starting day), plate format validation, 7-day selector with a `0/3` daily quota, booking history, and HTML5 Canvas PNG ticket export.
- **Live Heatmap & Telemetry:** Visual density indicators and zone congestion telemetry with manual live-refresh updates.

## 8. Prototype Status & Next Steps for Handoff
- **Built Prototype:** Front-end prototype in HTML, CSS, and JavaScript featuring responsive layout, client-side state, Web Speech API audio wayfinding, real-time validation, and PNG pass export.
- **Backend & Database Sync:** Connect a persistent backend or database for real-time multi-user slot synchronization across devices.
- **QR Codes & Field Testing:** Add scannable QR codes to passes, run browser audits (such as Chrome Lighthouse), and conduct usability trials with UB commuters and security personnel.