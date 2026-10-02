# Business Questions

The six Business Questions (BQs) we implemented in this sprint come from the list we submitted in Sprint 1, and each team member implemented one of them. We use the types from the course book: Type 1 (App's telemetry), Type 2 (Direct UX improvement), Type 3 (Features analysis), Type 4 (Benefits from data) and Type * (Mixed).

ParkWise is not connected to the university's parking gates or to any external parking lot. The occupancy of the spots is simulated by our backend (see Architectural Design). Every BQ is answered with data that our own system records: the telemetry sent by the apps, the reservations and check-ins made by users, and the occupancy snapshots saved by the simulator.

### Implemented Business Questions and Ownership

#### 1. Map Load Performance and Failure Rate
* Implemented by: Andrés Cáceres (Android)
* Type: Type 1 (App's telemetry)
* Question: What is the loading time of the interactive floor map and the rate of failed loads, broken down by device model, OS version and parking level (P1, P2, P3)?
* Data source: every time a level is opened, the app measures the time from the tap until the spots are drawn and sends a `map_loaded` event (`levelCode`, `durationMs`, `success`, `errorType`, `deviceModel`, `osVersion`, `platform`) to `POST /api/v1/telemetry`. `GET /api/v1/analytics/summary` groups the events by device model, OS version and level, and returns the number of loads, the average and the 90th percentile of the load time, and the failure rate. The occupancy shown on the map is simulated, but the load times and the network failures are real.
* Rationale: P2 and P3 are underground and have weak or no signal, which is exactly where a map that depends on the network fails. The breakdown shows which levels and devices need a faster response or a local copy of the level, and we use it to tune the cache and the timeout of the network client.

#### 2. Walking Time per Spot
* Implemented by: Nicolas Bobadilla (iOS)
* Type: Type 2 (Direct UX improvement)
* Question: What is the walking time from each available spot, or from the driver's current position, to the parked car or the destination entrance?
* Data source: Phone GPS (CoreLocation) combined with the parked car coordinates saved on the device and the `walkMinutes` value that Moviles-Backend returns for each spot. Every time a walking time is shown, the app sends a `walking_time_viewed` event (`spotCode`, `levelCode`, `minutes`) to `POST /api/v1/telemetry`. The event is aggregated in `GET /api/v1/analytics/summary`.
* Rationale: Drivers pick a spot by how far they will have to walk to class. Showing minutes instead of meters answers that directly, and the telemetry tells us how often drivers rely on it and which levels produce the longest walks.

#### 3. Filter Usage Distribution
* Implemented by: Felipe Sales (iOS)
* Type: Type 3 (Features analysis)
* Question: How many times per month does an active user apply each filter (Available, VIP, Electric, Accessible), and what percentage of users has never used one of them?
* Data source: the Find Spot view sends a `filter_applied` event (`filter`) every time a filter is selected, and both apps send an `app_opened` event when they start with a session. The user is taken from the JWT. An active user is a user with at least one `app_opened` event in the current month (Bogotá time). The summary returns, for each filter, its uses, its uses per active user and the percentage of active users who never applied it.
* Rationale: every filter takes space on a small screen and code that has to be maintained. If a filter stays under one use per active user per month, we will merge it with another one or remove it in the next sprint.

#### 4. Unmet Demand by Time Slot and Zone
* Implemented by: Julián Bohórquez (iOS)
* Type: Type 4 (Benefits from data)
* Question: What is the volume of availability queries in which no campus spot was available, segmented by time slot and by the user's origin zone?
* Data source: when a signed-in user asks for the state of the levels (`GET /api/v1/levels`), the app sends an approximate zone: the GPS position rounded to two decimals (a cell of about 1 km), computed on the phone, so the exact position never leaves the device. When every level is full, the backend stores an unmet-demand record with the 15-minute slot, the weekday and the zone. Each user is counted at most once per slot, so the automatic refresh of the map does not inflate the number. The summary returns the count per weekday, slot and zone, without user ids.
* Rationale: no parking operator around the university knows how many drivers are turned away and where they come from. This number can support adding capacity on campus, transport incentives or preferential rates with nearby lots. It is only shared in aggregated form, never per user, and sharing it with a third party would require explicit consent in the terms and conditions.
* Change from Sprint 1: this BQ replaces Off-Campus Redirect Value, which is also on our Sprint 1 list. That question needs to know whether a redirected driver actually parked in a nearby lot, and ParkWise is not connected to any lot. Unmet demand only needs data that our backend already records.

#### 5. Reservation Policy Optimization
* Implemented by: Fabio Higuera (Android)
* Type: Type * (Mixed: Types 3 and 4)
* Question: Given predicted occupancy and the historical no-show rate per level and time slot, what reservation-window length and how many held spots per level maximize fulfilled reservations without turning away drivers who arrive on time?
* Data source: the reservations stored by the backend in the last 28 days (created, checked in, expired), including the reservations of simulated drivers, which are marked with `source = sim` so they can be separated from real ones, plus the occupancy snapshots. For each level and 15-minute slot the summary computes the no-show rate (expired / created), the 90th percentile of the time between creating a reservation and checking in, a recommended window (that percentile rounded to 5 minutes and kept between 10 and 30) and the number of spots to hold (reservations created per day times one minus the no-show rate, capped by the average number of free spots in that slot). Each value is reported for real users, for simulated drivers and in total.
* Rationale: it is mixed because the policy per level is a decision for whoever runs the parking lot (Type 4), and a high no-show rate tells us that the reservation feature itself has to be redesigned (Type 3). It balances guaranteed spots against spots that stay empty because the driver never arrived.
* Change from Sprint 1: this BQ replaces Reported Versus Verified Occupancy, which is also on our Sprint 1 list. We have no gate counts to compare with, and with simulated occupancy the reported and the verified values would come from the same backend, so the deviation would always be zero. We also removed "overstay" from the original wording, because without gates there is no reliable exit time to compare against, "this segment" is now the level and the time slot, and the answer is reported in the analytics summary instead of on a screen of the app.

#### 6. Personal Reservation Lead Time
* Implemented by: Rodrigo García (Android)
* Type: Type 2 (Direct UX improvement)
* Question: How far in advance should this specific user reserve for the reservation to still be valid on arrival, based on their own history of travel times?
* Data source: the user's own reservations. The travel time of a reservation is the time between creating it and checking in ("I parked"). Expired reservations count as late arrivals (hold time plus 5 minutes) and cancelled ones are ignored. `GET /api/v1/recommendations/lead-time` takes the 80th percentile of these times and compares it with the hold time. With fewer than three reservations it returns a default message.
* Rationale: a reservation is held for 15 minutes. If a driver usually needs 24 minutes from reserving to parking, the app suggests reserving about 9 minutes after leaving, so the spot is not lost on the way and is not held longer than needed. The suggestion is shown on the reservation screen of the Android app.

---

# Analytics Pipeline

Both apps and the backend produce the raw data. The apps send telemetry events, and the backend records reservations, check-ins, unmet-demand queries and the occupancy snapshots of the simulator while it serves the apps. Everything is stored in one PostgreSQL database, and each BQ is computed with a SQL query when its endpoint is called. The answers to the Type 2 questions go back to the driver inside the app, and the other answers are returned by the analytics summary for the team and the university.

```mermaid
flowchart LR
    subgraph Devices["1. Collection on the device"]
        IOS["iOS app<br/>TelemetryService<br/>offline queue in UserDefaults"]
        DROID["Android app<br/>TelemetryClient<br/>offline queue in Hive"]
    end

    subgraph Backend["Moviles-Backend (Node.js and Express)"]
        subgraph Ingestion["2. Ingestion"]
            TEL["POST /api/v1/telemetry"]
            OPS["Levels and reservations endpoints"]
            SIM["Occupancy simulator"]
        end
        STORE[("3. PostgreSQL on Neon<br/>events, reservations, unmet demand,<br/>occupancy snapshots, spot catalog")]
        subgraph Processing["4. Aggregation per BQ (SQL)"]
            AGG1["BQ1 load time and failures"]
            AGG3["BQ3 filter usage"]
            AGG4["BQ4 unmet demand"]
            AGG5["BQ5 reservation policy"]
            AGG2["BQ2 walking minutes"]
            AGG6["BQ6 personal lead time"]
        end
        SUM["GET /api/v1/analytics/summary"]
        UX["GET /api/v1/levels/:code/spots<br/>GET /api/v1/recommendations/lead-time"]
    end

    subgraph Consumption["5. Consumption"]
        TEAM["Team and university<br/>Types 1, 3, 4 and Mixed"]
        USER["Driver in the app<br/>Type 2"]
    end

    IOS --> TEL
    DROID --> TEL
    IOS --> OPS
    DROID --> OPS
    TEL --> STORE
    OPS --> STORE
    SIM --> STORE
    STORE --> AGG1 & AGG3 & AGG4 & AGG5
    STORE --> AGG2 & AGG6
    AGG1 & AGG3 & AGG4 & AGG5 --> SUM
    AGG2 & AGG6 --> UX
    SUM --> TEAM
    UX --> USER
```

## Pipeline Stages and Rationale

- Collection on the device: both apps keep the events in a local queue of at most 200 events and send them when there is a connection. The iOS app keeps the queue in UserDefaults and the Android app in a Hive box. Levels P2 and P3 have no signal, so without the queue the events produced underground would be lost, and sending them never blocks the interface.

- Ingestion: three entry points write to the same database. `POST /api/v1/telemetry` validates the event name and its properties (snake_case names, at most 20 properties) and stores the server time and the user taken from the JWT when there is one. The levels and reservations endpoints record reservations, check-ins, expirations and unmet-demand queries while they serve the apps, so these BQs need no extra events from the phone. The simulator writes one occupancy snapshot per level every 15 minutes and the reservations of simulated drivers. Every record created by the simulator is marked with `source = sim`, so simulated data can always be separated from real use.

- Storage: a single PostgreSQL database hosted on Neon holds the data of both platforms. With our data volume a separate analytics database would only add infrastructure.

- Aggregation: each BQ is a SQL query (one file per BQ in the backend) that runs when its endpoint is called. We do not use batch jobs or message queues because the volume is small. If it grows, the same queries can run on a schedule and store their results.

- Consumption and privacy: the Type 2 answers (BQ2 and BQ6) reach the driver inside the app. The summary requires a session and only returns aggregated values: user ids never leave the backend, and the zone of BQ4 is rounded on the phone before it is sent.

Pipeline mapping per business question

| BQ | Raw data | Entry point | Aggregation | Where the answer is shown |
| :--- | :--- | :--- | :--- | :--- |
| BQ1, Type 1 | `map_loaded` events | `POST /telemetry` | Loads, average and 90th percentile of the load time, failure rate, by device, OS and level | Analytics summary |
| BQ2, Type 2 | Position of each spot and of each building entrance, destination chosen by the user | Spot catalog | Walking minutes per spot (1.3 m/s plus 1 minute per underground level) | Minutes on every spot of the map |
| BQ3, Type 3 | `filter_applied` and `app_opened` events | `POST /telemetry` | Uses per filter, uses per active user and percentage of users who never used each filter | Analytics summary |
| BQ4, Type 4 | Levels queries answered with every level full, with slot and zone | `GET /levels` | Count per weekday, slot and zone | Analytics summary |
| BQ5, Mixed | Reservations of users and simulated drivers, occupancy snapshots | Reservations endpoints and simulator | No-show rate, 90th percentile of the check-in time, recommended window and held spots | Analytics summary |
| BQ6, Type 2 | The user's own reservations | Reservations endpoints | 80th percentile of the travel time compared with the hold time | Reservation screen (Android) |

# Architectural Design

## 1. Overall System Architecture

ParkWise follows a client-server architecture. We have two native clients, the Android app built with Flutter and the iOS app built with SwiftUI. Both follow the MVVM pattern and talk to the same REST backend, Moviles-Backend (Node.js, Express and TypeScript), over HTTP with JSON. The backend is organized in layers: the routes receive the requests and check the JWT, the services hold the business rules, and a PostgreSQL database hosted on Neon keeps users, spots, reservations, events and occupancy snapshots. The backend is a single service, configured to run on Render and also able to run locally. Every instance uses the same database, so both apps always see the same data.

How the parking data is simulated: ParkWise is not connected to the university's gates or to any parking lot. The backend includes an occupancy simulator that fills and frees the spots of drivers who do not use the app, following an hourly profile for each level and weekday. Everything a ParkWise user does is real: when a user reserves a spot it becomes reserved for every other user on both platforms, the check-in ("I parked") makes it occupied, and leaving or letting the reservation expire frees it again. The simulator never changes a spot that belongs to a user. The rest of the backend reads occupancy through an `OccupancySource` interface, so replacing the simulator with real gate data would only change that component.

```mermaid
flowchart LR
    subgraph Android["Android app (Flutter), MVVM"]
        direction TB
        AV["Screens (widgets)"] --> AVM["ViewModels (ChangeNotifier)"] --> AR["Ports and adapters<br/>(repositories and device services)"]
        AR <--> AL[("Hive and secure storage")]
    end

    subgraph IOSApp["iOS app (SwiftUI), MVVM"]
        direction TB
        IV["Views (SwiftUI)"] --> IVM["ViewModels (ObservableObject)"] --> IS["Services"]
        IS <--> IL[("Keychain and UserDefaults")]
    end

    subgraph Backend["Moviles-Backend (Node.js and Express)"]
        direction TB
        R["Routes and JWT middleware<br/>/auth, /levels, /reservations, /predictions,<br/>/recommendations, /telemetry, /analytics, /sim"]
        S["Services<br/>auth, catalog, reservations, predictions, analytics"]
        OS["OccupancySource interface"]
        SIMU["Occupancy simulator"]
        DB[("PostgreSQL on Neon<br/>users, spots, reservations, events, snapshots")]
        R --> S
        S --> DB
        S --> OS
        SIMU -. implements .-> OS
        SIMU --> DB
    end

    Android -->|HTTP and JSON| Backend
    IOSApp -->|HTTP and JSON| Backend
```

### Component Responsibilities

- Views and screens: draw the state they receive and forward the user's actions. They contain no networking, storage or GPS code.

- ViewModels: hold the state of a screen (spots, countdown, loading, errors), publish its changes and call the repositories or services.

- Repositories and services in the apps: talk to the backend, keep local copies for offline use, and wrap the device capabilities (GPS, secure storage, network status).

- Backend routes: validate the input with zod, check the JWT, apply rate limits and translate errors into HTTP codes (400, 401, 404, 409, 413, 429).

- Backend services: authentication, catalog of levels and spots, reservations and their expiration, occupancy prediction, and one aggregation per BQ.

- Occupancy simulator: simulates the cars of non-users and the reservations of simulated drivers, and saves the occupancy snapshots.

- PostgreSQL on Neon: keeps the data of both platforms in one place. The backend keeps no state in local files, so restarting or redeploying it loses nothing. The schema is created by versioned SQL migrations that run when the server starts.

### Backend API

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| GET | `/health` | Checks that the server and the database respond |
| POST | `/api/v1/auth/register`, `/api/v1/auth/login` | Create an account and sign in. Both return a JWT valid for 7 days |
| GET | `/api/v1/auth/me` | Validates the token and returns the signed-in user |
| GET | `/api/v1/buildings` | Destination buildings used for the walking time |
| GET | `/api/v1/levels?zone=` | Free, reserved and occupied spots per level, and `campusFull` |
| GET | `/api/v1/levels/:code/spots?destination=` | Spots of a level with status, type, `mine` and `walkMinutes`, with optional filters `available`, `accessible`, `ev` and `vip` |
| POST | `/api/v1/reservations` | Reserves a spot: 201, or 409 if the spot is not free or the user already has an active reservation |
| POST | `/api/v1/reservations/:id/check-in` | "I parked": the spot becomes occupied |
| POST | `/api/v1/reservations/:id/release` | Cancel before arriving, or "I left": the spot becomes free |
| GET | `/api/v1/reservations/active`, `/api/v1/reservations/me` | Current reservation and reservation history of the signed-in user |
| GET | `/api/v1/vehicle` | Spot where the user's car is parked |
| GET | `/api/v1/nearby-lots` | Static list of lots near campus (name, address, rate and walking minutes), shown when the campus is full |
| GET | `/api/v1/predictions?level=&date=` | Predicted occupancy per 15-minute slot, from the snapshots of the same weekday in the last four weeks |
| GET | `/api/v1/recommendations/level?arrivalAt=` | Level with the lowest predicted occupancy for the arrival time |
| GET | `/api/v1/recommendations/lead-time` | Answer of BQ6 for the signed-in user |
| POST | `/api/v1/telemetry` | Receives an app event. The user is recorded when a token is sent |
| GET | `/api/v1/analytics/summary` | Answers of BQ1, BQ3, BQ4 and BQ5, and the usage of BQ2 |
| POST | `/api/v1/sim/scenario`, `/api/v1/sim/reset` | Only for demos, protected with a key: force the occupancy of a level or of the whole campus, and go back to the normal profile |

### Architecture Rationale

- MVVM in both apps: the views can change without touching the logic, the logic can be tested without a screen, and both platforms share the same structure, so a feature built in one app maps directly to the other. SwiftUI and Flutter already provide observable state (`ObservableObject` and `ChangeNotifier`).

- One shared backend: accounts, reservations and occupancy are the same for iOS and Android users, so a spot reserved on an iPhone appears reserved on an Android phone. It is also the single place where the analytics data is collected.

- Layered backend: rules such as "a spot has only one owner" live in one service, not in the routes or in each app.

- Stateless backend with a managed database: all the data lives in PostgreSQL, so the service can restart or be redeployed without losing anything, and the database itself enforces the rules that protect a spot (conditional updates and unique indexes).

- Simulator behind an interface: it lets us build and demonstrate every feature without real gates, while being clear about which data is simulated. Moving to real data would not touch the apps.

- Polling instead of push: while the map is open, the apps ask for the state of the level every 5 seconds. This is simpler than keeping a socket open, and parking changes in minutes, not milliseconds. The cost is a delay of up to 5 seconds and some extra requests, which the cache and the timeouts of the clients absorb.

## 2. Component Interaction and Communication

The components communicate synchronously over HTTP with JSON. When there is no connection (levels P2 and P3), each app falls back to the last copy it saved on the device and keeps its telemetry in a local queue until the network returns.

### A. Android App Architecture (Flutter, MVVM with ports and adapters)

The Flutter app keeps the hexagonal structure we started with: `domain/entities` and `domain/ports` define what the app needs, `infrastructure` has the adapters that implement those ports, and `presentation` has one screen and one ViewModel per feature. All the dependencies are created in one place (`app/dependencies.dart`) and given to the screens with `provider`.

```mermaid
flowchart TD
    subgraph Presentation["Presentation (screens and ViewModels)"]
        Screens["Login, Register, Profile, Home, Level map,<br/>Find a spot, Find my car, Reserve, No spots, Offline"]
        VMs["One ViewModel per screen (ChangeNotifier)"]
    end

    subgraph Domain["Domain"]
        Ports["Ports: AuthRepository, ParkingRepository,<br/>ReservationRepository, VehicleLocator, ConnectivityPort"]
        Entities["Entities: ParkingLevel, ParkingSpot, Reservation,<br/>Building, ParkedVehicle, AppUser"]
    end

    subgraph Infrastructure["Infrastructure (adapters)"]
        Http["HTTP repositories"]
        Api["ApiClient with CircuitBreaker"]
        Geo["GPS adapter over geolocator"]
        Net["Network adapter over connectivity_plus"]
        Tel["TelemetryClient"]
        Session["SessionStore"]
    end

    subgraph Device["Device"]
        Hive[("Hive: level cache, parked car, event queue")]
        Secure[("flutter_secure_storage: JWT")]
        GPS["GPS sensor"]
    end

    Backend["Moviles-Backend (REST and JWT)"]

    Screens --> VMs
    VMs --> Ports
    Ports --> Entities
    Http -. implements .-> Ports
    Geo -. implements .-> Ports
    Net -. implements .-> Ports
    Http --> Api
    Http <--> Hive
    Tel --> Api
    Tel <--> Hive
    Session <--> Secure
    Api --> Session
    Geo --> GPS
    Api -->|HTTP and JSON| Backend
```

Diagram rationale

- MVVM: the screens only draw the state of their ViewModel and call its methods. The ViewModels extend `ChangeNotifier` and call `notifyListeners()`, so a widget rebuilds only when its state changes, and no screen contains HTTP, Hive or GPS code.
- Ports and adapters: the ViewModels depend on the ports, not on the packages. The HTTP repositories, the GPS adapter and the network adapter implement them, and the mock implementations we used for the visual prototype still implement the same ports, so we use them in the unit tests.
- Repository: `ParkingRepository` decides whether the data comes from the backend or from the Hive cache, so the same ViewModel works online and offline.
- A single `ApiClient` with a circuit breaker handles every request, so timeouts, failures and expired sessions (401) are treated the same way in every feature.
- The JWT is kept in `flutter_secure_storage`, never in Hive.

### B. Android Live Occupancy and Offline Fallback Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant View as LevelMapScreen
    participant VM as LevelMapViewModel
    participant Repo as ParkingRepository
    participant CB as ApiClient with CircuitBreaker
    participant Cache as Hive cache
    participant API as Moviles-Backend

    Driver->>View: Opens level P2
    View->>VM: loadLevel("P2")
    VM->>Repo: getSpots("P2", destination)
    Repo->>CB: GET /api/v1/levels/P2/spots
    alt Circuit closed and the backend answers
        CB->>API: HTTP request (4 s timeout)
        API-->>CB: 200 spots with status and walkMinutes
        CB-->>Repo: spots
        Repo->>Cache: save copy with timestamp
        Repo-->>VM: live spots
        VM-->>View: notifyListeners(), grid in color
    else Circuit closed and the request fails
        CB->>API: HTTP request (4 s timeout)
        API--xCB: no answer (no signal underground)
        CB->>CB: count failure (opens after 3 in a row)
        CB-->>Repo: network error
        Repo->>Cache: read last copy of P2
        Cache-->>Repo: spots and timestamp
        Repo-->>VM: cached spots, offline
        VM-->>View: offline banner with the time of the copy
    else Circuit open
        CB-->>Repo: fail fast, no request sent
        Repo->>Cache: read last copy of P2
        Cache-->>Repo: spots and timestamp
        Repo-->>VM: cached spots, offline
        VM-->>View: offline banner with the time of the copy
    end
```

Diagram rationale

- Every request has a 4 second timeout, so underground the app fails fast instead of waiting for the system default.
- The circuit breaker has three states. Closed: requests pass normally. Open: after three network failures in a row, no request is sent for 30 seconds and the call fails at once, so the repository serves the cache immediately. Half-open: after those 30 seconds one request is let through. If it works the breaker closes, and if it fails it opens again. HTTP errors like 409 do not count as network failures.
- The cache is a copy of the last real answer with its timestamp, and the banner shows that time, so the driver knows how old the information is. When the network comes back, the data is reloaded automatically.
- The map is refreshed every 5 seconds only while its tab is visible, no other screen is on top and the app is in the foreground.

### C. iOS App Architecture (SwiftUI · MVVM + Services)

Repository: https://github.com/nbobadillah/Parkwise

```mermaid
flowchart TD
    subgraph Views["View Layer (SwiftUI)"]
        LoginView["LoginView / RegisterView"]
        ProfileView["ProfileView"]
        FeatureViews["Home · Map · FindSpot · FindCar · Reserve"]
    end

    subgraph ViewModels["ViewModel Layer (ObservableObject)"]
        AuthVM["AuthViewModel"]
    end

    subgraph Services["Service Layer"]
        AuthService["BackendAuthService (AuthServicing)"]
        APIClient["APIClient (URLSession)"]
        SessionStore["KeychainSessionStore"]
        LocationService["LocationService (CoreLocation)"]
        ParkedCarStore["ParkedCarStore"]
    end

    subgraph Device["Device"]
        Keychain[("Keychain - JWT")]
        Defaults[("UserDefaults - user & parked car")]
        GPS["GPS sensor"]
    end

    Backend["Moviles-Backend (Node.js / Express REST + JWT)"]

    LoginView --> AuthVM
    ProfileView --> AuthVM
    AuthVM --> AuthService
    AuthService --> APIClient
    AuthService --> SessionStore
    SessionStore --> Keychain
    SessionStore --> Defaults
    APIClient -->|HTTPS / JSON| Backend
    FeatureViews --> LocationService
    FeatureViews --> ParkedCarStore
    LocationService --> GPS
    ParkedCarStore --> Defaults
```

**Diagram Rationale**

- MVVM: SwiftUI views only render state and forward user actions. `AuthViewModel` holds the form state, validates it and publishes `user`, `isLoading` and `errorMessage`, so the views have no networking or storage code.
- Service layer behind protocols: `AuthViewModel` depends on the `AuthServicing` protocol, not on a concrete class. We replaced Firebase with our own backend without touching the views or the ViewModel, and a mock service can be injected for tests.
- One shared backend: the iOS app and the Android (Flutter) app use the same `Moviles-Backend` REST API, so accounts and data are shared between platforms.
- Sensitive data stays on the device in secure storage: the JWT goes to the Keychain, never to UserDefaults.

### D. iOS Login & Session Restore Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant App as SmartParkingApp
    participant VM as AuthViewModel
    participant S as BackendAuthService
    participant K as Keychain
    participant API as Moviles-Backend

    App->>VM: restoreSession() on launch
    VM->>S: restoreSession()
    S->>K: read saved JWT + user
    alt Token found
        S->>API: GET /api/v1/auth/me (Bearer JWT)
        alt 200 OK
            API-->>S: { id, email, name }
            S-->>VM: AppUser → Home
        else 401 Invalid token
            S->>K: clear session
            S-->>VM: nil → LoginView
        else No connection (underground)
            S-->>VM: cached AppUser → Home (offline)
        end
    else No token
        S-->>VM: nil → LoginView
    end

    Driver->>VM: Sign in (email, password)
    VM->>S: signIn()
    S->>API: POST /api/v1/auth/login
    API-->>S: { token, user }
    S->>K: save JWT + user
    S-->>VM: AppUser → Home
```

**Diagram Rationale**

- Session restore validates the token against the server (`/auth/me`), so an expired or invalid JWT logs the user out instead of failing later on every request.
- Offline tolerance: if there is no connection when the app opens (levels P2/P3 have no signal), the app keeps the cached user instead of sending the driver back to the login screen.
- Errors are mapped once in the service (401 → wrong credentials, 409 → email already registered, network → no connection), so the views only show a message.

### E. iOS Parking, Reservation and Offline Services

```mermaid
flowchart TD
    subgraph Views["View layer (SwiftUI)"]
        V1["HomeView and ParkingMapView"]
        V2["ReserveSpotView and CampusFullView"]
        V3["FindSpotView and FindCarView"]
    end

    subgraph ViewModels["ViewModel layer (ObservableObject)"]
        PVM["ParkingMapViewModel"]
        RVM["ReservationViewModel"]
        FVM["FindSpotViewModel with SpotFilter strategies"]
    end

    subgraph Services["Service layer"]
        PS["BackendParkingService (ParkingServicing)"]
        RS["BackendReservationService (ReservationServicing)"]
        NM["Network monitor (NWPathMonitor)"]
        LS["LocationService and ParkedCarStore"]
        TS["TelemetryService"]
        API["APIClient"]
    end

    Cache[("Caches folder: last levels and spots")]
    Backend["Moviles-Backend (REST and JWT)"]

    V1 --> PVM
    V2 --> RVM
    V3 --> FVM
    PVM --> PS
    FVM --> PS
    RVM --> RS
    PVM --> NM
    FVM --> LS
    RVM --> LS
    PS <--> Cache
    PS --> API
    RS --> API
    TS --> API
    API -->|HTTP and JSON| Backend
```

Diagram rationale

- The parking and reservation features follow the same MVVM and service structure as the authentication shown in section C. Each service sits behind a protocol, so the ViewModels can be tested with mock services.
- `ReservationViewModel` publishes the status, the spot and the remaining time. The countdown is calculated from the `expiresAt` value sent by the server, so it stays correct if the app is closed.
- `BackendParkingService` saves the last levels and spots in the Caches folder. When the network monitor reports that there is no connection, the views show that copy with its time instead of an error.
- The Find Spot filters are strategies (`SpotFilter`), so a filter can be added or removed without changing the search code.

### F. Spot Reservation Flow Sequence (both apps)

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant App as App (Android or iOS)
    participant VM as Reservation ViewModel
    participant API as Moviles-Backend
    participant Res as Reservation service
    participant DB as PostgreSQL
    participant Other as Other users' apps

    Driver->>App: Selects spot P1-B-01 and taps "Reserve"
    App->>VM: reserve("P1-B-01")
    VM->>API: POST /api/v1/reservations {spotId: "P1-B-01"} (Bearer JWT)
    API->>Res: create(userId, "P1-B-01")
    Res->>DB: BEGIN
    Res->>DB: UPDATE spots SET status = reserved WHERE id = P1-B-01 AND status = free
    alt 1 row updated and the user has no active reservation
        Res->>DB: INSERT reservation (expiresAt = now + 15 min)
        Res->>DB: COMMIT
        Res-->>API: reservation
        API-->>VM: 201 {id, spotId, expiresAt}
        VM-->>App: countdown from expiresAt
        Other->>API: GET /api/v1/levels/P1/spots (every 5 s)
        API-->>Other: P1-B-01 reserved
    else 0 rows updated, or the user already has an active reservation
        Res->>DB: ROLLBACK
        Res-->>API: conflict
        API-->>VM: 409 Conflict
        VM-->>App: "Spot taken, choose another"
    end

    alt Driver arrives and taps "I parked"
        Driver->>App: I parked
        App->>API: POST /api/v1/reservations/{id}/check-in
        API->>DB: reservation fulfilled, spot occupied
        App->>App: save the GPS position of the car
    else The countdown reaches zero
        Note over Res,DB: Next simulator tick: reservation expired, spot free again
    end
```

Diagram rationale

- Concurrency control in the database: the reservation runs in one transaction. The `UPDATE` only changes the spot if it is still free, and PostgreSQL locks that row, so when two requests arrive at the same time only one of them updates it. The other one gets 0 rows and a 409. Two partial unique indexes back this up: a user can have only one active reservation, and a spot only one open reservation. In our tests, 20 users reserving the same spot at the same time produced exactly one 201 and nineteen 409.
- The countdown is calculated from `expiresAt`, which the server sets, and not from a local 15 minute timer, so it stays correct if the app is closed and is the same on both platforms.
- The check-in replaces the gate sensor that we do not have. It turns a reservation into an occupied spot, and its time is the arrival time used by BQ5 and BQ6. Check-in and release first expire old reservations, so an expired reservation answers 409 even if no simulator tick ran in between.
- The other users see the change within 5 seconds thanks to the refresh of the map.

### G. Occupancy Simulation

```mermaid
flowchart TD
    Tick["Every 60 seconds"] --> Expire["Expire reservations whose hold ended"]
    Expire --> Level["For each level P1, P2, P3"]
    Level --> Target["Target = hourly profile of the weekday, plus or minus 5%"]
    Target --> Free["Consider only spots without a user and without an open reservation"]
    Free --> Compare{"Occupied spots compared with the target"}
    Compare -->|below| Fill["Occupy random free spots (source = sim)"]
    Compare -->|above| Release["Free random spots occupied by sim"]
    Compare -->|equal| Drivers["Simulated drivers create reservations,<br/>some check in and some let them expire"]
    Fill --> Drivers
    Release --> Drivers
    Drivers --> Snap{"New 15 minute slot?"}
    Snap -->|yes| Save["Save an occupancy snapshot per level"]
    Snap -->|no| Wait["Wait for the next tick"]
    Save --> Wait
```

Diagram rationale

- Only the drivers who do not use ParkWise are simulated. The simulator changes spots with conditional updates, so it never overwrites a reservation or a check-in made from the apps, even if both happen at the same moment.
- The profile follows a normal university day in Bogotá time: about 45% at 7:00, 95% between 8:00 and 11:00, a dip at lunch, 85% in the afternoon and low occupancy at night, with lower values on weekends. P1 fills first (P2 uses 90% of the profile and P3 80%). Each tick closes half of the gap to the target, so the occupancy changes smoothly.
- Simulated drivers check in about 80% of the time, between 3 and 14 minutes after reserving, and stay between 1 and 4 hours. The rest let the reservation expire. This gives BQ5 realistic no-show data.
- The first time the server starts, the simulator generates four weeks of snapshots and reservations with the same profile, so the prediction and BQ5 have history from the first day. These records are marked with `source = sim`.
- For demos, `POST /api/v1/sim/scenario` forces a level or the whole campus to a given occupancy for some minutes (for example, to show the campus full screen), and `POST /api/v1/sim/reset` goes back to the profile. Both need the `X-Sim-Key` header.

## 3. Design Patterns and Architectural Tactics

Each team member implemented one design pattern and contributed one architectural tactic. The table summarizes them and the details of each member come after it.

Team implementation matrix

| Team Member | Architectural Tactic and Quality Attribute | Design Pattern | Layer | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| Rodrigo García (Android) | Modifiability: use an intermediary and defer binding (`OccupancySource`) | Adapter | Infrastructure layer (Android) and backend services | The ViewModels use the `VehicleLocator` port instead of the `geolocator` plugin, and the backend reads occupancy through `OccupancySource` instead of the simulator. Either side can be replaced, by a fake GPS in the emulator or by real gate data, without touching the code that uses it. |
| Andrés Cáceres (Android) | Performance and availability: maintain multiple copies of data (level cache) | Repository | Repository layer (Android) | Levels P2 and P3 have no signal. `ParkingRepository` serves the last saved copy of each level when the backend cannot be reached, and the ViewModels never know where the data came from. |
| Fabio Higuera (Android) | Availability: detect faults with a timeout and recover with a circuit breaker | Circuit Breaker | Network client (Android) | Underground, every request would wait until its timeout. After three failures in a row the breaker stops calling the backend for 30 seconds, so the app answers at once from the cache. |
| Nicolas Bobadilla (iOS) | Security: Authenticate actors (JWT) & protect stored credentials (Keychain) | Facade | Service Layer (iOS) | Why: `BackendAuthService` and `LocationService` expose a few simple methods (`signIn`, `restoreSession`, `start`, `walkingMinutes`) and hide `URLSession`, the Keychain and `CLLocationManager`. The views and ViewModels don't depend on those frameworks, and the implementation can change, as it did from Firebase to our backend, without touching the UI. |
| Julián Bohórquez (iOS) | Correctness under concurrency: resource locking, a spot has a single owner | Observer | ViewModel layer (iOS) | Two drivers must never get the same spot. The app only confirms a reservation after the backend's conditional update succeeds, handles the 409 for the second request, and `ReservationViewModel` publishes the result and the countdown to every view that observes it. |
| Felipe Sales (iOS) | Availability: graceful degradation without network | Strategy | ViewModel layer (iOS, Find Spot) | Each filter is an interchangeable strategy, so adding or removing one (as BQ3 may decide) does not change the search code. Without network, the app keeps showing the last spots received instead of an error. |

#### Rodrigo García (Android): Modifiability and Adapters

- Layer: infrastructure layer of the Android app (GPS adapter) and service layer of the backend (`OccupancySource`).

- Architectural tactic: modifiability. Use an intermediary: the backend services read occupancy only through the `OccupancySource` interface, and the occupancy simulator is its current implementation, chosen by configuration (`OCCUPANCY_SOURCE`) when the server starts (defer binding).

- Design pattern: Adapter. `VehicleLocator` is the port the ViewModels need (permission, current position, distance and walking minutes). The GPS adapter implements it on top of the `geolocator` plugin, which works with streams and its own permission types. No file outside the adapter imports `geolocator`.

- Rationale: the ViewModels do not depend on a plugin, and a fixed-position implementation can be used in the emulator and in the tests. If the university ever gives access to gate counts, only a new `OccupancySource` has to be written, and the apps and the rest of the backend stay the same.

#### Andrés Cáceres (Android): Performance and Offline Data

- Layer: repository layer of the Android app (`ParkingRepository` and the Hive cache).

- Architectural tactic: maintain multiple copies of data. Every successful answer for the levels and for the spots of a level is saved in Hive with its timestamp. When the network fails, the backend answers with a 5xx error or the circuit breaker is open, the repository returns that copy marked as cached.

- Design pattern: Repository. The ViewModels ask `ParkingRepository` for levels, spots, buildings and predictions, and do not know whether the data comes from the backend or from Hive.

- Rationale: the map still opens in P2 and P3 with the last known state and its time, and neither the ViewModels nor the widgets contain network or cache code.

#### Fabio Higuera (Android): Availability and Fault Tolerance

- Layer: network client of the Android app (`ApiClient` and `CircuitBreaker`).

- Architectural tactic: availability. Detect faults with a 4 second timeout on every request, and recover with a circuit breaker.

- Design pattern: Circuit Breaker. Closed: requests pass normally and network failures in a row are counted. Open: after three failures, every call fails at once for 30 seconds without reaching the network. Half-open: after those 30 seconds one request is let through. A success closes the breaker and a failure opens it again. HTTP errors such as 409 are answers from the server, so they do not count as failures.

- Rationale: without the breaker, every screen would make a driver in P3 wait 4 seconds again for a request that cannot succeed. With it, the repositories serve the cache immediately and the backend is checked again only every 30 seconds.

#### Nicolas Bobadilla (iOS) — Security & Service Layer

- Layer: Service Layer of the iOS app (`BackendAuthService`, `APIClient`, `KeychainSessionStore`, `LocationService`, `ParkedCarStore`)

- Architectural Tactic: Security. Users authenticate with a JWT signed by the backend (7-day expiry), passwords are stored as salted scrypt hashes on the server, and the token is kept in the iOS Keychain (`AfterFirstUnlockThisDeviceOnly`).

- Architectural contribution: the MVVM Service layer of the iOS app (View → ViewModel → Service → Backend) and the backend `/auth` endpoints (`register`, `login`, `me`).

- Design Pattern: Facade (with dependency injection through the `AuthServicing` and `SessionStoring` protocols)

- Rationale: One entry point per concern keeps security-sensitive code (tokens, hashing, Keychain) in a single place that can be reviewed and tested, instead of spread across the views.

#### Julián Bohórquez (iOS): Reservation Concurrency and Reactive State

- Layer: ViewModel layer of the iOS app (`ReservationViewModel`).

- Architectural tactic: resource locking. The lock itself is the conditional update in a transaction in the backend (section F). On the client side the app never marks a spot as reserved by itself: it waits for the backend's answer, shows the 409 messages ("Spot taken, choose another" and "You already have a reservation"), and takes the countdown from the server's `expiresAt`.

- Design pattern: Observer. `ReservationViewModel` is an `ObservableObject`. Its `@Published` properties (status, spot, remaining time and error) notify `ReserveSpotView` and `CampusFullView`, which redraw themselves whenever they change.

- Rationale: the rule that protects a spot lives in one place in the backend, so it holds for both apps. On the phone, the status and the countdown also live in one place, and every view that observes it shows the same value.

#### Felipe Sales (iOS): Search Filters and Offline Degradation

- Layer: ViewModel layer of the Find Spot feature in the iOS app.

- Architectural tactic: availability through graceful degradation. A network monitor based on `NWPathMonitor` reports when the connection is lost, and the views show the last spots received, with their time and an offline banner, instead of an error.

- Design pattern: Strategy. The `SpotFilter` protocol defines how a filter selects spots, and `AvailableFilter`, `VIPFilter`, `ElectricFilter` and `AccessibleFilter` implement it. Find Spot applies whichever strategy the user selects.

- Rationale: a new filter is a new type, not another case in a conditional. If BQ3 shows that a filter is not used, removing it means deleting one type. Offline, the driver in P2 or P3 still sees useful information.

# List of Implemented Features

Each table lists the six functionalities required for each app (a to f) and what each member contributed to them. The parking occupancy is simulated by the backend (see Architectural Design). Reservations, check-ins, sessions, GPS positions and telemetry are real.

### 1. Android App (Flutter)

| Requirement | Feature | Rodrigo García | Andrés Cáceres | Fabio Higuera |
| :--- | :--- | :--- | :--- | :--- |
| a. Sensor | Find My Car with GPS (`geolocator`) | GPS adapter: permission with an explanation first, live position, distance and walking minutes | Find My Car screen: shows the level, the spot, and the distance and minutes to the car | Parked car saved in Hive at check-in, so it is still there after closing the app |
| b. Type 2 BQ | Personal reservation lead time (BQ6) and walking time per spot | BQ6: suggested moment to reserve, shown on the reservation screen | Walking minutes on every spot of the map, taken from the backend | Destination building selector that updates the minutes |
| c. Context-aware | Offline mode, campus full and expiring reservation | Alert when the hold has 3 minutes or less and the GPS shows the driver more than 1 km from campus (once per reservation) | Offline mode: `connectivity_plus` and the last saved copy of the level, with a yellow banner and its time | No spots screen when the backend reports every level full, with the nearby lots |
| d. Smart feature | Occupancy forecast and recommendations | Recommended spot: the free spot with the fewest walking minutes that matches the filter | Recommended level for the arrival time | Occupancy forecast on Home from `/predictions` |
| e. Authentication | Email and password with JWT | Login and register screens, token in `flutter_secure_storage` | Startup check that restores the session with `/auth/me`, or uses the saved user without network, and sign-out | Profile screen with the reservation history, and return to login when the token is rejected (401) |
| f. External service | Live spots and reservations on Moviles-Backend | Check-in ("I parked") and release ("I left") | `ParkingRepository`: levels and spots refreshed every 5 seconds | Reservation: `POST /reservations`, countdown from `expiresAt` and handling of both 409 cases |

The app has four tabs (Home, Map, Reserve and Profile). Find a spot, Find my car, No spots and Offline open on top of them.

Views implemented (Android):

- Rodrigo García: FindSpotScreen and ReserveScreen (from the visual prototype), and LoginScreen and RegisterScreen.
- Andrés Cáceres: HomeScreen and LevelMapScreen.
- Fabio Higuera: NoSpotsScreen, FindMyCarScreen, OfflineScreen and ProfileScreen.

### 2. iOS App (Swift)

| Requirement | Feature | Nicolas Bobadilla | Julián Bohórquez | Felipe Sales |
| :--- | :--- | :--- | :--- | :--- |
| a. Sensor | Find My Car with GPS (CoreLocation) | `LocationService` and `ParkedCarStore` | Location permission explanation, denied state with a button to Settings, and car position saved at check-in | `FindCarView` connected to the GPS: live distance and walking minutes to the car |
| b. Type 2 BQ | Walking time per spot (BQ2) | Walking minutes from the backend on the map and `walking_time_viewed` event | Destination building selector on Home | Find Spot list sorted by walking minutes |
| c. Context-aware | Campus full and offline mode | Session kept when the app opens without connection | `CampusFullView` shown when the backend reports every level full, with the nearby lots | Offline mode with `NWPathMonitor` and the last spots received |
| d. Smart feature | Occupancy forecast and recommendations | Recommended level for the arrival time | `ForecastCard` with the forecast from `/predictions` | Recommended spot: the free spot with the fewest walking minutes for the selected filter |
| e. Authentication | Email and password with JWT | `BackendAuthService`, `AuthViewModel`, Keychain session, LoginView, RegisterView and ProfileView | Sign-out when any request returns 401 | Signed-in user on Home and reservation history on Profile |
| f. External service | Live spots and reservations on Moviles-Backend | `APIClient` and the live spots service, refreshed every 5 seconds | Reservation: `POST /reservations`, countdown from `expiresAt` and handling of 409 | Check-in ("I parked") and release ("I left") from Find My Car |

Views implemented (iOS):

- Nicolas Bobadilla: LoginView, RegisterView and ProfileView (details in section 5).
- Julián Bohórquez: CampusFullView and ReserveSpotView.
- Felipe Sales: FindSpotView and FindCarView.

### 3. Shared Backend (Moviles-Backend)

The first version of the backend was an Express API that saved everything in a local JSON file. Nicolas Bobadilla fixed the user persistence, added `/auth/me` and the walking time summary for BQ2. In this sprint Rodrigo García moved the backend to PostgreSQL and implemented the rest:

| Feature | Description |
| :--- | :--- |
| Database | PostgreSQL on Neon with versioned SQL migrations and an idempotent seed: one parking lot with levels P1, P2 and P3 (156 spots), four destination buildings and two nearby lots |
| Security | JWT signed with HS256 and required in production, passwords hashed with scrypt, rate limits on login, register and telemetry, JSON errors and request logs without sensitive data |
| Levels and spots | `/buildings`, `/levels` with the counts per level and `campusFull`, and `/levels/:code/spots` with status, type, `mine`, `walkMinutes` and filters |
| Reservations | Atomic creation with a conditional update and unique indexes, check-in, release, expiration after 15 minutes, history and parked vehicle. Only the owner can check in or release |
| Occupancy simulator | Hourly profile in Bogotá time, simulated drivers, snapshots every 15 minutes, four weeks of history and demo scenarios protected with a key |
| Prediction and recommendations | `/predictions`, `/recommendations/level` and `/recommendations/lead-time` (BQ6) |
| Analytics | `/analytics/summary` with one SQL query per BQ (BQ1 to BQ5) and validation of the telemetry events |
| Quality | 48 automated tests against a separate test database, a smoke test script and the API contract in `docs/API.md`, which both apps follow |

### 4. Analytics

| BQ | Owner | Where it is implemented |
| :--- | :--- | :--- |
| BQ1, Type 1 | Andrés Cáceres | `map_loaded` event in the apps, aggregation in `/analytics/summary` |
| BQ2, Type 2 | Nicolas Bobadilla | Walking minutes on the iOS map and `walking_time_viewed` event |
| BQ3, Type 3 | Felipe Sales | `filter_applied` event in Find Spot (iOS), aggregation in `/analytics/summary` |
| BQ4, Type 4 | Julián Bohórquez | Approximate zone sent by the iOS app, unmet-demand records in `/levels`, aggregation in `/analytics/summary` |
| BQ5, Mixed | Fabio Higuera | Aggregation over the reservations and snapshots in `/analytics/summary` |
| BQ6, Type 2 | Rodrigo García | `/recommendations/lead-time` and the suggestion on the Android reservation screen |

### 5. iOS App — Features Implemented by Nicolas Bobadilla

| Requirement | Feature | Contribution |
| :--- | :--- | :--- |
| **a. Sensor** | Find My Car with GPS (CoreLocation) | `LocationService` (location permission, live location, distance and walking time) and `ParkedCarStore` (saves the car position on the device) |
| **b. Type 2 BQ** | Walking Time per Spot (BQ2) | Walking-time calculation (`walkingMinutes`) and `walking_time_viewed` telemetry event |
| **e. Authentication** | Email/password login with JWT | `BackendAuthService`, `AuthViewModel`, `KeychainSessionStore`, `LoginView`, `RegisterView`, `ProfileView`; backend `/auth/register`, `/auth/login`, `/auth/me` |
| **f. External service** | Moviles-Backend REST API | `APIClient`, the shared HTTP client the iOS app uses for every backend request |

- **Authentication (e):** register, login and logout against our own REST backend. The JWT is stored in the Keychain and the session is restored automatically on launch through `GET /api/v1/auth/me`. In the backend, Nicolas fixed user persistence (registered users were not saved to disk), added `/auth/me` and the optional `name` field, and wrote the automated auth tests.

- **Sensor (a):** `LocationService` wraps the phone's GPS (CoreLocation). It asks for "When In Use" permission, publishes the live location, and calculates the distance and walking minutes (1.3 m/s) to any coordinate. `ParkedCarStore` saves where the car was parked (coordinates, accuracy, level, spot and time) so Find My Car still works after the app is closed. Since GPS barely works underground, the position is captured when the driver parks or at the entrance, and inside P2/P3 the app shows the last saved position together with the spot code.

**Views implemented (iOS):**

- **LoginView:** email and password sign-in with inline validation, a loading state and error banners mapped from the backend (wrong credentials, no connection).

- **RegisterView:** account creation (name, email, password and confirmation). The button stays disabled until the form is valid and the passwords match.

- **ProfileView:** shows the signed-in user (initials, name, email) and the sign-out button, which clears the Keychain session.
