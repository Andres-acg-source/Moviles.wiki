**Repositories and project tracking**

| Item | Link |
| :--- | :--- |
| Android app (Flutter) | https://github.com/Rodri45/Moviles-Dart |
| iOS app (SwiftUI) | https://github.com/nbobadillah/Parkwise |
| Backend | https://github.com/Andres-acg-source/Moviles-Backend |
| Analytics dashboard | https://parkwise-api-a1f0.onrender.com/dashboard/ |
| Sprint 4 milestone team and wiki | [Final Submission ‐ Sprint 4 in Moviles](https://github.com/Andres-acg-source/Moviles/milestone/9?closed=1) |
| Sprint 4 milestone backend | [Final Submission ‐ Sprint 4 in Moviles-Backend](https://github.com/Andres-acg-source/Moviles-Backend/milestone/1?closed=1) |
| Sprint 4 milestone FrontEnd Flutter | [Final Submission ‐ Sprint 4 in Moviles-Dart](https://github.com/Rodri45/Moviles-Dart/milestone/2?closed=1) |
| Sprint 4 milestone FrontEnd Swift | [Final Submission ‐ Sprint 4 in Parkwise](https://github.com/nbobadillah/Parkwise/issues?q=is%3Aissue%20milestone%3A%22Final%20Submission%20%E2%80%90%20Sprint%204%22) |
| Kanban board |[Kanban](https://github.com/users/Rodri45/projects/3) |

# 1. Value Proposition

## 1.1 What we promised

In Sprint 1 we described ParkWise like this:

> ParkWise offers students and users of Universidad de los Andes parking facilities a faster, more informed, and reliable way to find and manage parking spaces. The app combines real time availability data, occupancy forecasting, space reservation, and navigation to available spots, allowing users to stay informed about parking conditions both before and during their arrival. [...] It also addresses specific needs, such as locating spaces for electric vehicles or individuals with reduced mobility.

## 1.2 What the app delivers

| Promise | What the app does today | Features and BQs that support it |
| :--- | :--- | :--- |
| Real time availability | The map of each level refreshes every 5 seconds, and Home shows the free spots of the three levels. | Level map, Home, BQ1 |
| Occupancy forecasting | Home recommends a level for the arrival time, Forecast shows the day hour by hour, and Plan your week shows the whole week with the best times near the usual arrival. | Forecast, Plan your week, BQ8, BQ10, BQ14 |
| Space reservation | The driver reserves a spot, sees the countdown and checks in. "I parked" and "I left" work without signal and are sent later. The hold is released by itself when it expires. | Reserve, BQ5, BQ6, BQ7, BQ11 |
| Navigation to available spots | Find a spot sorts the free spots by walking minutes to the destination building, and the driver can search by voice. Find my car guides the driver back with the GPS. | Find a spot, Voice search, Find my car, BQ2, BQ13, BQ16 |
| Before and during the arrival | Before leaving: forecast, week planner and best time to reserve. On arrival: live map, nearby lots when the campus is full and Notify me. Underground: every view keeps working with what is saved on the phone. | Home, No campus spots, Offline, BQ4, BQ9 |
| Electric vehicles and reduced mobility | The Accessible and EV spots view and the filters show only those spots and how often one of them is free at each hour. | Accessible and EV spots, BQ12 |

The Sprint 1 problems that the app now covers are PAS 1 (morning uncertainty), PAS 2 (special spots), PAS 4 (finding the car), PAS 5 (overflow to nearby lots), PAS 8 (occasional drivers, with Plan your week), PAS 9 (reservations that are never used), PAS 11 (no signal underground) and PAS 12 (evidence for the university). PAS 7 (stale availability) is covered in part: drivers can now report a spot that does not match what the app shows.

## 1.3 What changed from the first proposal

- **The occupancy is simulated.** We are not connected to the gates or to sensors in the spots, so the backend simulates the occupancy. Reservations, check-ins, sessions, GPS positions, reports and telemetry are real. The reports of Sprint 4 (BQ15) are the first data that comes from the parking lot itself, and they tell us how far the simulation is from what drivers see.
- **No payments.** PAS 3 (payments and permits) was left out. Paying from the app needs an agreement with the university and a payment provider, which we could not have in the course. Because of that, the transaction fees of the revenue model are not implemented.
- **No gate queue indicator and no departure notification.** PAS 6 needs a camera or a counter at the gate, and PAS 10 needs the class schedule of the driver. Instead, the app gives the best time to reserve (BQ6) and the best times of the week (BQ14).
- **Voice search was added.** It was in the Sprint 1 list as a question (Voice Versus Text Search) and in the first prototype as a button, but it was never built until now. A driver at the wheel cannot type, so in Sprint 4 Find a spot can be used by voice, and BQ13 and BQ16 tell us if it is worth keeping.

## 1.4 Revenue model against the implementation

| Revenue stream (Sprint 1) | State | What supports it |
| :--- | :--- | :--- |
| Freemium subscription | The premium features exist: forecast, week planner, reservation and Find my car. There is no paywall yet. | BQ8 says whether drivers who check the forecast park more often, which is the argument to charge for it. |
| University analytics (B2B) | The dashboard is a first version of the report for the university. | BQ4 (unmet demand), BQ12 (special spots) and BQ17 (demand over capacity) are always aggregated, never per driver. |
| Partner lot referral | The app sends drivers to the nearby lots and asks if they parked there. | BQ9 counts the drivers that each lot receives, which is the basis for a referral fee. |
| Reservation and payment fees | Not implemented, because there are no payments. | BQ5 and BQ7 show how reservations are used. |


---

# 2. Business Questions

## 2.1 Overview

In this sprint each member implemented one new business question, different from the twelve of Sprints 2 and 3. Each pair that builds the same feature on both platforms asks a different question about it: Rodrigo and Nicolás about voice search, Andrés and Julián about the week planner, and Fabio and Felipe about the problem reports.

All eighteen questions are answered in one dashboard that reads the same database that both apps use (section 3).

## 2.2 Sprint 4 Business Questions

| ID | Business Question | Type | In Sprint 1? | Justification | Owner | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BQ13 | What proportion of searches is performed by voice rather than text, and which modality has the higher rate of a result being selected? | Type 3 | Yes (Voice Versus Text Search) | Engine noise and echo underground can make voice worse than typing. If voice searches are rare or end in a chosen spot less often than typed ones, the feature should be improved or removed. | Rodrigo García | `spot_search` and `spot_selected` from both apps, BQ13 card |
| BQ14 | Which day and time slot of the week has the lowest predicted occupancy on each level, close to the time the driver usually arrives? | Type 2 | No, new (follows Predicted Occupancy by Level) | Occasional drivers do not know when the lot fills (PAS 8). The answer is shown to the driver in Plan your week as the best times of the week. | Andrés Cáceres | `GET /predictions/week`, Plan your week in both apps, `week_viewed` and `week_slot_used`, BQ14 card |
| BQ15 | What is the deviation between the occupancy ParkWise shows and the occupancy drivers find on site, by level and time slot? | Type * | Yes (Reported Versus Verified Occupancy) | The occupancy is simulated, so we need to know how far it is from what drivers see. It tells us how much margin of error to show with the predictions and whether it is worth asking the university for the gate counts. | Fabio Higuera | Table `spot_reports` with the state shown when each report was made, BQ15 card |
| BQ16 | How long does voice recognition take and how often does it fail, by device model, OS version and level? | Type 1 | No, new (same idea as Map Load Performance) | Voice is used where the signal is worst. If recognition is slow or fails underground, the driver gives up and types, which also explains the results of BQ13. | Nicolas Bobadilla | `voice_recognition` from both apps, BQ16 card |
| BQ17 | On which days and time slots does the demand exceed the capacity of each level? | Type 4 | No, new (follows Unmet Demand by Time Slot and Zone) | The university decides capacity without evidence (PAS 12). Demand against capacity by day and slot tells them where more spots or other transport would help. It is always aggregated, never per driver. | Julián Bohórquez | Reservations, check-ins, searches with the campus full and capacity of each level, BQ17 card |
| BQ18 | Which problem types are reported most, and how many reports include a photo? | Type 3 | No, new | Reporting takes time, and the photo is the slowest step. If almost nobody adds a photo, or one category is never used, the form should be shorter. | Felipe Sales | Table `spot_reports`, BQ18 card |

## 2.3 Changes from Sprint 1

- With BQ13 and BQ15 all fourteen questions of the Sprint 1 list are implemented. A team of six needs eighteen questions in three sprints, so four questions are new: BQ14, BQ16, BQ17 and BQ18. Each one follows a question of the list and uses a feature of this sprint. Every type has at most one question more than in the Sprint 1 list: 3 Type 1, 5 Type 2, 5 Type 3, 3 Type 4 and 2 Type *.
- BQ15 in Sprint 1 compared the app with the official gate counts, which we do not have. We use the reports of the drivers instead: every report saves what the app was showing for that spot at that moment, so the deviation can be measured by level and slot.

## 2.4 All the business questions

| ID | Name | Type | Sprint | Owner |
| :--- | :--- | :--- | :--- | :--- |
| BQ1 | Map Load Performance and Failure Rate | Type 1 | 2 | Andrés Cáceres |
| BQ2 | Walking Time per Spot | Type 2 | 2 | Nicolas Bobadilla |
| BQ3 | Filter Usage Distribution | Type 3 | 2 | Felipe Sales |
| BQ4 | Unmet Demand by Time Slot and Zone | Type 4 | 2 | Julián Bohórquez |
| BQ5 | Reservation Policy Optimization | Type * | 2 | Fabio Higuera |
| BQ6 | Personal Reservation Lead Time | Type 2 | 2 | Rodrigo García |
| BQ7 | Reservation Conversion Gap | Type 3 | 3 | Rodrigo García |
| BQ8 | Prediction Versus Live-Only Usage | Type 3 | 3 | Andrés Cáceres |
| BQ9 | Off-Campus Redirect Value | Type 4 | 3 | Fabio Higuera |
| BQ10 | Predicted Occupancy by Level | Type 2 | 3 | Nicolas Bobadilla |
| BQ11 | Reservation Flow Latency and Crashes | Type 1 | 3 | Julián Bohórquez |
| BQ12 | Specialized Spot Availability | Type 2 | 3 | Felipe Sales |
| BQ13 | Voice Versus Text Search | Type 3 | 4 | Rodrigo García |
| BQ14 | Best Day and Slot of the Week | Type 2 | 4 | Andrés Cáceres |
| BQ15 | Reported Versus Verified Occupancy | Type * | 4 | Fabio Higuera |
| BQ16 | Voice Recognition Time and Failures | Type 1 | 4 | Nicolas Bobadilla |
| BQ17 | Demand Over Capacity by Day and Slot | Type 4 | 4 | Julián Bohórquez |
| BQ18 | Reported Problem Types and Photos | Type 3 | 4 | Felipe Sales |

---

# 3. Analytics Pipeline and Dashboard

The pipeline is the same as in Sprint 3: both apps send telemetry events, the backend records reservations, check-ins, occupancy snapshots and now the problem reports, and everything goes to one PostgreSQL database.

```mermaid
flowchart TD
    subgraph Collect["1. Collection (phone)"]
        direction TB
        Droid["Android app<br/>TelemetryClient"]
        IOS["iOS app<br/>TelemetryService"]
        Queue[("Offline queues<br/>events, actions and reports")]
    end

    subgraph Ingest["2. Ingestion (Moviles-Backend)"]
        direction TB
        Tel["POST /telemetry"]
        Ops["/reservations, /levels<br/>and /predictions/week"]
        Rep["POST /reports<br/>with the photo"]
        Sim["Occupancy simulator<br/>snapshot every 15 min"]
    end

    subgraph Store["3. Storage (one PostgreSQL on Neon)"]
        direction TB
        Events[("telemetry_events")]
        Res[("reservations")]
        Snap[("occupancy_snapshots")]
        Reports[("spot_reports")]
    end

    subgraph Agg["4. Aggregation (one SQL query per BQ)"]
        direction TB
        S2["BQ1 to BQ6"]
        S3["BQ7 to BQ12"]
        S4["BQ13 to BQ18"]
    end

    subgraph Use["5. Consumption"]
        direction TB
        Dash["Team<br/>dashboard /dashboard/"]
        Driver["Driver, inside the app<br/>BQ2, BQ6, BQ10, BQ12, BQ14"]
    end

    Collect --> Ingest --> Store --> Agg --> Use
```

**Diagram Rationale**

- Collection: events and reports made without signal wait in the queue of each app and are sent when the connection returns, so the questions also count what happens underground.
- Storage: the only new table is `spot_reports`. The photo is saved in the database because the disk of the Render free plan is erased on every deploy.
- Aggregation: each question is one SQL query in its own file in `src/analytics/`, and `GET /api/v1/analytics/summary` puts them together.
- Consumption: the Type 2 questions go back to the driver inside the app. All eighteen are shown to the team in the dashboard.
- Privacy: the dashboard needs a session and only shows aggregated values. User ids and report photos never appear in it.

## 3.1 Dashboard

The dashboard of Sprint 3 now has a Sprint 4 block with one card per new question, with its owner, type and a table under each chart. It reads the same database as the apps, and it refreshes every 30 seconds while the tab is visible.


| BQ | Owner | Type | What the card shows |
| :--- | :--- | :--- | :--- |
| BQ13 | Rodrigo García | Type 3 | Searches by voice and by text per platform, share of each that ended in a chosen spot, and voice searches that ended in the keyboard |
| BQ14 | Andrés Cáceres | Type 2 | Best day and hour of each level, and how many drivers used a suggested time |
| BQ15 | Fabio Higuera | Type * | Reports per level and hour, and the share that contradicts the state shown by the app |
| BQ16 | Nicolas Bobadilla | Type 1 | Median and 90th percentile of the recognition time, and failures by cause, device, OS version and level |
| BQ17 | Julián Bohórquez | Type 4 | Days and hours where the demand of a level is over its capacity |
| BQ18 | Felipe Sales | Type 3 | Reports per problem type and platform, with the share that has a photo and a note |

The cards of BQ1 to BQ12 are described in the Sprint 3 page.

## 3.2 How the Sprint 4 questions are computed

Both apps send the same events with the same properties, so each question reads one table.

| BQ | Data collected | How it is computed |
| :--- | :--- | :--- |
| BQ13 | `spot_search` (`searchId`, `mode` voice or text, `resultCount`, `fromCache`, `offline`) every time Find a spot shows the result of a search, and `spot_selected` with the `searchId` and `mode` of the search it came from | Per platform and mode: searches, share of voice, and share of searches with at least one `spot_selected` with the same `searchId`. A voice search that ended in the keyboard is counted apart |
| BQ14 | Occupancy snapshots of the last four weeks, `week_viewed` (`level`, `arrivalHour`) and `week_slot_used` (`day`, `hour`, `level`, `predicted`) | `GET /predictions/week` averages the occupancy of the same weekday and hour in the four previous weeks, from 6:00 to 19:00. The card finds the arrival hour drivers set most often in Plan your week and shows, for each level, the hour from Monday to Friday with the lowest predicted occupancy within one hour of it, plus the share of views that ended in "Use this time" |
| BQ15 | Each report saves the spot, the level, the problem type and the state the app was showing for that spot | Per level and hour, last 28 days: reports, reports that contradict the state shown (for example, a spot shown as free and reported as occupied), and the share |
| BQ16 | `voice_recognition` once per voice attempt, at the final result or the failure (`latencyMs` from the moment it starts listening, `outcome` ok, no_match, error, no_permission or offline, `platform`, `deviceModel`, `osVersion`, and `level` of the open reservation on iOS) | Last 28 days. Median and 90th percentile of `latencyMs` of the attempts that ended `ok`, overall, per platform and per device and OS version (the 10 with most attempts). Every other outcome is a failure: share of failures by cause, platform, device and level (`none` without an open reservation) |
| BQ17 | Reservations and check-ins per level, searches made with the campus full (BQ4) and the capacity of each level | Per level, weekday and hour, last 28 days: demand against capacity. Slots where demand is higher than capacity are marked |
| BQ18 | Each report saves the type, whether it has a photo and whether it has a note | Per type and platform: reports, share with a photo and share with a note |

---

# 4. New Views

Each member built one new view. Each pair built the same view on both platforms, so the apps are still mirror apps.

| View | Android | iOS | What it does |
| :--- | :--- | :--- | :--- |
| Voice search | Rodrigo García | Nicolas Bobadilla | Opened from the microphone in Find a spot. The driver says what they need, for example "electric spot in P2", and Find a spot shows the free spots that match. It shows the words while they are recognized, examples of what to say and the recent searches. |
| Plan your week | Andrés Cáceres | Julián Bohórquez | Heat map of the predicted occupancy of the chosen level for the seven days of the week, hour by hour, with the best times near the arrival time of the driver. "Use this time" sets that time as the arrival time of Home. |
| Report a problem and My reports | Fabio Higuera | Felipe Sales | The driver reports a spot that does not match the app: occupied without a reservation, blocked, or with the sign or paint damaged, with an optional photo and note. My reports lists the reports with their state. |

**Android**

| Voice search | Plan your week | Report a problem | My reports |
| :---: | :---: | :---: | :---: |
| <img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/42d74659-8d18-4dae-915b-04dc3b3a84a4" /> | <img width="200"  alt="WhatsApp Image 2026-11-26 at 15 26 45" src="https://github.com/user-attachments/assets/25874139-0960-4e07-852f-80fe1d239e53" /> | <img width="200" alt="image" src="https://github.com/user-attachments/assets/9a8eb7f1-048e-4ca1-aa9c-91106400f2d9" /> | <img width="200" alt="image" src="https://github.com/user-attachments/assets/03816407-0549-4737-9834-fd26bf6dc919" /> |

**iOS**

| Voice search |
| :---: |
| <img width="200"  alt="image" src="https://github.com/user-attachments/assets/d8fcd160-df94-4713-a730-f81bdb00f296" /> |

| View | Implementation |
| :--- | :--- |
| Plan your week | Weekly occupancy heat map and suggested arrival times, as described above. |
| Report a problem | Opened from the selected spot on the parking map or from My reports. The driver chooses a spot and one of four problem types, can take a photo with the camera and add a note of up to 280 characters, and sends the report. The form adapts to portrait and landscape. |
| My reports | Opened from Profile. Shows reports with the spot, problem type, date, optional photo and note, and delivery state: Sent, Waiting for signal, Sending or Not accepted. A new report can also be started here. |

---

# 5. Micro-optimizations

## 5.1 How we measured

- Android: a log printed by the app and read in the Logging tab of Flutter DevTools, with the app in profile mode (`flutter run --profile`) on a real phone, never on an emulator.
- iOS: Instruments (Time Profiler, SwiftUI and Allocations) is the profiling approach for a real iPhone.
- Before-and-after comparisons use the same phone, the same data and the same steps on screen. The sections below distinguish recorded measurements from the implementation and profiling approach where no measured results are documented.

## 5.2 Android

#### Rodrigo García · Voice search

| | |
| :--- | :--- |
| Problem | While the driver speaks, the recognizer sends a new partial result every few hundred milliseconds. Each one started its own background isolate with `Isolate.run` to read the phrase, even in the middle of a word. We added a log that counts, for each phrase, how many times it was interpreted and how many of those results were thrown away. |
| Before | <img width="702" height="302" alt="rodri_antes" src="https://github.com/user-attachments/assets/2573ab43-24c6-4ca9-90b6-5634f622d99f" /> "puesto eléctrico en el nivel P2 zona B", three times, in profile mode on a real phone: 15, 15 and 17 interpretations, so 15 to 17 isolates for one phrase. |
| Change | The words are still drawn as they arrive, but the phrase is only interpreted after a pause of 300 ms: each partial result cancels the timer of the one before. The final result is always interpreted, and the pending one is cancelled when the driver stops, changes the language or leaves the view. The code is below. |
| After | <img width="702" height="302" alt="rodri_despues" src="https://github.com/user-attachments/assets/fa43f5df-b5a3-4bd2-b5bf-f09a66470d04" /> The same phrase three times: 2, 3 and 3 interpretations. |
| Result | From 15.7 to 2.7 isolates per phrase on average, about 83 % less work while the driver speaks. The chips still appear as soon as there is a short pause, and the final result does not change. |

```dart
case SpeechHeard(:final words):
  this.words = words;
  notifyListeners();
  _previewTimer?.cancel();
  _previewTimer = Timer(_previewDelay, () => unawaited(_preview(words)));
```

#### Andrés Cáceres · Plan your week

| | |
| :--- | :--- |
| Problem | Plan your week listens to its view model, so every notifyListeners rebuilt the heat map in that frame. Changing the level or the arrival time notifies twice, and saving the week file notifies once more, while the 98 cells of the map (7 days by 14 hours) only change when the heat map itself changes. We added a log that counts how many cells of the map are built in each frame. |
| Before | <img width="702" height="302" alt="WhatsApp Image 2026-11-27 at 13 36 20 (1)" src="https://github.com/user-attachments/assets/6e2bfa80-442d-4367-9be9-e7c7993bbbf1" /> One change built the 98  cells in two or three frames in a row (three lines about 100 ms apart), and every interaction built them again.|
| Change | The screen keeps the grid widget in its state and makes a new grid only when the rows or the hours change, so Flutter skips the 98 cells in every other rebuild. The code is below. |
| After | <img width="702" height="302" alt="WhatsApp Image 2026-11-27 at 13 36 20" src="https://github.com/user-attachments/assets/0400124f-2926-4b86-937b-4de93074b12e" /> Every change of the map  builds the 98 cells in one frame, and the rebuilds that do not change the map build no cell at all: the rebuild  lines are now seconds apart. |
| Result | One change of the map now builds the whole grid once instead of two or three times, and a rebuild of the view model that does not change the map builds no cell. The heat map on the screen does not change. |

``` dart
List<HeatRow>? _gridRows;
List<int>? _gridHours;
Widget _grid = const SizedBox.shrink();

Widget _heatGrid(WeekPlanViewModel week) {
  final rows = week.heatMap.rows;
  final hours = week.hours;
  if (!identical(rows, _gridRows) || !identical(hours, _gridHours)) {
    _gridRows = rows;
    _gridHours = hours;
    _grid = _HeatGrid(hours: hours, rows: rows);
  }
  return _grid;
}
```

#### Fabio Higuera · Report a problem

| | |
| :--- | :--- |
| Problem | The camera gives a photo of several megabytes. The background isolate decoded the whole photo with the `image` package before making it smaller, which took a long time and a lot of memory while the view said "Making the photo smaller on the phone". We added a log with the time and the sizes of each photo. |
| Before | <img width="702" height="302" alt="image" src="https://github.com/user-attachments/assets/d2839e5e-347c-49db-8ed8-0c4d91b56fee" /> Three photos in profile mode on a real phone: 475, 386 and 580 ms, from about 2903 KB to 251 KB. |
| Change | image_picker asks the camera for the photo already resized to 1280 px with quality 90. Android does it in native code, so the isolate decodes a photo about ten times smaller. The isolate still compresses it until it is under 300 KB, so what is sent does not change. The code is below. |
| After | <img width="702" height="302" alt="image" src="https://github.com/user-attachments/assets/6b25c1f0-91c4-4313-a069-3899988def18" /> The same three photos: 196, 179 and 139 ms, from about 277 KB to 198 KB. |
| Result | The measured compression stage went from 480.3 ms to 171.3 ms on average, about 2.8 times faster (64.3% less time). The time of the log does not include the resize that Android does when the camera returns the photo. |

```dart
static const cameraQuality = 90;

@override
Future<Uint8List?> takePhoto() async {
  final file = await _picker.pickImage(
    source: ImageSource.camera,
    maxWidth: maxPhotoSide.toDouble(),
    maxHeight: maxPhotoSide.toDouble(),
    imageQuality: cameraQuality,
  );
  if (file == null) return null;
  return file.readAsBytes();
}
```

## 5.3 iOS

#### Nicolas Bobadilla · Voice search

| | |
| :--- | :--- |
| Problem | While the driver speaks, `SFSpeechRecognizer` sends a new partial result several times per second. Each one was interpreted in the actor `PhraseInterpreter`, and many of those results were thrown away because a newer one had already arrived. We added an `OSSignposter` interval around each interpretation and a log that counts, for each phrase, how many were interpreted and how many were thrown away. |
| Before | Every partial result was interpreted, including those superseded by newer results. |
| Change | The words are still drawn as they arrive, but the phrase is only interpreted after a pause of 300 ms: each partial result cancels the waiting `Task`, and the new one waits with `Task.sleep`. The final result is always interpreted, and the waiting task is cancelled when the driver stops, changes the language or leaves the view. The code is below. |
| After | The waiting interpretation is cancelled when a newer partial result arrives. The final result is still interpreted. |
| Result | The debounce is designed to avoid unnecessary interpretations while the driver speaks. The chips still appear as soon as there is a short pause, and the final result does not change. |

```swift
case .heard(let phrase, isFinal: false):
    words = phrase
    preview?.cancel()
    preview = Task { [weak self] in
        try? await Task.sleep(for: .milliseconds(300))
        guard !Task.isCancelled else { return }
        await self?.interpretPreview(phrase)
    }
```

#### Felipe Sales · Report a problem

| | |
| :--- | :--- |
| Problem | The camera can produce a large image, but the backend accepts JPEG photos of at most 300 KB. Resizing and repeatedly encoding a large image consumes CPU time and memory. |
| Before | The baseline photo compressor is recorded in commit `c976321`. It provides the reference implementation for the before-and-after comparison. |
| Change | `ReportPhotoCompressor` prepares a thumbnail with a maximum side of 1280 pixels using `UIImage.preparingThumbnail(of:)`, with a resizing fallback. It normalizes the orientation and tries JPEG quality levels 0.8, 0.7, 0.6 and 0.5. If none fits, it reduces the dimensions and tries again. Compression runs in a detached task outside the main actor. The optimized version is recorded in commit `b1f0fa2`. |
| After | The optimized path uses the smaller image for the JPEG encoding attempts. The result contains the original and compressed byte counts, the number of attempts and elapsed milliseconds. `OSSignposter` and `Logger` instrument the compression for profiling. |
| Result | The implementation limits the dimensions and transmitted JPEG size without blocking the main actor with compression work. It is designed to reduce the cost of encoding and keep the form responsive. The speedup and peak-memory difference are not quantified here. |

The relevant implementation is in [`ReportPhotoCompressor.swift`](https://github.com/nbobadillah/Parkwise/blob/b1f0fa2/SmartParking/Services/ReportPhotoCompressor.swift). The baseline and optimized versions can be compared with the same photos and build configuration using Instruments (Time Profiler, Points of Interest and Allocations). The compression interval measures the compressor itself, not the entire camera interaction. The original byte count refers to the input JPEG passed to the compressor, not the native camera file size.

---

# 6. Eventual Connectivity

## 6.1 Scenarios and strategies

ParkWise is used in the place with the worst signal on campus. P2 and P3 are underground and have no signal at all, and the ramps and the gate have a weak one.

| ID | Scenario | Where it happens | What the app must do |
| :--- | :--- | :--- | :--- |
| EC1 | No signal at all | P2 and P3, and some corners of P1 | Keep working with what is on the phone and say clearly that it is not live |
| EC2 | The signal is lost in the middle of an action | Tapping "I parked" or sending a report while driving down the ramp | Not lose the action and not apply it twice |
| EC3 | Weak or slow network | The ramps and the gate, where the phone shows signal but requests do not finish | Not freeze waiting. Requests have a time limit, and after three failures in a row the app stops trying for a moment and answers from the phone |
| EC4 | The app is opened without signal | The driver opens ParkWise already underground | Open with the saved session and data, not with an error screen |
| EC5 | The signal comes back | Leaving the parking lot | Send what is waiting, in order, and reload the screens by themselves |
| EC6 | The phone has internet but the server cannot be reached | The backend is restarting or waking up | Behave as in EC1 and say that the server could not be reached |
| EC7 | Voice recognition cannot work | No signal for the speech service of the phone, or no permission for the microphone | Say why and move to the keyboard with what was already heard |

Strategies, with the names used in the tables:

- **Network, then saved copy:** ask the server first, and if it cannot be reached show the last copy saved on the phone with the time it was saved.
- **Saved copy first:** show what is on the phone at once, and ask the server only if the copy is old.
- **Prefetch:** download what will be needed underground while there is still signal.
- **Local queue:** save the action on the phone and send it when the signal returns.
- **Optimistic update:** show the result of a queued action at once, as if the server had already accepted it.
- **Online only, with a reason:** for actions that only the server can decide, disable the button and explain why, keeping what the driver already chose.
- **Local computation:** compute on the phone what can be computed with saved data, such as filters, search and recommendations.
- **Reload by itself:** when the signal returns, every view reloads without the driver pulling to refresh (section 11).

There is no generic message for the whole app. Each view has its own behavior and its own message.

## 6.2 Android

| View | Owner | Scenarios | What the app does | Strategy | Why |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Voice search *(Sprint 4)* | Rodrigo García | EC1, EC7, EC5 | The recent searches come from the phone and can be repeated without speaking. If the phone cannot recognize voice without signal, the view says why, and Type instead opens the keyboard with the words already heard. The search runs on the saved copy of the spots, with its time, and the events wait in the queue. | Saved copy first. Local computation | The driver is in the car and probably underground. The search must still give an answer, and the driver must know why voice did not work. |
| Plan your week *(Sprint 4)* | Andrés Cáceres | EC1, EC4, EC5 | Shows the week saved in a file with the date it was saved. Days that were not saved are marked, and the best times only use the saved days. It reloads by itself when the signal returns. | Network, then saved copy. Local computation | The pattern of a week changes slowly, so a copy from the same week is still useful to plan. |
| Report a problem and My reports *(Sprint 4)* | Fabio Higuera | EC1, EC2, EC5 | Without signal the report and its photo are saved on the phone and shown as "Waiting for signal". They are sent by themselves when the signal returns, one at a time, and My reports shows each state. | Local queue with optimistic update | The problems are found inside the lot, where there is no signal. If the report needed the network, nobody would send it. |
| Login | Rodrigo García | EC1, EC4, EC5 | The button changes to "Waiting for connection" and a banner explains that signing in needs the server. What was typed stays in the form, and the button turns on by itself when the signal returns. With a saved session the app opens directly. | Online only, with a reason | A login cannot be queued: the password must not be stored and only the server can check it. Telling the driver why avoids repeated taps. |
| Register | Rodrigo García | EC1, EC2 | Name and email are saved on the phone while the driver types. Without signal the button is off with an explanation. When the screen opens again the form is filled with the draft and a banner says so. The password is never saved. | Local draft, online only | The driver does not have to type everything again, and no credential stays on the phone. |
| Find a spot | Rodrigo García | EC1, EC3 | The list comes from the last copy of the three levels, with its time. Filters, search and the recommended spot are computed on the phone, and the driver can still choose a spot and go to Reserve. | Network, then saved copy. Local computation | The driver can still decide where to go, and the time of the copy says how old it is. |
| Reserve | Rodrigo García | EC1, EC2, EC5 | "I parked" and "I left" are saved in a local queue and the screen shows the result at once. A banner says how many actions are waiting. The queue is sent in order when the signal returns. The countdown keeps running with the time set by the server. Creating a reservation needs the server, so the button is off and the chosen spot stays selected. | Local queue with optimistic update. Online only for new reservations | The check-in happens where there is no signal, so it cannot depend on it. A new reservation is different: two phones could take the same spot, so only the server can confirm it. |
| Home | Andrés Cáceres | EC1, EC4, EC5 | The level summary and the forecast of the day come from the phone, with the time they were saved. The recommended level for the chosen arrival time is computed on the phone from the saved forecast, so changing the time still works. Everything reloads by itself when the signal returns. | Network, then saved copy. Local computation | The forecast changes slowly, so a copy from the same morning is still useful to plan the arrival. |
| Level map | Andrés Cáceres | EC1, EC3, EC5 | The map shows the saved copy of the level with its time. The refresh every 5 seconds pauses while there is no signal and starts again when it returns. The map opens on the last level the driver used, which is marked in the level chips. When Home opens with signal the three levels are downloaded, so P2 and P3 are already on the phone when the driver goes down. | Prefetch. Network, then saved copy | P2 and P3 are where the map matters most and where there is no signal. Asking every 5 seconds without signal only spends battery. |
| Forecast *(new)* | Andrés Cáceres | EC1, EC4 | Opened from the forecast card in Home. Hour by hour forecast of the three levels for the chosen arrival time, with the predicted occupancy of each level and the recommended one. Without signal it reads the forecast saved in a file for that date and shows when it was saved. | Network, then saved copy. Local computation | The driver can plan the trip before leaving, even from a place with poor signal. |
| Accessible and EV spots *(new)* | Andrés Cáceres | EC1, EC4 | Two entries in Home open the spots of the three levels already filtered to accessible or charging spots, with the recommended one first. Without signal the list comes from the saved copy with its time, and the filter and the recommendation are computed on the phone. | Network, then saved copy. Local computation | A driver with reduced mobility or an electric car can only use a few spots, so seeing only those, even underground, saves time. |
| No campus spots | Fabio Higuera | EC1, EC3, EC5 | The nearby lots come from the copy saved in SQLite, with their photos from the image cache. Navigate still opens Google Maps with the address, and the redirect is saved on the phone and sent later. The question "Did you park here?" of BQ9 can be answered without signal. Notify me pauses without signal, says so, and continues when the signal returns. | Saved copy first. Local queue | When the campus is full the driver is at the gate, in a hurry and with weak signal. The lots change rarely, so the saved copy is reliable. |
| Find my car | Fabio Higuera | EC1, EC4 | Level, spot and the position saved at check-in come from the phone when the backend cannot be reached. Distance and walking minutes come from the GPS, which does not need data. Underground the app uses the last known position and says so. A check-in still waiting in the queue already counts as parked. | Saved data first. Sensor without network | This view is used exactly underground, so it must not depend on the network. |
| Offline | Fabio Higuera | EC1, EC4, EC5 | Shows the saved summary of the levels, the open reservation, the saved map of its level and how many actions are waiting to be sent. It closes by itself when the signal returns. | Saved data first | It is the screen the driver reaches from Home without signal, and it puts together what still works. |
| Profile | Fabio Higuera | EC1 | The reservation history comes from SQLite with the label "Saved on this phone". Signing out without signal asks for confirmation when actions are waiting, because they are deleted with the session. | Network, then saved copy | The driver can check past reservations anywhere, and nothing is lost by surprise when signing out. |

## 6.3 iOS

| View | Owner | Scenarios | What the app does | Strategy | Why |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Voice search *(Sprint 4)* | Nicolas Bobadilla | EC1, EC7, EC5 | The recent searches come from SwiftData and can be repeated without speaking. Without signal the app asks iOS to recognize the voice on the phone when the iPhone supports it, and the banner says so; if it does not, the view says why, and Type instead opens the keyboard with the words already heard. The photo of the destination comes from the image cache. The search runs on the saved copy of the spots with its time, and the events wait in the telemetry queue. When the signal returns the banner goes away and the destination loads by itself. | Saved copy first. Local computation | Same as Android: the driver is in the car and probably underground. The search must still give an answer, and the driver must know why voice did not work. |
| Report a problem and My reports *(Sprint 4)* | Felipe Sales | EC1, EC2, EC5 | The selected spot, type and note are saved as a draft. On submission, the report is persisted in SwiftData and its optional compressed JPEG is saved in a file before trying the server. Without signal, My reports shows the queued report as "Waiting for signal" alongside the saved history. The queue sends reports one at a time when connectivity returns and uses the same `clientId` on retries. The view refreshes as the queue changes. Reports refused by the server are marked "Not accepted". | Local draft. Local queue. Saved copy first | Reports are made underground. Persisting the report before sending prevents losing it during a connection failure; the stable `clientId` prevents duplicate reports on the server. |
| Login | Nicolas Bobadilla | EC1, EC4, EC5 | The sign in button is disabled and a message explains that signing in needs the server. The typed email stays. "Not now" still works and opens the app as a guest with the saved data. | Online only, with a reason | Signing in needs the server, but looking at the parking does not need an account. |
| Register | Nicolas Bobadilla | EC1, EC2 | Name and email are saved on the phone while the driver types and come back when the screen opens again. The password is never saved. Without signal the button is disabled with the reason. | Local draft, online only | Same as Android: nothing has to be typed again and no credential stays on the phone. |
| Home | Nicolas Bobadilla | EC1, EC4, EC5 | The level summary, the forecast and the card with the three levels of BQ10 come from files saved on the phone, with their time. The recommended level for the chosen arrival time is computed on the phone from the saved forecast. | Network, then saved copy. Local computation | The driver plans before leaving, and the forecast of the morning is still valid without signal. |
| Parking map | Nicolas Bobadilla | EC1, EC3, EC5 | The map shows the saved copy with its time. The refresh loop stops without signal and starts again when it returns. The three levels are downloaded when Home loads with signal. | Prefetch. Network, then saved copy | Same reason as the Android map: the levels without signal are the ones the driver needs most. |
| Reserve spot | Julián Bohórquez | EC1, EC2, EC5 | Confirm is disabled without signal with the reason, and the chosen spot stays selected. "I parked" and "I left" are saved in a queue in SwiftData, the screen changes at once, and the actions are sent in order when the connection returns. The countdown uses the expiration time saved with the reservation. If the server refuses an action, the driver sees why. | Local queue with optimistic update. Online only for new reservations | Same reason as Android. Both apps use the same rules, so a reservation behaves the same on both platforms. |
| Campus full | Julián Bohórquez | EC1, EC3, EC5 | The nearby lots come from the saved file with their time, and their photos from the image cache. Navigate opens Apple Maps with the address, and the question "Did you park here?" of BQ9 can be answered without signal. Notify me checks the campus every 30 seconds only while there is signal and pauses otherwise. | Saved copy first. Local queue | The driver is at the gate with weak signal. The alternatives must appear without waiting for the network. |
| Forecast *(new)* | Julián Bohórquez | EC1, EC4 | Hour by hour forecast of the three levels for today with the arrival time selector. Without signal it reads the saved file and shows when it was saved. | Saved copy first. Local computation | Same view as Android: the driver can plan the trip before leaving, even with poor signal. |
| Find car | Julián Bohórquez | EC1, EC4 | Level, spot and the position saved at check-in come from the phone. A check-in still waiting in the queue already counts as parked. Underground the GPS uses the last known location and the screen says so, with the time the car was saved. | Saved data first. Sensor without network | Same as Android: this view is needed where there is no signal. |
| Find spot | Felipe Sales | EC1, EC3 | The spots of the three levels come from the saved copy with its time. Filters, search and sorting by walking minutes are done on the phone. A result seen less than 30 seconds ago is shown at once from memory. | Network, then saved copy. Local computation | The driver can still choose a spot and see the walking minutes without signal. |
| Offline *(new)* | Felipe Sales | EC1, EC4, EC5 | Shows the saved summary of the levels, the open reservation, where the car is and how many actions are waiting. It closes by itself when the connection returns. It replaces the generic banner of Sprint 2. | Saved data first | It is the same screen of the prototype and of the Android app, so both platforms behave the same without signal. |
| Accessible and EV spots *(new)* | Felipe Sales | EC1, EC4 | The availability of accessible and charging spots by level and slot comes from the saved file with its date, and the filters of Find spot show the value for the current slot. | Saved copy first | This data changes from week to week, so an old copy still helps the driver decide. |
| Profile | Felipe Sales | EC1 | The signed in user comes from the saved session, and the history from SwiftData with the label "Saved on this phone". A reservation with an action still in the queue is marked "Waiting to send". Signing out works without signal, clears the Keychain and the data saved on the phone, and warns first if actions are waiting. | Network, then saved copy | The driver can check past reservations without signal and knows which changes the server has not received yet. |

## 6.4 Screenshots without signal

The screenshots below show the new views for which airplane-mode images are included. The screenshots of the views of Sprint 3 are in the Sprint 3 page.

| Voice search (Android) | Plan your week (Android) | Report a problem (Android) | My reports (Android) |
| :---: | :---: | :---: | :---: |
| <img width="200" alt="Voice search" src="https://github.com/user-attachments/assets/8521dde3-566a-408e-a2cc-db9ee8265dcf" /> | <img width="200" alt="Plan your week" src="https://github.com/user-attachments/assets/3f49bd4e-7d9a-46d6-8d74-17420a9a2c5f" /> | <img width="200" alt="Report a problem" src="https://github.com/user-attachments/assets/6c0bf135-9453-4947-8ad9-8b42b16f26a7" /> | <img width="200" alt="My reports" src="https://github.com/user-attachments/assets/77934e8a-e6c1-48ed-bee7-86e13f3ab929" /> |

| Voice search (iOS) |
| :---: |
| <img width="200" alt="image" src="https://github.com/user-attachments/assets/20d8b480-aecd-4500-a860-cc856df7ff10" /> |

For the iOS report views, the implemented offline flow is: sign in and load the parking data while online, turn on airplane mode, open Report a problem, choose a saved spot, add an optional photo and note, and send. My reports displays the locally saved report as "Waiting for signal". When airplane mode is turned off and the server accepts the report, its state becomes "Sent". This describes the expected behavior of the implementation rather than a recorded device test.

---

# 7. Local Storage

## 7.1 Android

| What | Where | Type | Owner | Why |
| :--- | :--- | :--- | :--- | :--- |
| Recent searches *(Sprint 4)* | SQLite, table `recent_searches` in `parkwise_local.db` | Relational database | Rodrigo García | The last ten searches, by voice or text, sorted by date. The oldest one is deleted when a new one comes in, which is one SQL statement. |
| Reports waiting to be sent *(Sprint 4)* | SQLite, table `pending_reports`, and the photo as a file in the private folder of the app | Relational database and local file | Fabio Higuera | The queue needs the order, a delete by id when a report is sent and the state of each one. The photo is binary, so it goes to a file and the row keeps its path. |
| Week forecast *(Sprint 4)* | JSON file `week_forecast.json` in the private folder of the app, with its date | Local file | Andrés Cáceres | One document with the seven days, always written and read whole. |
| Report draft *(Sprint 4)* | Hive, box `drafts` | Key-value | Fabio Higuera | One small value read when the screen opens, so a report is not lost if the driver leaves the view. |
| Recognition language *(Sprint 4)* | SharedPreferences | Preferences | Rodrigo García | One small value that Voice search needs as soon as it opens, so it listens in the language the driver chose last time. |
| Last level of the week planner *(Sprint 4)* | SharedPreferences | Preferences | Andrés Cáceres | One small value read when Plan your week opens. |
| Last problem type *(Sprint 4)* | SharedPreferences | Preferences | Fabio Higuera | The next report starts with the type the driver used last. |
| Queue of "I parked" and "I left" made without signal | SQLite, table `pending_actions` in `parkwise_local.db` | Relational database | Rodrigo García | The queue needs an id that keeps the order, a delete by id when an action is sent and a count for the banner. Those are simple SQL operations. |
| Copy of the reservation history | SQLite, table `reservation_history`, one copy per account | Relational database | Andrés Cáceres | The history is read sorted by date, with an index per account, and updated one row at a time. Reserve and Profile show it without signal. A driver never sees the copy of another account, and it is deleted when signing out. |
| Nearby lots with the time they were saved | SQLite, table `nearby_lots` | Relational database | Fabio Higuera | The list is read sorted by walking minutes and replaced when it is older than one day. |
| Redirects waiting for the answer of the driver | SQLite, table `lot_redirects` | Relational database | Fabio Higuera | A redirect is created when the driver taps Navigate and closed hours later with the answer. It needs to be found by lot and date, which is a query on a table. |
| Forecast for the arrival date | JSON file `forecast.json` in the private folder of the app, saved with its date | Local file | Andrés Cáceres | It is one document that is always written and read whole. It is replaced every time the server answers and read when there is no signal, and a copy from another date is never shown. |
| Arrival time and last level opened | SharedPreferences | Preferences | Andrés Cáceres | Two small values that must be ready when Home and the map open. |
| Last position of the parked car | JSON file `parked_vehicle.json` in the private folder of the app | Local file | Andrés Cáceres | One small document written whole when the car is saved and read by Find my car without signal. It is written to a temporary file first and then renamed, so a cut never leaves half a file. |
| Photos of lots, buildings, levels and reports | Folders of the image caches | Local files | Fabio Higuera, Rodrigo García, Andrés Cáceres | The images are files, so they are saved as files, with an index that knows when each one was used (section 9). |
| Register draft | Hive, box `drafts` | Key-value | Rodrigo García | One small value per form, read synchronously when the screen opens. |
| Saved copies of levels, spots and the other answers of the server | Hive, box `offline` (`OfflineStore`) | Key-value | Sprint 2 | The last answer of each request, with its time, used when the network fails. In Sprint 3 this box was called `cache`; it was renamed because it is local storage and not a cache (section 11). |
| Telemetry queue | Hive, box `telemetry` | Key-value | Sprint 2 | Events made without signal wait here and are sent when the signal returns. |
| Session token | `flutter_secure_storage` | Encrypted preferences (Android Keystore) | Sprint 2 | The JWT is a credential, so it goes to encrypted storage and never to Hive or SQLite. |

There is one SQLite database, `parkwise_local.db`, and all its versions are in `LocalDatabase`: version 1 has the history, version 2 the queue of actions, version 3 the nearby lots, version 4 the recent searches and version 5 the reports. A phone with an older version is upgraded without losing what it had saved.

## 7.2 iOS

| What | Where | Type | Owner | Why |
| :--- | :--- | :--- | :--- | :--- |
| Recent voice searches *(Sprint 4)* | SwiftData, model `RecentVoiceSearch` | Relational database (SQLite under SwiftData) | Nicolas Bobadilla | The last ten searches sorted by date. A repeated phrase only updates its date, and the oldest one is deleted when an eleventh one comes in. |
| Recognition language *(Sprint 4)* | UserDefaults, key `voiceSearch.language` | Preferences | Nicolas Bobadilla | One small value read when Voice search opens. |
| Photo of the destination building *(Sprint 4)* | Files in `Caches/BuildingImages` | Local files | Nicolas Bobadilla | The disk level of the image cache of the buildings, the same `LotImageCache` of the nearby lots. |
| Reports waiting to be sent *(Sprint 4)* | SwiftData, model `PendingReport`, managed by `PendingReportStore` | Relational database | Felipe Sales | Stores the client UUID, account, spot, problem type, state shown by the app, note, date, photo filename and delivery state. The report is saved before sending, so a connection failure or closing the app does not lose it. |
| Photos of reports waiting to be sent *(Sprint 4)* | Private files under `Application Support/PendingReports` | Local files | Felipe Sales | The compressed JPEG is written atomically to disk, and SwiftData keeps its filename. It must survive until the report is accepted or removed. |
| Report draft and last problem type *(Sprint 4)* | UserDefaults, managed by `ReportDraftStore` | Preferences | Felipe Sales | The selected spot, type and note are restored when the form opens again. The last successfully submitted problem type is used as the default for a new form. The photo is persisted as part of submission, not the draft. |
| Saved report history *(Sprint 4)* | JSON files in `Caches/ReportHistory`, managed by `ReportHistoryCache` | Local files | Felipe Sales | The most recent downloaded history is stored with its timestamp and separated by account. My reports can merge it with local reports without signal. The disk copy is separate from the in-memory ArrayMap and can be purged by the system. |
| Queue of "I parked" and "I left" made without signal | SwiftData, model `PendingAction` | Relational database (SQLite under SwiftData) | Julián Bohórquez | Same reasons as Android: order, delete by id and count. SwiftData is the Apple framework for this, so the app still has no external dependencies. |
| Copy of the reservation history | SwiftData, model `StoredReservation` | Relational database | Julián Bohórquez | Read sorted by date and joined with the pending actions to mark "Waiting to send". |
| Levels, spots, buildings, forecast, recommendation, nearby lots and availability of special spots | JSON files in `Caches/ParkwiseCache` (`ResponseCache`) | Local files | Nicolas Bobadilla | Each answer of the server is one document with its date. In Sprint 2 only levels and spots were saved; now every answer that a view needs without signal is saved. |
| Photos of the nearby lots | Files in `Caches/LotImages` | Local files | Julián Bohórquez | The second level of the image cache: if the photo is not in memory, it is read from disk before going to the network. |
| Register draft, selected building, arrival time and last filter used | UserDefaults | Preferences | Nicolas Bobadilla, Felipe Sales | Small values read when a screen opens. The password is never saved here. |
| Mark of the reservation flow in progress | UserDefaults | Preferences | Julián Bohórquez | It is written when Reserve opens and removed when it closes or the app goes to the background. If it is still there when the app opens, the previous session crashed (BQ11). |
| Session token | Keychain | Keychain | Sprint 2 | The JWT is a credential, so it never goes to UserDefaults. |
| Parked car and telemetry queue | UserDefaults | Preferences | Sprint 2 | Small values that must survive closing the app. |

```mermaid
flowchart LR
    subgraph Android["Android"]
        direction TB
        A1[("SQLite<br/>actions, history, lots,<br/>redirects, searches, reports")]
        A2[("Hive<br/>saved copies, drafts, events")]
        A3[("Files<br/>forecast, week, car, photos")]
        A4[("SharedPreferences<br/>arrival time, levels,<br/>language, problem type")]
        A5[("Secure storage<br/>JWT")]
    end
    subgraph IOS["iOS"]
        direction TB
        I1[("SwiftData<br/>actions, history, queued reports")]
        I2[("Files<br/>server copies, images,<br/>report history, queued report photos")]
        I3[("UserDefaults<br/>drafts, choices, events, last problem type")]
        I4[("Keychain<br/>JWT")]
    end
```

**Diagram Rationale**

- Lists that are queried go to a relational database, whole documents and photos go to files, small values go to preferences, and credentials go to encrypted storage.
- Everything in this section survives closing the app and is what the views show without signal. The caches of section 9 only live in memory or only save downloads.

---

# 8. Multi-threading and Concurrency

## 8.1 Android (Flutter)

| Strategy | Where | Owner | Why |
| :--- | :--- | :--- | :--- |
| Stream *(Sprint 4)* | Voice search. The speech recognizer sends the partial results and the errors as a `Stream<SpeechUpdate>` that the view model listens to | Rodrigo García | The words appear while the driver speaks, and the view reacts to each result instead of asking for it. |
| `Isolate.run` *(Sprint 4)* | Voice search interprets the phrase (level, zone, electric, accessible, VIP, free) in a background isolate, and Find a spot ranks the spots of the three levels in another one. While the driver speaks, the phrase is interpreted after a pause of 300 ms, not with every partial result (section 5) | Rodrigo García | The UI isolate only draws the words as they arrive. The pause keeps the chips up to date without starting an isolate for each word. |
| Future with handlers *(Sprint 4)* | Voice search saves the search with `then` and `catchError` | Rodrigo García | Saving the recent search is not part of the answer, so the screen does not wait for it, and if it fails the search still works. |
| `Future.wait` with one handler per level *(Sprint 4)* | Plan your week asks for the week of P1, P2 and P3 at the same time | Andrés Cáceres | The three requests are independent, and a level that fails does not cancel the other two. |
| `compute` *(Sprint 4)* | Plan your week builds the heat map and the best times in a background isolate | Andrés Cáceres | Seven days by fourteen hours by three levels is computed again with every change of level or arrival time. |
| Future with handlers *(Sprint 4)* | Plan your week saves the week file with `then` and `catchError` | Andrés Cáceres | Saving the file must not delay the heat map. |
| `Isolate.run` *(Sprint 4)* | Report a problem resizes and compresses the photo in a background isolate | Fabio Higuera | A photo of the camera has several megabytes. Compressing it in the UI isolate freezes the screen for a moment. |
| Future with handlers and one sending at a time *(Sprint 4)* | The queue of reports is sent with `then` and `catchError`, one report at a time, when the connection stream says the signal returned | Fabio Higuera | Two reports with photos sent together on a weak signal would both fail. |
| Retries after the signal returns *(after the Sprint 3 viva)* | Every view. When the signal returns it reloads, and while it still shows saved data it tries again after 1, 2, 4, 8 and 16 seconds | Rodrigo García | Wi-Fi says it is connected before internet really works, and the server can take some seconds to wake up (section 11). |
| `Isolate.run` | Find a spot. Filtering, searching, sorting the spots of the three levels and choosing the recommended spot run in a short-lived background isolate | Rodrigo García | The work runs again on every filter and every letter typed. In a background isolate the UI isolate only draws, and on a low-end phone it does not drop frames. The function is pure, so a test checks that it gives the same answer in any isolate. |
| `compute` for decoding JSON | Every answer of 4 KB or more, such as the spots of a level and the forecast, is decoded in a background isolate. Smaller answers are decoded directly | Andrés Cáceres | The map asks for its level every 5 seconds while it is open. Decoding those answers outside the UI isolate keeps the scroll of the grid smooth, and small answers do not pay the cost of starting an isolate. |
| Future with handlers | Reserve, best time to reserve (`leadTime().then(...).catchError(...)`) | Rodrigo García | The advice is optional, so the screen does not wait for it, and if it fails the previous advice stays. |
| `async` / `await` | Reserve, confirm and check-in. No campus spots, loading the lots and sending the redirects | Rodrigo García, Fabio Higuera | These steps depend on the answer of the previous one, so the code waits for it and handles each error case in order. |
| `Future.wait` | Find a spot and Home ask for the three levels at the same time, and in Home each level handles its own error, so a level that fails does not cancel the other two. Reserve loads the reservation, the history and the advice together | Rodrigo García, Andrés Cáceres | The requests do not depend on each other, so the screen waits for the slowest one instead of the sum. |
| Streams | Connectivity changes in every view. State of the queue, listened to by Reserve and Offline. GPS positions in Find my car. Refresh of the map as a periodic stream that pauses without signal | Rodrigo García, Fabio Higuera, Andrés Cáceres | The views react to changes instead of asking all the time. |
| One sending at a time | The queue keeps the `Future` of the sending in progress, and a second call gets the same one | Rodrigo García | The signal returning, the app opening and the screen loading can ask to send at the same moment. Without this rule an action could be sent twice. |
| Search generations and wait after typing | Find a spot ignores the answer of an old search when a newer one started, and waits 150 ms after the last letter | Rodrigo García | Answers from the isolate can arrive out of order. The list on screen always matches the last search. |
| `Timer.periodic` | Notify me in No campus spots, every 30 seconds, stopped without signal | Fabio Higuera | The campus is checked only while the driver wants it and while it can actually be reached. |

## 8.2 iOS (Swift)

| Strategy | Where | Owner | Why |
| :--- | :--- | :--- | :--- |
| `AsyncStream` *(Sprint 4)* | Voice search. The callbacks of `SFSpeechRecognizer` become an `AsyncStream<SpeechUpdate>` in `SpeechRecognizer`, and the view model reads it with `for await` inside a `Task` that is cancelled when the view closes | Nicolas Bobadilla | Same idea as the Stream of Android: the words appear while the driver speaks and the view reacts to each result. Cancelling the task stops the recognizer and frees the microphone. |
| `actor` *(Sprint 4)* | `PhraseInterpreter` reads the phrase (level, zone, spot, electric, accessible, VIP) outside the main actor and keeps the LRU of section 9 | Nicolas Bobadilla | The main actor only draws the words. The actor runs one interpretation at a time, so the LRU is never changed from two threads. |
| Task cancellation with `Task.sleep` *(Sprint 4)* | While the driver speaks, each partial result cancels the waiting task, and the phrase is interpreted 300 ms after the last one | Nicolas Bobadilla | No work for each word, and the chips still appear as soon as there is a pause (section 5). |
| `async let` *(Sprint 4)* | Voice search reads the recent searches and the destination building at the same time when it opens | Nicolas Bobadilla | They are independent, so the view waits for the slowest one instead of the sum. |
| `Task.detached` *(Sprint 4)* | `ReportPhotoCompressor` and `ReportFormViewModel` perform JPEG preparation, resizing and compression outside the main actor | Felipe Sales | Image processing is CPU-intensive. The UI can continue to show the compression state and handle interactions while the work runs asynchronously. |
| `actor` and `@ModelActor` *(Sprint 4)* | `ReportOutbox` coordinates one sending at a time, and `PendingReportStore` isolates SwiftData operations. `ReportHistoryCache` and `ReportPhotoCache` protect their cache state | Felipe Sales | Network changes and report submissions can trigger synchronization at the same time. The outbox guards its drain task, and the actors protect shared state and storage operations. |
| `async let` *(Sprint 4)* | `ReportSessionCoordinator` reads the local report queue and saved report history concurrently when My reports loads | Felipe Sales | These reads are independent. The history can be assembled without waiting for one local read before starting the other. |
| Combine and task cancellation *(Sprint 4)* | `ReportSessionCoordinator` reacts to `NetworkMonitor` and restarts synchronization on reconnection. `ReportFormViewModel` cancels outdated photo compression work | Felipe Sales | The queue reacts to connectivity without polling. A photo removed or replaced by the driver cannot overwrite the newer selection when an older task completes. |
| `async let` | Home asks for the recommendation and the forecast of the three levels at the same time | Nicolas Bobadilla | In Sprint 2 the forecast waited for the recommendation, because it only showed the recommended level. Now Home shows the three levels, so the two requests are independent and Home waits for the slowest one instead of the sum. |
| `withTaskGroup` | Prefetch of the three levels when Home loads with signal. Find spot asks for the three levels at the same time | Nicolas Bobadilla, Felipe Sales | In Sprint 2 Find spot asked for the levels in a loop, one after the other, which tripled the wait with a weak signal. |
| GCD, serial `DispatchQueue` | `ResponseCache` writes the files on its own background queue. `NWPathMonitor` reports the network on its own queue and the result is passed to the main actor | Nicolas Bobadilla, Felipe Sales | Writing to disk never blocks the main thread, and the writes of the same file never mix. |
| `actor` | `ReservationOutbox`, the queue of "I parked" and "I left" | Julián Bohórquez | The actor runs one call at a time, so two sendings cannot run together and an action cannot be sent twice. |
| Combine | The queue subscribes to the `isConnected` publisher of `NetworkMonitor` and sends when it changes to connected. Find spot waits 150 ms after the last letter typed with `debounce` | Julián Bohórquez, Felipe Sales | The app reacts to the network and to typing without polling. |
| `Task.detached` | Find spot filters and sorts the spots outside the main actor | Felipe Sales | The main actor only updates the list. Filtering and sorting do not use any view state, so they can run anywhere. |
| Task cancellation with `.task(id:)` | The refresh loop of the Parking map and Notify me in Campus full | Nicolas Bobadilla, Julián Bohórquez | The loop stops when the driver leaves the view, changes level or loses the signal, so nothing keeps running in the background. |
| Image decoding with `byPreparingForDisplay()` | Photos of the nearby lots | Julián Bohórquez | The image is decoded outside the main thread before it is shown, so the list does not stutter. |

---

# 9. Caching

## 9.1 Cache and local storage

In the Sprint 3 viva we were told that part of what we called cache was local storage. We agree, and in this sprint the two are separated:

- **Cache:** a copy kept to avoid repeating work or a download. It has a size limit and a time limit, it removes entries by itself, and if it is lost nothing breaks, the app just asks again. Our caches live in memory, except the image caches, which keep downloaded files.
- **Local storage:** what the app needs to work without signal and must survive closing the app. It is in section 7.

Each member has one cache in memory with a different structure, chosen for the kind of key it uses.

## 9.2 Android

**LRU cache for Find a spot and Voice search** (Rodrigo García, `lib/core/cache/lru_cache.dart`)

- Structure: a `LinkedHashMap` that keeps the keys in order of use. Reading an entry moves it to the end, so the first key is always the least recently used one, and it is the one removed when the cache is full. Reading and writing take constant time.
- Key: destination, filters and search words. Value: the spots and the result already ranked by the isolate, with the time they were received.
- `maxEntries = 8`: about the searches a driver makes before choosing a spot. With the words in the key there are many more possible keys than entries, so old searches are removed for real.
- `ttl = 30 s`: spots change in minutes. Within 30 seconds the same search is answered at once without asking for the three levels and without running the isolate again.
- A voice phrase is turned into filters and words, so saying the same thing again, or typing it, hits the same entry.
- Only answers from the server go into memory. A copy read from the phone without signal is never stored as fresh.

**SparseArray for the forecast and the week** (Andrés Cáceres, `lib/core/cache/sparse_array_cache.dart`)

- Structure: two arrays, one with the keys sorted as integers and one with the values. A key is found with a binary search, so there is no hashing. The keys stay sorted by date, so the oldest day is always the first one.
- Key: the day as an integer `yyyymmdd`. Value: the forecast of that day for the three levels.
- `maxEntries = 7`: one week. When an eighth day comes in, the first day of the array, the oldest one, is removed.
- `ttl = 10 min`: a new occupancy snapshot is saved every 15 minutes, so after 10 minutes the forecast is asked again and is never much older than the one in the server.
- Home uses it for the arrival date and Plan your week for each day of the week, so moving between days or coming back to the view does not ask the server again.

**ArrayMap for the history and the reports** (Fabio Higuera, `lib/core/cache/array_map_cache.dart`)

- Structure: an array of key hashes kept sorted and a parallel array of values. A key is found with a binary search on the hash, and keys with the same hash are checked one by one. For a few entries it uses less memory than a `HashMap`. When it is full, the entry saved longest ago is removed.
- History: key is the user id, value the reservation history. `maxEntries = 4` (the accounts that can sign in on one phone in a day) and `ttl = 60 s`. It is cleared when the driver reserves, checks in or leaves, so the history never shows an old state.
- Reports *(Sprint 4)*: a second ArrayMap where the key is the id the phone gives each report and the value the report with its state, with `maxEntries = 32` and `ttl = 60 s`. My reports reads the list from memory when the driver goes back and forth between the list and Report a problem, and a report sent in the meantime joins it without asking the server.

**Image caches** (`cached_network_image` with one `CacheManager` per kind of photo)

| Photos | Owner | `stalePeriod` | `maxNrOfCacheObjects` | Why |
| :--- | :--- | :--- | :--- | :--- |
| Nearby lots | Fabio Higuera | 30 days | 20 | The photos almost never change. There are two lots today, so 20 leaves room for new ones. |
| Destination buildings *(Sprint 4)* | Rodrigo García | 30 days | 10 | One photo per building, and the buildings do not change. |
| Levels *(Sprint 4)* | Andrés Cáceres | 30 days | 10 | One photo per level entrance. |
| Reports *(Sprint 4)* | Fabio Higuera | 14 days | 50 | A report is reviewed in a few days, and after that its photo is rarely opened. |

Each photo is decoded at the size it is shown (`memCacheWidth`), so a large file does not take a large amount of memory. When the limit is passed, the photos used least recently are deleted first.

## 9.3 iOS

**LRU of interpreted phrases** (Nicolas Bobadilla, `PhraseLRU`)

- Structure: a dictionary from each key to a node of a doubly linked list ordered by use. Reading moves the node to the front, and when the cache is full the last node, the least recently used one, is removed. Reading and writing take constant time. It is written by hand and lives inside the actor `PhraseInterpreter`, so only one thread touches it.
- Key: the language plus the phrase in lower case without accents. Value: the interpreted query (level, zone, spot and filters).
- `maxEntries = 32`: the ten recent searches and the partial phrases of the last attempts fit.
- No time limit: the same phrase always means the same thing, so an entry only leaves when it is the least recently used.
- Repeating a recent search, or saying the same thing again, does not interpret the phrase again.

**Photo of the destination** (Nicolas Bobadilla): a second `LotImageCache` only for buildings, in `Caches/BuildingImages`, with `countLimit = 10` and `totalCostLimit = 10 MB`. One photo per building, and the buildings do not change.

**ArrayMap for My reports** (Felipe Sales, `ReportArrayMap.swift`, `ReportHistoryCache`)

- Structure: a sorted array of key hashes and a parallel array of entries. Binary search locates the hash, and keys with the same hash are compared to handle collisions. The in-memory structure is separate from the SwiftData queue of unsent reports.
- Value: the account-specific report history snapshot with its last fetch time. The history cache is isolated by an actor.
- `maxEntries = 32` and `ttl = 60 s`: a fresh snapshot avoids another network request when the driver returns to My reports. Older snapshots can still be displayed as saved data without signal, but they are not treated as fresh server responses.
- A report accepted by the server is merged into the saved history. My reports combines the server history with queued local reports using their client UUIDs, avoiding duplicate entries.
- The cache is separated by account and cleared when the session ends. The persistent report queue is local storage, not a cache.

**Two-level cache for report photos** (Felipe Sales, `ReportPhotoCache.swift`)

- Memory and disk: the actor first checks cached photo data and then the files in `Caches/ReportPhotos` before requesting the JPEG from the authenticated report-photo endpoint.
- Time limit: 14 days. Entry limit: 50 photos. The limits match the period in which report photos are likely to be reviewed and the maximum server history length.
- When the connection is unavailable, already downloaded photos can be shown from the cache. The photos of reports waiting to be sent are stored separately in `Application Support/PendingReports`, because losing those files would lose information that has not reached the server.
- Photos are kept separate by account and cleared at sign-out.

**NSCache for the results of Find spot** (Felipe Sales)

- Key: destination plus the selected filter. Value: the sorted spots with the time they were received.
- `countLimit = 16`, for the same reason as Android: all the filter combinations of a destination fit.
- Entries older than 30 seconds are ignored and asked again.
- NSCache frees memory by itself when the system needs it, so the app never has to clean it by hand.

**Two-level image cache for the photos of the lots** (Julián Bohórquez, `LotImageCache`)

- Memory: `NSCache` with `countLimit = 20` and `totalCostLimit = 20 MB`. The cost of each photo is its size in bytes once decoded, so a few large photos cannot fill the memory.
- Disk: if the photo is not in memory it is read from `Caches/LotImages`, and only if it is not there it is downloaded. The system may clean the Caches folder, which is fine for photos that can be downloaded again.

**Saved answers and prefetch** (Nicolas Bobadilla)

- `ResponseCache` now saves every answer that a view needs without signal, each one with its date, and the three levels are downloaded when Home loads with signal.
- This is local storage (section 7.2); the cache in memory of this member is the LRU above.

---

# 10. List of Implemented Features

The occupancy of the spots is simulated by the backend. Reservations, check-ins, sessions, GPS positions, reports and telemetry are real. Both apps have the same views.

## 10.1 Sprint 2

Login and register with JWT, live map refreshed every 5 seconds, Find a spot with filters and the recommended spot, reservation with countdown and check-in, Find my car with GPS, campus full with nearby lots, occupancy forecast and recommended level, profile with history, and the telemetry of BQ1 to BQ6. The iOS app can also be used as a guest.

## 10.2 Sprint 3

| Member | Platform | Features |
| :--- | :--- | :--- |
| Rodrigo García | Android | BQ7 and its events. Dashboard with all the questions. Login and Register without signal with the register draft. Find a spot with the ranking in a background isolate and the LRU cache. Reserve with the queue of actions in SQLite and the optimistic update. |
| Andrés Cáceres | Android | BQ8 with `forecast_viewed` and the time of each event. Home and Forecast without signal from the saved file, with the recommended level computed on the phone. Prefetch of the three levels and the map paused without signal. New Forecast and Accessible and EV spots views. Reservation history in SQLite per account, the parked car in a file and the LRU of `LocalCache`. |
| Fabio Higuera | Android | BQ9 with the question "Did you park here?". No campus spots with the lots in SQLite, their photos with an image cache and Notify me paused without signal. Find my car, Offline and Profile working from the data saved on the phone. |
| Nicolas Bobadilla | iOS | BQ10 with the three levels card on Home. Login, Register, Home and Parking map without signal. Every answer saved on the phone with its date, prefetch of the levels and parallel loading on Home. |
| Julián Bohórquez | iOS | BQ11 with the response time and crashes of the reservation flow. Queue of actions in SwiftData behind an actor. Campus full with the photos of the lots, the question of BQ9 and Notify me. New Forecast view, and Find car without signal. Two-level image cache for the photos of the lots. |
| Felipe Sales | iOS | BQ12 with the availability of accessible and charging spots. Find spot with the levels loaded in parallel, filtering outside the main actor and NSCache. New Offline and Accessible and EV spots views, and Profile with the saved history. |

## 10.3 Sprint 4

| Member | Platform | Features |
| :--- | :--- | :--- |
| Rodrigo García | Android | Voice search view. Speech recognition as a stream, the phrase interpreted and the spots ranked in a background isolate. Recent searches in SQLite, recognition language in SharedPreferences, LRU shared with Find a spot and the photo of the destination with an image cache. Keyboard fallback without signal. BQ13 and the `voice_recognition` events for BQ16. Every view reloads by itself when the signal returns. |
| Andrés Cáceres | Android | Plan your week view with the heat map. The three levels with `Future.wait` and the heat map in a background isolate. Week saved in a file, last level in SharedPreferences, SparseArray per day and photos of the levels with an image cache. Saved week without signal. BQ14 and its events. |
| Fabio Higuera | Android | Report a problem and My reports views. Photo compressed in a background isolate. Queue of reports in SQLite with the photo in a file, draft in Hive and last type in SharedPreferences. ArrayMap of states and photos with an image cache. Reports sent by themselves when the signal returns. BQ15. |
| Nicolas Bobadilla | iOS | Voice search view. Speech recognition as an `AsyncStream`, the phrase interpreted in an actor with an LRU, recent searches in SwiftData, language in UserDefaults and the photo of the destination with the image cache. Recognition on the phone or keyboard fallback without signal. BQ16 in the backend with its card, and the `voice_recognition`, `spot_search` and `spot_selected` events of iOS. |
| Julián Bohórquez | iOS | Plan your week view with the weekly occupancy heat map and suggested arrival times. BQ17 in the backend with its dashboard card showing demand against capacity by level, weekday and hour. |
| Felipe Sales | iOS | Report a problem and My reports views, integrated with Parking map and Profile. Camera capture and JPEG compression outside the main actor, with an optimized thumbnail path and profiling instrumentation. Queue of reports in SwiftData and private photo files, report draft and last problem type in UserDefaults. Actor-based sequential synchronization, automatic sending on reconnection, account-specific report history, ArrayMap with TTL and a two-level report photo cache. BQ18 in the backend with the platform migration, API documentation, analytics and dashboard card, plus report and analytics tests. |
| Backend | Shared | `GET /predictions/week`. `POST /reports`, `GET /reports/mine` and the photo of each report. `imageUrl` in `/buildings` and `/levels`. SQL-based analytics for BQ13 to BQ18 and their cards in the dashboard. Tests for every new route and question. |

## 10.4 Views per member

| Member | Android | Member | iOS |
| :--- | :--- | :--- | :--- |
| Rodrigo García | Login, Register, Find a spot, Reserve, Voice search *(Sprint 4)* | Nicolas Bobadilla | Login, Register, Home, Parking map, Voice search *(Sprint 4)* |
| Andrés Cáceres | Home, Level map, Forecast, Accessible and EV spots, Plan your week *(Sprint 4)* | Julián Bohórquez | Reserve spot, Campus full, Forecast, Find car, Plan your week *(Sprint 4)* |
| Fabio Higuera | No campus spots, Find my car, Offline, Profile, Report a problem and My reports *(Sprint 4)* | Felipe Sales | Find spot, Offline, Accessible and EV spots, Profile, Report a problem and My reports *(Sprint 4)* |

---

# 11. Changes after the Sprint 3 Viva

**Android** (pull request [#48 of Moviles-Dart](https://github.com/Rodri45/Moviles-Dart/pull/48))

- **The views reload by themselves when the signal returns.** In the viva, after turning airplane mode off, the message stayed until the driver pulled to refresh. There were two causes. The circuit breaker was still open from the failures without signal, so the first requests were not even sent. And Wi-Fi says it is connected a moment before internet really works, and the server on Render can take some seconds to wake up. Now the circuit breaker is reset when the connection returns, and each view reloads at once and, while it still shows saved data, tries again after 1, 2, 4, 8 and 16 seconds. The driver does not have to do anything.
- **Cache and local storage are separated.** The Hive box that kept the last answers was called `cache`, but it is local storage: it survives closing the app and is what the views show without signal. It is now `OfflineStore` with the box `offline`, and each answer says whether it came from the server or from the phone. The old box is deleted the first time the new version opens.
- **One real cache in memory per member**, each with a size limit, a time limit and its own structure: LRU (Rodrigo), SparseArray (Andrés) and ArrayMap (Fabio), with tests for each one (section 9).
- **The LRU of Find a spot was redesigned.** In Sprint 3 the key was only the destination and the filters, so with 16 entries every combination fit and nothing was ever removed, which made it look like storage. Now the search words are part of the key, the cache has 8 entries, and it keeps the result already ranked, so a repeated search does not run the isolate again.
- **Retry connection now answers without signal.** The TA of Sprint 3 found that Retry connection in the Offline view could be tapped without signal and showed nothing. Now the button shows a progress indicator while it tries, a message says that the saved data stays and updates by itself when there is still no signal, and the time of the last try is shown below the button (pull request [#81](https://github.com/Rodri45/Moviles-Dart/pull/81)).

**iOS**

- **Cache and local storage are separated** (Nicolas Bobadilla). In the viva, the "Saved answers" of Sprint 3 (`ResponseCache`) were presented as a cache, but they are JSON files on disk that survive closing the app: that is local storage, and section 7.2 now lists it there. The cache in memory of this member is now the LRU of interpreted phrases of Voice search, written by hand with a size limit and explained in section 9.3.
- **Report cache and persistent queue are separate** (Felipe Sales). The ArrayMap of My reports has a size limit and a 60-second TTL to avoid repeated requests. The history saved on disk is used when the server cannot be reached, and unsent reports and their photos are stored separately in SwiftData and private files. Reconnection triggers the outbox automatically, with the same client UUID on retries.


---

# 12. Real Devices

| Member | Phone | OS version |
| :--- | :--- | :--- |
| Rodrigo García | Samsung Galaxy S24 Ultra (SM-S928B) | Android 17 (API 37) |
| Andrés Cáceres | Motorola Edge 50 fusion | Android 16  |
| Fabio Higuera | Poco X6 Pro | Android 15 |
| Nicolas Bobadilla | Iphone 18 Pro Max | iOS 27.2 |

The Android app is shared with the TAs through Firebase App Distribution with the invitation `isis3510-35-android-Sprint4`.

---

# 13. Ethics Video

### [CLICK HERE TO GO TO THE ETHICS VIDEO FOR THE SPRINT #4](https://uniandes-my.sharepoint.com/:v:/g/personal/l_sales_uniandes_edu_co/IQAHxJRiVYEDQrFZRZgM5oDJAcBw41lwDoFEzynozj21JfA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Z6mVa5)
