# Problem Description

It's well known that Los Andes University's parking lots are limited, all potential users (specially students), have to make long lines and wait tens of minutes for being able to park inside the only parking lot that this institution has. One of the biggest problems is not knowing when a parking lot is free, if they are full or what's the approximate time in line for getting a place to park. Knowing the actual situation, if the potential users of the parking lot could get real time information about the parking lot state, statistics about it or even make a reservation, lots of problems related with it could be solved.

# Solution Description

## What ParkWise is

**ParkWise** is the mobile solution that came out on top of our Impact vs Viability matrix: an **information system with occupancy prediction and spot reservation** for the parking facilities of Universidad de los Andes and the surrounding area. Instead of driving to campus hoping a spot is free, the driver opens the app and sees, in real time, how many spaces are available on each level, gets a prediction of how full the lot will be at their arrival time, and is guided to the nearest free spot.

The core idea is to remove the uncertainty that turns a five‑minute arrival into a twenty‑minute problem. Every screen is built around one question the user has every morning: *"where can I park right now, and how do I get there?"*


# Analytics Persona

![Analytics persona](https://github.com/Andres-acg-source/Moviles/blob/831391e79c01991083091f6bbd312dd25ed5e2ac/MS4/Analytics_Persona.drawio.png)

# Problems-Alternative-Solutions (PAS)

## PAS 1: Morning Commute Uncertainty & Traffic Congestion

- Problem: Daily student drivers waste 15 to 30 minutes circling campus lots or waiting in gate queues during morning peak hours without knowing if spots are available, resulting in missed classes and high stress.

- Alternative: Drivers gamble by traveling directly to campus, rely on unverified student messaging groups (WhatsApp) for manual updates, or search for off-campus lots only after being turned away at the gate.

- Solution (ParkWise): A predictive occupancy system and short-window spot reservation system that allows drivers to view live and forecasted floor capacity before leaving home, reserve a spot, and navigate straight to an open stall.

## PAS 2: Inaccessible & Unpredictable Specialized Parking (EV & Reduced Mobility)

- Problem: Students requiring accessible parking or EV charging stations frequently arrive to find those designated spots occupied, out of service, or blocked by non-eligible vehicles, forcing long walks or uncharged vehicles.

- Alternative: Physical security guards manually checking windshield tags at entry gates, or drivers physically driving level-by-level to visually inspect individual chargers and accessible stalls.

- Solution (ParkWise): Real-time smart filters and dedicated status indicators on the interactive floor map, allowing qualified users to locate, verify availability, and reserve EV chargers or accessible spots directly from the app interface.


## PAS 3: Payment Friction & Permit Management

- Problem: Student drivers manage parking payments and permits through disconnected channels (cash kiosks, separate permit portals) and often forget to pay, renew, or move their car before a time limit expires, leading to avoidable fines, wasted trips to payment machines, and last-minute stress. They lack any single place to see whether they have paid, when their permit expires, or how much they have spent on parking this semester.

- Alternative: Drivers pay with cash at kiosks, set personal phone alarms to avoid overstaying, track permit expiry manually in a notes app, pay fines after the fact, or ask a classmate to go check on their car.

- Solution (ParkWise): Integrated in-app payment and digital permit management with expiry and time-limit reminders, automatic receipts, and a semester spend tracker, letting drivers pay, extend, and monitor their parking costs in one flow. Unlike the current alternatives, it prevents fines proactively instead of just recording them after they happen, replacing scattered cash payments, manual alarms, and notes with a single dependable channel.


## PAS 4: Vehicle Relocation & Safe Return in Multi-Level Structures

- Problem: After parking in a large multi-floor structure, students frequently forget the exact level or section and waste 5 to 10 minutes searching for their car when returning, a problem that worsens at night or when they are already running late, adding stress and personal-safety concerns when walking alone through poorly lit areas.

- Alternative: Drivers try to memorize the level sign or take a photo of it, drop a manual pin in a generic maps app, or walk floor by floor to visually locate their vehicle, often through dimly lit sections.

- Solution (ParkWise): Automatic capture of the parked stall (level and section) at check-in, in-app wayfinding back to the vehicle, and indicators for well-lit or monitored routes, so drivers relocate their car quickly and return safely. Beyond what any current workaround offers, it removes the need to memorize signs or search level by level and adds a safety dimension that none of the existing alternatives address.


# Context Canvas

# Business Questions

## Type 1.
- Crash Hotspot Detection: In which screens or features (e.g., the interactive floor map, the reservation flow, or the payment module) does the app crash or freeze most frequently, and under what device and OS conditions do those failures occur?
- Launch & Map Load Performance: What is the app's average cold-start time and the loading time of the interactive floor map across different devices and network conditions, and how often do these exceed acceptable thresholds?

## Type 2.

- In-Car UI Simplification: How can the navigation interface be optimized for 1-tap or hands-free interactions so drivers can safely view available spots and confirm navigation while driving?

- Reservation Timer Clarity: How should live countdown timers and reservation expiration alerts be displayed to provide clear urgency without causing driver anxiety or distraction on the road?

- Indoor Floor Map Visual Ergonomics: What visual cues, contrast ratios, and floor-switching gestures best assist drivers in identifying green (free) vs. red (occupied) spots instantly upon entering low-light underground parking levels?

- Automated Preference Persistence: How can ParkWise automatically remember profile constraints (e.g., EV charging requirements or accessibility filters) so the default map view presents personalized spot recommendations without requiring manual filtering on every session?

## Type 3. 

- Reservation Conversion Gap: Among users who check live availability, how many actually complete a reservation, indicating whether the reservation feature needs redesign or removal?

## Type 4.

- Demand-Based Capacity Insight: Which lots, floors, and time windows show the highest sustained occupancy across the semester, and how could that data guide dynamic pricing or the reallocation of general, EV, and accessible spots to match real demand?
- Churn Driver Analysis: Which early usage patterns best predict that a user will stop using ParkWise, so retention efforts and onboarding can be targeted at the right moment?

## Type *.

# VD Map