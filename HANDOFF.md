# UB SmartSpot (ParkUB Tracker) — UX Project Proposal & Design Strategy Handoff

## 1. Project Overview & Theme
* **Project Name:** UB SmartSpot (ParkUB Tracker) — University of Baguio Campus Parking & Mobility System
* **Theme:** University Campus Logistics, Transit, and Infrastructure Accessibility
* **Campus Context:** University of Baguio (General Luna Rd. & Assumption Rd., Baguio City)
* **Core Concept:** A mobile-responsive web application designed for the University of Baguio to provide real-time parking slot visibility, live zone occupancy heatmaps, pass reservations, daily reservation quota tracking (0/3 per day), campus audio wayfinding, and downloadable offline PNG pass receipts across car lots, motorcycle hubs, and bicycle racks.

## 2. Why We Built It & Purpose of the Application
* **Why We Built It:** Commuters often face uncertain slot availability before arriving on campus, morning gate congestion and idling along General Luna Road and Assumption Road, confusion over pass plans or daily limits, and weak mobile signal near campus entrances when trying to show reservation proof.
* **Purpose:** Give students, faculty, staff, and visitors pre-arrival clarity on open spaces, reduce unnecessary circling and gate bottlenecks, support multiple transport modes (cars, motorcycles, bicycles), provide spoken campus directions, and generate saved offline PNG tickets.

## 3. Target Audience & Benefits
* **Target Audience:**
  * **Students:** Quick pre-class slot checks, daily or semester pass planning, and clear arrival guidance.
  * **Faculty & Staff:** Schedule-aligned access, multi-month / 4-month semester passes, and reliable parking visibility.
  * **Visitors:** Clear gate and zone guidance, spoken campus directions, and guest access.
  * **Commuters Across Modes (Car, Motorcycle, Bicycle):** Drivers, riders, and cyclists who need pre-arrival slot awareness, weekday coding awareness, and offline pass proof.
* **Key Benefits:**
  * **Smarter Pre-Arrival Planning:** Check available slots across zones before heading out.
  * **Reduced Gate Idling:** Direct gate and zone routing helps keep campus entries and exits flowing smoothly.
  * **Flexible Pass Plans & Daily Quotas:** Supports Morning Pass, Afternoon Pass, Whole Day Pass, and Whole Semester Pass (4 Months) with a daily limit of up to 3 reservations per day (resetting daily).
  * **Offline-Ready Proof:** Downloadable PNG pass receipts stay accessible on the device even with weak mobile signal.
  * **Greener Commuting Support:** Gives bicycle racks and motorcycle bays clear visibility alongside car slots.

## 4. How We Came Up With It & UX / Design Strategy
* **Accessibility:** High-contrast typography and borders, clear text and status indicators alongside color cues, responsive mobile-friendly layouts, and spoken turn-by-turn campus guidance via audio wayfinding.
* **Sustainability:** Highlights bicycle racks and motorcycle hubs right alongside car zones to encourage lower-emission commuting and cut gate idling.
* **Timely Guidance:** Surfaces total free slots upfront, displays pass durations and daily quota rules before confirmation, and exports offline PNG tickets immediately after booking.
* **Interface Consistency & Validation:** Keeps a consistent campus map structure across Home and Live Campus Heatmap views, supports Guest and UB Student / Faculty / Driver modes, and validates contact details, ID numbers, vehicle plates, and support messages cleanly.

## 5. Comparison With Similar Apps & Local PH Context
* **Similar Apps:** Well-known commercial parking apps (such as ParkMobile, SpotHero, and Passport) and Philippine parking platforms/directories (such as PayParking PH and ParkinganPH) help users find and reserve spaces.
* **Advantages of UB SmartSpot:**
  * **Built for UB's Campus Layout:** Focuses specifically on UB's zones, gates, and roads around General Luna Road and Assumption Road rather than broad city or commercial garages.
  * **Multi-Vehicle Support:** Treats cars, motorcycles, and bicycles on equal footing.
  * **Campus Audio Wayfinding & Offline PNG Pass:** Combines spoken gate/zone directions with offline PNG ticket downloads for low-signal moments.
  * **Lightweight Browser Access:** Runs directly in a mobile or desktop browser without requiring a heavy app install.

## 6. What I Included & My Personal Touch in the Code
* **Single-File Web Implementation (HTML, CSS, JavaScript):** Built with UB crimson and gold styling, a top header with Guest / UB Student / Faculty / Driver authentication modal, navigation tabs (`HOME`, `LIVE CAMPUS HEATMAP`, `RESERVATION (0/3 TODAY)`, `CONTACT`), and a static full-width footer.
* **Campus Audio Wayfinding (`speechSynthesis`):** Uses the browser's built-in Web Speech API (`window.speechSynthesis` and `SpeechSynthesisUtterance`) to read out Main Gate directions and individual zone directions (Main Bldg. Lot, Assumption Wing Lot, Science Bldg. Bay, UB Gym Parking Zone, and FGB Hall Drop & Park), complete with `Main Gate Audio`, `Hear Selected Zone`, `Play Directions Audio`, and `Stop Audio` controls.
* **Offline PNG Pass Generation (`<canvas>`):** Renders a styled parking pass receipt onto an HTML5 `<canvas>` element—including Ticket ID, holder name and role, zone, vehicle type and plate number, schedule, and pass plan—and triggers a `.png` download for offline use.
* **Contact Details, Profile & Support Form:** Includes a Visitor & Account Profile card (displaying role, name, ID number, account status, mobile number, UB Security & Parking Desk contact details on Gen. Luna Rd., Baguio City, active daily quota, and profile photo upload) plus a UB Parking Support message form with validation (`09XXXXXXXXX` or `+639XXXXXXXXX` contact validation, full name check, and required message check).
* **Booking Rules & Live Heatmap Telemetry:** Enforces a `0/3` daily booking cap, supports 4 pass plans (including a starting-day selector for the 4-month Whole Semester Pass), validates vehicle plate formats, updates slot counts and congestion density, and displays a Live Campus Thermal Heatmap with a congestion telemetry table.

## 7. Next Steps for Handoff
* **Backend & Database Integration:** Connect slot counts, reservations, user accounts, and support messages to a persistent database for real-time multi-user syncing.
* **QR Verification & Field Testing:** Add scannable QR codes to exported PNG passes and run usability and gate-flow tests with students, commuters, and campus security personnel.
