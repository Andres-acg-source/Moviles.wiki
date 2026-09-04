
# Final Submission
# 1. Problem, Solution, Revenue Model & Value Proposition
## 1.1 Problem Description
It's well known that Los Andes University's parking lots are limited, all potential users (specially students), have to make long lines and wait tens of minutes for being able to park inside the only parking lot that this institution has. One of the biggest problems is not knowing when a parking lot is free, if they are full or what's the approximate time in line for getting a place to park. Knowing the actual situation, if the potential users of the parking lot could get real time information about the parking lot state, statistics about it or even make a reservation, lots of problems related with it could be solved.

## 1.2 Solution Description

What ParkWise is

**ParkWise** is the mobile solution that came out on top of our Impact vs Viability matrix: an **information system with occupancy prediction and spot reservation** for the parking facilities of Universidad de los Andes and the surrounding area. Instead of driving to campus hoping a spot is free, the driver opens the app and sees, in real time, how many spaces are available on each level, gets a prediction of how full the lot will be at their arrival time, and is guided to the nearest free spot.

The core idea is to remove the uncertainty that turns a five‑minute arrival into a twenty‑minute problem. Every screen is built around one question the user has every morning: *"where can I park right now, and how do I get there?"*

# 2. Problems, Alternatives & Solutions (PAS)


## Functional Scenarios
- While at home and planning their commute an hour before departure, the user selects a predicted free spot and requests a reservation, prompting the system to validate availability, lock the spot temporarily, and issue a digital reservation ticket.

- Upon arriving at the parking lot entrance, the user opens the interactive floor map to check current occupancy, allowing the system to fetch real-time data from sensors and check-ins to highlight available spots.

- To find the most convenient place to park, the user enters their destination building into the search bar, enabling the system to calculate and sort the shortest walking paths from available spots to the building.

- Thirty minutes before their typical departure time, the user receives a push notification from the system warning them that the lot is expected to be full by their usual arrival time.

- While in class and receiving a time-limit warning, the user pays for a parking extension via the app to avoid penalties, which allows the system to process the payment, update the digital permit, and send a confirmation receipt.

- As an EV owner needing a charge during their stay, the user requests a specific charging spot, prompting the system to filter for EV-enabled spaces, verify real-time availability, and facilitate the reservation.

- Upon reaching the parking lot gate, the user triggers the 'Check-in' action so the system can assign the reserved spot, provide the exact floor and section, and mark the spot as occupied.

- After finishing their activity and returning to the parking lot, the user requests wayfinding back to their vehicle, allowing the system to retrieve the stored check-in location and provide a guided path from their current position.

- To avoid crowds when planning tomorrow's trip, the user views historical occupancy patterns via a chart of peak hours and typical vacancies per level for that specific day of the week.

- While physically at a spot and noticing it is empty, the user reports it as 'stale', which triggers the system to re-verify the spot's status and update it to 'Free' for other users.

- To ensure a smooth arrival on campus, a user with limited mobility reserves an accessible parking spot, which the system grants after verifying the user's digital permit for reduced mobility.

- While stuck in traffic and arriving late, the user receives a notification that their reservation window is expiring, warning them they have five minutes to arrive before the system releases the spot to other drivers.

## Quality Scenarios

- While parked in P2 without a signal, the user opens the floor map, and the system instantly displays the last cached map with an 'Offline' indicator in under one second.

- When two users attempt to reserve the same spot at the exact same millisecond, the booking database ensures zero overbooking by granting the spot to only one user and immediately notifying the other.

- Upon arriving at the lot at the predicted time, the user verifies the available spots, which match the occupancy engine's prediction within a 10% margin of error.

- Immediately after installing the app, a new user attempts to make their first reservation, successfully completing the entire reservation flow independently in under two minutes to ensure efficient onboarding.

- During peak network traffic, the user submits a payment for a parking extension, and the payment gateway ensures the transaction is processed exactly once to prevent double charging.

- If the app crashes while the user is in the middle of a reservation, the system restores the session state upon restart, returning the user to the last step with zero loss of input data.

- To get an instant update on availability, the user clicks 'Refresh' on the occupancy map, and the system updates all spot statuses and re-renders the map in under two seconds.

- As a user drives away and leaves the campus perimeter, the geofencing service automatically marks the spot as free and releases the reservation within 30 seconds of the exit.


## Empathy Maps
*(Empathy Map 1)*

![Empathy map 1](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Empathy_Maps/ev.jpeg)

*(Empathy Map 2)*

![Empathy map 2](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Empathy_Maps/WhatsApp%20Image%202026-08-21%20at%2015.04.44.jpeg)

*(Empathy Map 3)*

![Empathy map 3](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Empathy_Maps/Empathy%20map_2026-08-21_22-43-14.png)

*(Empathy Map 4)* 

![Empathy map 4](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Empathy_Maps/Empathy%20map.png)


## Prospective Personas

*(Persona 1)*
![Persona 1](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Personas/Persona.drawio.png)

*(Persona 2)*
![Persona 2](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Personas/Persona3.drawio.png)

*(Persona 3)*
![Persona 3](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS3/Personas/Personareduced.drawio.png)


## Analytics Persona

![Analitic](https://github.com/Andres-acg-source/Moviles/blob/6362de2f503c27a1eb904e1a960c08900bcbd466/MS4/Analytics_Persona.drawio.png)

