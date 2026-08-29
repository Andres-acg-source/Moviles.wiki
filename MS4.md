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

## PAS 5: Off-Campus Overflow Parking

- Problem: Students who arrive after the campus lot fills up end up parking on surrounding streets or in unverified private lots, where they face break-in risk, unpredictable rates that change without notice, and a walk of several blocks that becomes a personal-safety concern after evening classes. They only discover the lot is full after already committing to the trip.

- Alternative: Drivers circle the surrounding blocks looking for a street space, ask a classmate which nearby lot is cheapest, or accept whatever rate the first attendant quotes them because they are already late.

- Solution (ParkWise): When campus occupancy is predicted to be full for the user's arrival window, the app surfaces a ranked list of verified nearby lots with their current rate, remaining capacity and walking time to the destination building. The decision moves from the street to the phone, before the driver leaves home, which is something no current alternative offers.

## PAS 6: Blind Gate Queue

- Problem: Drivers who reach the entrance join a queue with no information about what is behind it. They cannot tell whether the line is moving because spaces are opening up or because the lot is full and the guard is turning people away, so they wait an average of 10 minutes only to discover there was never a spot for them.

- Alternative: Drivers stay in line and hope, watch how many cars exit ahead of them, or give up after an arbitrary amount of time and leave to look elsewhere, losing both the wait and the position.

- Solution (ParkWise): A live queue indicator that pairs the number of vehicles waiting with the current free capacity and the observed exit rate, so the driver knows before entering the line whether waiting is worth it. Unlike simply seeing a full or empty status, this tells the driver how the situation is trending.

## PAS 7: Stale Availability From Unregistered Exits

- Problem: Occupancy information loses accuracy within minutes because drivers register their arrival but never register leaving. A spot that freed up at 10:15 still shows as occupied at 11:00, so the app under-reports availability and users stop trusting it, which in turn reduces the check-ins that feed the data in the first place.

- Alternative: There is no alternative. The information simply ages, and users fall back on driving over to look for themselves, which is the behaviour the whole solution exists to eliminate.

- Solution (ParkWise): Automatic exit detection through geofencing, so leaving the campus perimeter releases the spot without any action from the driver. The data stays current through a mechanism that requires no user effort, breaking the cycle where stale data destroys the trust that sustains the data.

## PAS 8: Unfamiliarity With Lot Dynamics

- Problem: Students who drive to campus only once or twice a week have no mental model of when the lot fills or which level empties first. Regular drivers learn these patterns over months of trial and error, but occasional drivers repeat the same mistakes every visit and consistently arrive at the worst possible moment.

- Alternative: Occasional drivers copy the habits of a friend who drives daily, arrive much earlier than necessary to be safe, or accept that parking will be difficult and budget an extra half hour for every visit.

- Solution (ParkWise): Historical occupancy patterns presented by day and time slot, so a first-time or infrequent user starts with the same knowledge a daily driver took a semester to acquire. The feature transfers accumulated collective experience to the user who has none.

## PAS 9: Reservation No-Shows

- Problem: A reservation system that holds spots creates a new failure mode: users who reserve and never arrive keep a scarce space blocked while other drivers are turned away at the gate. In a lot where capacity is the binding constraint, a small share of no-shows removes a meaningful number of usable spaces during exactly the peak window when they matter most.

- Alternative: Not applicable, since no reservation system currently exists. The equivalent behaviour today is a driver asking a friend already on campus to hold a spot physically, which fails for the same reason and creates conflict at the gate.

- Solution (ParkWise): Short reservation windows calibrated to each user's observed travel time, automatic release when the window expires, and a reliability record that shortens the window for users who repeatedly fail to arrive. The system protects scarce capacity rather than assuming good faith.

## PAS 10: Departure Planning Disconnected From the Schedule

- Problem: Deciding when to leave home requires combining three things the driver cannot see together: how long the drive will take, how full the lot will be on arrival, and what time the first class actually starts. Drivers estimate all three from memory, so they either leave far too early and waste time on campus, or leave on time and arrive to find no space.

- Alternative: Drivers set a fixed departure time that worked once and keep using it regardless of the day, check traffic in a maps app without any parking information, or ask in the semester group chat whether the lot is full right now.

- Solution (ParkWise): A departure recommendation that combines the occupancy prediction for the arrival window with the travel time and the user's first commitment of the day, delivered as a notification before the user needs to leave. It answers the actual question, which is when to leave, rather than the partial one of whether there is space right now.

## PAS 11: The App Fails Where It Is Most Needed

- Problem: Levels P2 and P3 are underground and have neither cellular signal nor GPS reception. This is precisely where the driver needs the floor map, the route to an assigned spot and the record of where the car was left, so a solution that depends on connectivity stops working at the exact moment it is supposed to deliver its value.

- Alternative: Drivers memorize the level sign, photograph it, or navigate the underground levels visually, which is the behaviour the app was built to replace.

- Solution (ParkWise): Local caching of the floor plan and the parked-spot record, a queue of pending events that synchronises when signal returns, and a clear offline indicator so the user knows which information is live and which is the last known state. The app degrades honestly instead of failing silently.

## PAS 12: No Evidence Base for Capacity Decisions

- Problem: The staff responsible for the campus parking facilities can only see the entry counts recorded at the gates. They have no way to know how many people decided not to come, how many ended up parking on the street, or whether the accessible and electric-charging spots are sufficient for the people who need them. Decisions about allocating capacity are therefore made without evidence and are difficult to justify when questioned.

- Alternative: Monthly spreadsheets assembled by hand from gate counts, occasional manual observation during peak hours, and complaints received after the fact, none of which capture the demand that never reached the gate.

- Solution (ParkWise): Aggregated reporting of unmet demand by time slot and origin zone, together with effective availability of accessible and charging spots, delivered as a periodic report rather than through the mobile app. It measures the demand that current instrumentation cannot see, which is the part that matters for allocation decisions.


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