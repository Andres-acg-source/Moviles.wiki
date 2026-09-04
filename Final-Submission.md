# Final Submission

## Functional Scenarios
*(Framework: User Action | System Response | Execution Context)*

| User Action | System Response | Execution Context |
| :--- | :--- | :--- |
| User selects a predicted free spot and requests a reservation. | System validates availability, locks the spot for a short window, and issues a digital reservation ticket. | User is at home, planning their commute 1 hour before departure. |
| User opens the interactive floor map to check current occupancy. | System fetches real-time data from sensors/check-ins and highlights available spots on the map. | User has just arrived at the parking lot entrance. |
| User enters their destination building in the search bar. | System calculates the shortest walking path from available spots to the building and sorts the list. | User is searching for the most convenient spot to park. |
| User receives a push notification about predicted occupancy. | System warns the user that the lot is expected to be full by their usual arrival time. | 30 minutes before the user's typical departure time. |
| User pays for the parking extension via the app. | System processes the payment, updates the digital permit, and sends a confirmation receipt. | User is in class and receives a time-limit warning. |

**[TEAM: Add more functional scenarios here - We need at least 6-12 total]**

---
# Final Submission

## Functional Scenarios
*(Framework: User Action | System Response | Execution Context)*

| User Action | System Response | Execution Context |
| :--- | :--- | :--- |
| User selects a predicted free spot and requests a reservation. | System validates availability, locks the spot for a short window, and issues a digital reservation ticket. | User is at home, planning their commute 1 hour before departure. |
| User opens the interactive floor map to check current occupancy. | System fetches real-time data from sensors/check-ins and highlights available spots on the map. | User has just arrived at the parking lot entrance. |
| User enters their destination building in the search bar. | System calculates the shortest walking path from available spots to the building and sorts the list. | User is searching for the most convenient spot to park. |
| User receives a push notification about predicted occupancy. | System warns the user that the lot is expected to be full by their usual arrival time. | 30 minutes before the user's typical departure time. |
| User pays for the parking extension via the app. | System processes the payment, updates the digital permit, and sends a confirmation receipt. | User is in class and receives a time-limit warning. |
| User requests an EV charging spot specifically. | System filters only EV-enabled spots, verifies real-time availability, and allows the user to reserve one. | User is an EV owner needing a charge during their stay. |
| User triggers the 'Check-in' action upon arrival. | System assigns the reserved spot, provides the exact floor/section, and marks the spot as occupied in the system. | User has just reached the parking lot gate. |
| User requests wayfinding back to their vehicle. | System retrieves the stored check-in location and provides a guided path from the user's current position to the car. | User has finished their activity and is returning to the parking lot. |
| User views historical occupancy patterns. | System displays a chart of peak hours and typical vacancy by level for the current day of the week. | User is planning their trip for tomorrow to avoid crowds. |
| User reports a 'stale' spot (physically free but marked occupied). | System acknowledges the report, triggers a re-verification of the spot, and updates the status to 'Free'. | User is physically at the spot and notices it is empty. |
| User reserves an accessible parking spot. | System verifies the user's digital permit for reduced mobility and grants the reservation if available. | User with limited mobility is planning their arrival on campus. |
| User receives a notification that their reservation window is expiring. | System warns the user that they have 5 minutes left to arrive or the spot will be released to other drivers. | User is stuck in traffic and will arrive late. |

---

## Quality Scenarios
*(Framework: Scenario Name | Source | Stimulus | Artifact | Response | Response Measure)*

| Scenario Name | Source | Stimulus | Artifact | Response | Response Measure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Underground Map Availability** | User | User opens the floor map while parked in P2 (no signal). | Local Cache / Map UI | System displays the last cached map and a 'Offline' indicator. | Map loads in < 1s without network. |
| **Reservation Concurrency** | System | Two users attempt to reserve the same spot at the exact same millisecond. | Booking Database | System grants the spot to one user and notifies the other that the spot was just taken. | Zero overbooking of the same spot. |
| **Prediction Accuracy** | User | User arrives at the lot at the predicted time. | Occupancy Engine | The actual available spots match the prediction within a 10% margin of error. | Prediction accuracy $\ge$ 90%. |
| **Onboarding Efficiency** | New User | User attempts to make their first reservation after installing the app. | Reservation Flow | User completes the full reservation process without external help. | Process completed in < 2 minutes. |
| **Payment Reliability** | User | User submits a payment for parking extension during peak network traffic. | Payment Gateway | System ensures the transaction is processed exactly once (no double charging). | 100% transaction integrity. |
| **Recovery from Crash** | User | App crashes while the user is in the middle of the reservation flow. | Session State | Upon restart, the system restores the session state and returns the user to the last step. | 0% loss of input data. |
| **Live Map Responsiveness** | User | User clicks 'Refresh' on the occupancy map. | Network / UI | System updates all spot statuses and re-renders the map. | Map updates in < 2 seconds. |
| **Geofencing Accuracy** | System | User drives away and leaves the campus perimeter. | Geofencing Service | System automatically marks the spot as free and releases the reservation. | Spot status updates within 30s of exit. |

## Quality Scenarios
*(Framework: Scenario Name | Source | Stimulus | Artifact | Response | Response Measure)*

| Scenario Name | Source | Stimulus | Artifact | Response | Response Measure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Underground Map Availability** 