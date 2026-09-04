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

## Quality Scenarios
*(Framework: Scenario Name | Source | Stimulus | Artifact | Response | Response Measure)*

| Scenario Name | Source | Stimulus | Artifact | Response | Response Measure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Underground Map Availability** 