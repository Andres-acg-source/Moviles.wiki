# Business Questions

The following six Business Questions (BQs) have been selected and implemented in this sprint. Each team member is individually responsible for the implementation of one BQ:

### Implemented Business Questions & Ownership

#### 1. Map Load Performance and Failure Rate
* **Implemented By:** Member 1
* **Type:** Type 1. Technical System Health
* **Question:** What is the loading time of the interactive floor map and the rate of failed loads, broken down by device model, OS version and parking level (P1, P2, P3)?
* **Data Source:** App telemetry and error logs.
* **Rationale:** Underground levels (P2 and P3) have no cell signal, so we measure load times and failure rates to ensure our offline maps load reliably when drivers enter signal dead zones.

#### 2. Walking Time per Spot
* **Implemented By:** Nicolas Bobadilla (iOS)
* **Type:** Type 2. Direct User Experience
* **Question:** What is the walking time from each available spot, or from the driver's current position, to the parked car or the destination entrance?
* **Data Source:** The `walkMinutes` value that Moviles-Backend returns for every spot in `GET /api/v1/levels/:code/spots` (computed from the spot-to-building distance at 1.3 m/s plus one minute per underground level), combined with the phone's GPS (CoreLocation) and the parked car coordinates saved on the device. Every time the driver opens a spot on the live map and sees its walking time, the iOS app sends a `walking_time_viewed` event (`spotCode`, `levelCode`, `minutes`, `source`) to `POST /api/v1/telemetry`; events are queued on the device while there is no signal. The backend aggregates them in the `walkingTime` section of `GET /api/v1/analytics/summary` (views and average minutes, total and by level).
* **Rationale:** Drivers pick a spot by how far they will have to walk to class. Showing minutes instead of meters answers that directly, and the telemetry tells us how often drivers rely on it and which levels produce the longest walks.


#### 3. Filter Usage Distribution
* **Implemented By:** Member 3
* **Type:** Type 3. Feature Analysis & Capability Feasibility
* **Question:** How many times per month does an active user apply each filter (Available, VIP, Electric, Accessible), and what percentage has never used one?
* **Data Source:** Filter application events per user.
* **Rationale:** Knowing how often each filter is used helps us remove untouched buttons, keeping the app clean and reducing unnecessary code maintenance.

#### 4. Off-Campus Redirect Value
* **Implemented By:** Member 4
* **Type:** Type 4. Operational & Business Expansion
* **Question:** When campus is full, what share of redirected drivers actually parks in a suggested nearby lot, and what is the resulting volume?
* **Data Source:** Redirect events cross-referenced with partner lot check-ins or user-confirmed arrivals.
* **Rationale:** Measuring how many drivers park at recommended partner lots when campus is full gives us leverage to negotiate formal referral deals and better rates.

#### 5. Reported Versus Verified Occupancy
* **Implemented By:** Member 5
* **Type:** Type *. Mixed Strategic Alignment
* **Question:** What is the deviation between the occupancy ParkWise reports and real gate-verified occupancy, by level and time slot?
* **Data Source:** System occupancy state compared against official gate counts.
* **Rationale:** Comparing app data against physical gate counts shows if we need official hardware integration and tells us how accurate our predictions really are.

#### 6. Personal Reservation Lead Time
* **Implemented By:** Member 6
* **Type:** Type 2. Direct User Experience
* **Question:** How far in advance should this specific user reserve for the reservation to still be valid on arrival, based on travel history?
* **Data Source:** Personal history of created, fulfilled, and expired reservations cross-referenced with transit times.
* **Rationale:** Recommending when to reserve based on a driver's personal travel history prevents expired bookings and keeps spots from being held unnecessarily.

---

# Analytics Pipeline

The ParkWise analytics pipeline transforms raw mobile telemetry, user interaction events, and transactional backend data into actionable operational metrics and machine learning inputs.

```mermaid
flowchart TD
    subgraph Sources["1. Data Sources"]
        Telemetry["App Telemetry & Error Logs"]
        AppEvents["UI Navigation & Search Events"]
        GateSensors["Gate Hardware & Entry Signals"]
        DBLogs["Reservation & Check-In Logs"]
    end

    subgraph Ingestion["2. Ingestion & Transport"]
        APIGW["API Gateway Ingestion Point"]
        Queue["Event Buffer / Message Stream"]
    end

    subgraph Processing["3. Processing & Aggregation"]
        StreamProcessor["Real-Time Event Processor"]
        BatchETL["Scheduled ETL Aggregation Jobs"]
        Anonymizer["Privacy & Anonymization Engine"]
    end

    subgraph Storage["4. Analytics Storage"]
        AnalyticsDB[("Analytics Warehouse - PostgreSQL")]
        RedisStats[("In-Memory Real-Time Aggregates - Redis")]
    end

    subgraph Consumption["5. Insight Consumption"]
        MLModel["Occupancy Prediction Engine"]
        OpsDashboard["University Operations Dashboard"]
        AppFeeds["Client Confidence & Policy Feeds"]
    end

    Telemetry --> APIGW
    AppEvents --> APIGW
    GateSensors --> Queue
    DBLogs --> Queue

    APIGW --> Queue
    Queue --> StreamProcessor
    Queue --> BatchETL

    StreamProcessor --> Anonymizer
    BatchETL --> Anonymizer

    Anonymizer --> AnalyticsDB
    StreamProcessor --> RedisStats

    AnalyticsDB --> MLModel
    AnalyticsDB --> OpsDashboard
    RedisStats --> AppFeeds
```

## Pipeline Stages & Component Rationale

- Data Sources & Local Queuing: Mobile telemetry is recorded locally on the Flutter app using Hive storage. When subterranean network loss occurs in levels P2/P3, events are queued on disk and flushed asynchronously once connectivity is restored.

- Ingestion & Buffering: The API Gateway receives HTTPS payload batches containing client telemetry, while transactional events are piped directly into an asynchronous event queue to decouple logging from core API latency.

- Processing & Anonymization Engine:

  - Stream Processing: Calculates real-time window metrics (e.g., active 15-minute slot conversions and current level occupancy rates).

  - Batch ETL: Runs off-peak scheduled aggregation to compute historical trend lines, travel time lead models, and no-show distributions.

  - Anonymization Layer: Strips user identifiers from spatial queries before persistence to enforce strict privacy compliance.

- Analytics Storage: Historical aggregated data is stored in partitioned PostgreSQL analytics tables, while active counter metrics reside in Redis for rapid query delivery.

- Insight Consumption: Pipeline outputs directly feed the time-series ML prediction model, supply university operations with peak demand evidence, and drive confidence indicators shown to drivers on the home screen.


**Pipeline Mapping to Business Question Types**

Business Question Category | Primary Data Ingested | Processing Method | Pipeline Output & Target Artifact
-- | -- | -- | --
Type 1 (Technical System Health) | Map load latency, crash/ANR logs, OS/device tags, parking level ID. | Real-time log parsing & exception aggregation. | Telemetry reports highlighting signal dead-zone failure rates (P2/P3) and device-specific rendering bottlenecks.
Type 2 (Direct User Experience) | Check-ins, spot floorplan coordinates, travel times, filter clicks. | Batch trend aggregation & spatial coordinate calculations. | Predicted occupancy cards, spot-level walking time labels, and personalized reservation lead times.
Type 3 (Feature & UI Optimization) | Search modality tags (Voice vs. Text), filter application events, funnel steps. | Conversion funnel analysis & usage frequency distributions. | Feature retention metrics used to evaluate UI pruning (e.g., low-use filter removal or voice search deprecation).
Type 4 (Operational & Business Value) | Unmet demand queries, geographic origin tokens, off-campus redirect conversions. | Differential privacy anonymization & zone-slot clustering. | Aggregated spatial reports for negotiating partner lot referral rates and university transit incentives.
Type * (Mixed Strategic Alignment) | Verified gate counts vs. app states, historical no-show & overstay durations. | Variance analysis & policy simulation modeling. | Model confidence indicators displayed on user predictions and dynamic 15-minute hold window adjustments.

# Architectural Design (MVVC Architecture)

## 1. Overall System Architecture

The ParkWise application is structured around a Full-Stack MVVC (Model-View-ViewModel-Controller) Architecture. The Flutter client decouples UI layout (View) from display state (ViewModel), application navigation and logic coordination (Controller), and business entities (Model), interfacing cleanly with backend Controllers and Microservices via REST endpoints.

```mermaid

flowchart TD
    subgraph Client["Mobile Client - MVVC Pattern"]
        View["View Layer - UI Screens & Widgets"]
        ViewModel["ViewModel Layer - Presentation State & Observables"]
        Controller["Controller Layer - Business Logic & Flow Coordinator"]
        Model["Model Layer - Entities & Repositories"]
        LocalStorage[("Local Offline Storage - Hive / Encrypted SharedPrefs")]
    end

    subgraph Backend["ParkWise Cloud Infrastructure (MVVC)"]
        APIGateway["API Gateway - Router / Auth Controller"]
        ParkingController["Parking & Reservation Controller"]
        PredictionController["Occupancy Prediction Controller"]
        AnalyticsController["Analytics & Operations Controller"]
        Database[("Primary Relational DB - PostgreSQL")]
        Cache[("In-Memory Cache - Redis")]
    end

    subgraph External["External Integrations"]
        GateHardware["Campus Gate Sensors / Camera System"]
        PartnerLots["Partner Parking Lot APIs"]
    end

    %% Client MVVC Interactions
    View --> ViewModel
    ViewModel --> Controller
    Controller --> Model
    Model <--> LocalStorage

    %% Client Controller to Backend Routing
    Controller <--> APIGateway

    %% Backend Routing to Microservice Controllers
    APIGateway --> ParkingController
    APIGateway --> AnalyticsController
    APIGateway --> PredictionController
    ParkingController <--> Cache
    ParkingController <--> Database
    PredictionController <--> Database

    %% External Connections
    ParkingController <--> GateHardware
    ParkingController <--> PartnerLots
```

### Component Layer Responsibilities

- View (Client UI): Declarative, stateless, and reactive Flutter widgets (e.g., LevelMapPage, ReservationSheet). Listens directly to streams/observables exposed by the ViewModel and forwards user gestures to the Controller.

- ViewModel (Presentation State): Prepares data formatted specifically for visual consumption (e.g., formatted timer strings, spot color matrix codes, toggle flags). Exposes observable UI state variables without making HTTP/API calls directly.

- Controller (Workflow Coordinator): Executes client-side application logic, manages navigation flows, triggers asynchronous requests through the Model layer, and updates ViewModel state instances upon receiving domain responses.

- Model (Domain Data & Repositories): Contains business entities (Spot, Reservation, LevelMap), manages local database caching (Hive storage), and executes HTTP API calls via the Data Repository pattern.

- Backend Controllers (API Gateway & Microservices): Server endpoints structured as MVC/MVVC Controllers that process structured JSON payloads from client controllers, enforce security/JWT checks, execute Redis locks, and coordinate database persistence.

### Architecture Rationale

- Decoupled View and State (MVVC): Flutter Views bind directly to reactive streams exposed by ViewModels. Views contain no business or navigation logic, enabling independent UI re-rendering and automated testing.

- Offline Resilient Model Layer: Controllers interact exclusively with the Model repository layer, which dynamically selects whether to serve data from local Hive storage or backend REST APIs without breaking active UI state streams.

- Isolated Backend Microservice Controllers: Latency-sensitive parking booking operations handled by ParkingController are isolated from resource-heavy prediction models running in PredictionController.

> No estoy seguro de lo que viene a continuación
### System Components

- Mobile Client (Flutter App): Handles presentation, map rendering (inline SVG), local route calculation, and reactive state management. Designed to operate autonomously when disconnected from the network.

- Local Offline Storage (Hive): Lightweight key-value database storing cached level maps, user preferences, offline reservation tokens, and historical check-in data on the device.

- API Gateway: Entry point for client requests, enforcing JWT authentication, rate limiting, and request routing to backend microservices.

- Parking & Reservation Microservice: Core business logic service handling real-time spot availability, active 15-minute reservations, and campus gate synchronization.

- Occupancy Prediction Engine: Dedicated Python-based service running time-series models to forecast floor-level fullness based on historical data, weather, and university schedules.

- In-Memory Cache (Redis): High-speed cache storing real-time spot counts and atomic reservation locks (SETNX) to prevent double-booking during peak windows.

- Primary Relational DB (PostgreSQL): Persistent storage for user accounts, historical occupancy logs, reservation audits, and partner lot configurations.

- External Integration Gateway: Translates API calls to verified third-party off-campus parking systems and receives hardware signals from campus entrance/exit gates.

> Hasta Aquí

## 2. Component Interaction & Communication
Components communicate synchronously via HTTPS/REST during online transactions and failover asynchronously to Local Caching during subterranean network loss.

### A. Live Occupancy & Offline Fallback Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant View as View (Map Widget)
    participant VM as ViewModel (Map State)
    participant C as Controller (Map Controller)
    participant M as Model (Repo / Hive)
    participant API as Backend Controller

    Driver->>View: Taps "Level P2"
    View->>VM: Notify user selected level P2
    VM->>C: Execute LoadLevelData("P2")
    
    alt Device is Online
        C->>API: GET /api/v1/levels/P2/occupancy
        alt Network Request Successful (200 OK)
            API-->>C: Return Spot Data JSON
            C->>M: Save latest map to Hive storage
            C->>VM: Update ViewModel with live spot states
            VM-->>View: Emit updated color matrix (Red/Green)
        else Network Timeout / Underground Signal Loss
            API--xC: Connection Failed / Timeout
            C->>M: Fetch cached P2 level data
            M-->>C: Return cached local map + Timestamp
            C->>VM: Set state to Offline + Cached Data
            VM-->>View: Render offline banner & cached map
        end
    else Device is Offline
        C->>M: Fetch cached P2 level data
        M-->>C: Return cached local map + Timestamp
        C->>VM: Set state to Offline + Cached Data
        VM-->>View: Render offline banner & cached map
    end
```

**Diagram Rationale**

- Circuit-Breaking Timeout: The Client Controller enforces a strict 1.5-second timeout on HTTP calls. If subterranean signal drops in levels P2/P3, it fails fast and requests local models from Hive.

- Automated ViewModel Update: The View automatically updates its visual elements as soon as the ViewModel receives new state from the Controller, preserving a smooth 60fps UI experience.

### B. Spot Reservation Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant View as View (Reserve Sheet)
    participant VM as ViewModel (Reservation State)
    participant C as Controller (Reservation Controller)
    participant M as Model (Reservation Repo)
    participant API as Backend Parking Controller
    participant Redis as Redis Cache
    participant DB as PostgreSQL DB

    Driver->>View: Selects Spot "A-42" & Taps "Reserve"
    View->>VM: Notify user requested spot "A-42"
    VM->>C: Execute RequestReservation("A-42")
    C->>M: Prepare reservation payload
    M->>API: POST /api/v1/reservations {spotId: "A-42"}
    
    API->>Redis: SETNX lock:spot:A-42 (15-min TTL)
    alt Lock Acquired (Spot Free)
        Redis-->>API: Lock Success
        API->>DB: Persist Reservation Record
        DB-->>API: Transaction Committed
        API-->>M: 201 Created (Token + Expiration Timestamp)
        M-->>C: Return Domain Reservation Entity
        C->>C: Start Local Countdown Timer
        C->>VM: Set State: Confirmed (Active Expiry Time)
        VM-->>View: Render Active Countdown Ring
    else Lock Failed (Spot Already Taken)
        Redis-->>API: Lock Denied
        API-->>M: 409 Conflict ("Spot Occupied")
        M-->>C: Return Error Entity
        C->>VM: Set State: Error ("Spot Taken")
        VM-->>View: Display Alert ("Spot taken, select another")
    end
```

**Diagram Rationale**

- Atomic Redis Locks (SETNX): Executed inside the backend ParkingController to prevent race conditions during high-volume booking bursts.

- Timer Coordination: The Client Controller manages the ticking countdown logic based on the backend expiration timestamp, exposing formatted time strings to the ViewModel for pure UI presentation.

### C. iOS App Architecture (SwiftUI · MVVM + Services)

Repository: https://github.com/nbobadillah/Parkwise

```mermaid
flowchart TD
    subgraph Views["View Layer (SwiftUI)"]
        LoginView["LoginView / RegisterView"]
        ProfileView["ProfileView"]
        FeatureViews["Home · Map · FindSpot · FindCar · Reserve"]
    end

    subgraph ViewModels["ViewModel Layer (@MainActor ObservableObject)"]
        AuthVM["AuthViewModel"]
        HomeVM["HomeViewModel"]
        MapVM["ParkingMapViewModel"]
    end

    subgraph Services["Service Layer (behind protocols)"]
        AuthService["BackendAuthService (AuthServicing)"]
        ParkingService["BackendParkingService (ParkingServicing)"]
        Telemetry["TelemetryService (offline queue)"]
        APIClient["APIClient (URLSession)"]
        Cache["ResponseCache"]
        SessionStore["KeychainSessionStore"]
        LocationService["LocationService (CoreLocation)"]
        ParkedCarStore["ParkedCarStore"]
    end

    subgraph Device["Device"]
        Keychain[("Keychain - JWT")]
        Defaults[("UserDefaults - user, parked car, pending events")]
        Caches[("Caches - levels & spots JSON")]
        GPS["GPS sensor"]
    end

    Backend["Moviles-Backend (Node.js / Express REST + JWT + PostgreSQL)"]

    LoginView --> AuthVM
    ProfileView --> AuthVM
    FeatureViews --> HomeVM
    FeatureViews --> MapVM
    AuthVM --> AuthService
    HomeVM --> ParkingService
    MapVM --> ParkingService
    MapVM --> Telemetry
    AuthService --> APIClient
    AuthService --> SessionStore
    ParkingService --> APIClient
    ParkingService --> Cache
    Telemetry --> APIClient
    SessionStore --> Keychain
    SessionStore --> Defaults
    Cache --> Caches
    Telemetry --> Defaults
    APIClient -->|HTTPS / JSON| Backend
    APIClient -.->|401 → sessionExpired| AuthVM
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
- Every screen with logic has its own ViewModel (`HomeViewModel`, `ParkingMapViewModel`), and every request goes through the single `APIClient`. When an authenticated request receives a 401, `APIClient` posts a `sessionExpired` notification so the session can be closed in one place.
- Offline-first reads: `BackendParkingService` saves every successful levels and spots response to a JSON file in the Caches folder with its date. If the network fails (P2/P3 have no signal), it returns that copy marked as `fromCache` instead of an error.
- No third-party dependencies: only Apple frameworks (Foundation, SwiftUI, CoreLocation, Security and UIKit).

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

### E. iOS Live Map & Offline Fallback Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant View as ParkingMapView
    participant VM as ParkingMapViewModel
    participant S as BackendParkingService
    participant C as ResponseCache
    participant API as Moviles-Backend
    participant T as TelemetryService

    Driver->>View: Opens level P2
    View->>VM: .task(id: "P2") → run(levelCode: "P2")
    VM->>S: spots(level: "P2")
    S->>API: GET /api/v1/levels/P2/spots (Bearer JWT)
    alt 200 OK
        API-->>S: [Spot] with status, mine, walkMinutes
        S->>C: save copy with date
        S-->>VM: Fetched(fromCache: false)
    else No connection (underground)
        S->>C: load last copy
        C-->>S: cached spots + date
        S-->>VM: Fetched(fromCache: true)
    end
    VM-->>View: zones (free / reserved / taken / you)
    VM->>T: map_loaded (levelCode, durationMs, success, deviceModel, osVersion, platform)
    loop Every 5 seconds while the view is visible
        VM->>S: spots(level: "P2")
        S-->>VM: updated spots
        VM-->>View: refreshed grid
    end
    Driver->>View: Leaves the map
    View-->>VM: task cancelled → refresh stops
```

**Diagram Rationale**

- Live data with a bounded cost: the map refreshes every 5 seconds only while it is on screen. SwiftUI's `.task(id:)` cancels the loop when the driver leaves the map or changes level, so the app never polls in the background.
- The grid is built from the backend spots: they are grouped by zone and laid out in rows of six, keeping the original design. `mine == true` is drawn as "You".
- BQ1 instrumentation: `durationMs` is measured from the moment the level is selected until its spots arrive, and a cached or failed load is reported with `success: false` and its `errorType`.


## 3. Design Patterns and Architectural Tactics

To ensure fault tolerance, maintainability, and concurrency across the system, each team member is assigned specific responsibilities mapped across the MVVC layers:

Team Implementation Matrix
| Team Member | Architectural Tactic & Quality Attribute | Design Pattern | MVVC Layer | Architectural Rationale ("Why Decisions Were Made") |
| :--- | :--- | :--- | :--- | :--- |
| **Member 1** | **Availability:** Offline-First Caching | **Repository** | Model Layer | **Why:** Subterranean levels (P2/P3) lack cellular service. The Repository pattern abstracts local Hive caching from remote REST APIs, ensuring continuous map availability without throwing network exceptions. |
| **Member 2** | **Maintainability:** UI Separation | **Observer** | ViewModel Layer | **Why:** Mixing business/formatting logic in Flutter widgets causes high maintenance friction. The Observer pattern allows Views to reactively stream state updates without tightly coupling UI components to backend schemas. |
| **Member 3** | **Modularity & Performance:** Dynamic Filtering | **Strategy** | Controller Layer | **Why:** Parking search constraints (*EV, Accessible, Proximity*) change dynamically. The Strategy pattern isolates search algorithms into interchangeable modules, preventing giant conditional blocks in search controllers. |
| **Member 4** | **Interoperability:** Data Normalization | **Adapter** | Model / API Layer | **Why:** External gate sensors and partner lot APIs return disparate JSON structures. The Adapter pattern translates third-party schemas into clean internal domain models, protecting client code from external API drift. |
| **Member 5** | **Scalability & Concurrency:** Atomic Locking | **Factory** | Backend Controller | **Why:** High arrival bursts (7:30–9:00 AM) cause race conditions for popular spots. The Factory pattern safely instantiates Redis connection pools to execute atomic `SETNX` spot locks and prevent double-booking. |
| **Member 6** | **Reliability:** Failure Isolation | **Circuit Breaker** | Network Client | **Why:** Hanging HTTP connections during signal loss freeze the mobile app. The Circuit Breaker trips after 1.5s of network latency, immediately serving cached local models to keep the app responsive. |
| **Nicolas Bobadilla (iOS)** | **Security:** Authenticate actors (JWT) & protect stored credentials (Keychain) | **Facade** | Service Layer (iOS) | **Why:** `BackendAuthService`, `BackendParkingService` and `LocationService` expose a few simple methods (`signIn`, `restoreSession`, `levels`, `spots`, `recommendedLevel`, `start`, `walkingMinutes`) and hide `URLSession`, the Keychain, the disk cache and `CLLocationManager`. The views and ViewModels don't depend on those frameworks, and the implementation can change, as it did from Firebase to our backend, without touching the UI. |

**Member 1 — Availability & Offline Resilience**

- MVVC Layer: Model Layer (IParkingRepository & Hive Local Storage)

- Architectural Tactic: Availability (Offline-First & Graceful Degradation)

- Design Pattern: Repository Pattern

- Rationale: Decoupling data retrieval from presentation ensures that cellular signal blackouts in underground levels P2 and P3 automatically trigger local Hive fallback without throwing unhandled UI exceptions or interrupting the View.

**Member 2 — Maintainability & Reactive State**

- MVVC Layer: ViewModel Layer (Presentation State Streams)

- Architectural Tactic: Maintainability (Layered Architecture & UI Decoupling)

- Design Pattern: Observer Pattern (via BLoC / Reactive Streams)

- Rationale: Isolates raw parking data transformations into observable ViewModel state streams, allowing Flutter View widgets to re-render reactively without embedding business logic or API dependencies inside UI components.

**Member 3 — Performance & Extensible Search**

- MVVC Layer: Controller Layer (Workflow & Search Coordinator)

- Architectural Tactic: Performance & Extensible Search (Modularity)

- Design Pattern: Strategy Pattern (EVFilterStrategy, AccessibilityFilterStrategy, ProximityFilterStrategy)

- Rationale: Encapsulates dynamic spot-filtering algorithms behind a common controller interface, enabling new search filters or ranking logic to be introduced without modifying core navigation or risking UI regressions.

**Member 4 — Security & Integration Flexibility**

- MVVC Layer: Model & API Integration Layer (External Data Adapters)

- Architectural Tactic: Interoperability & Security Isolation

- Design Pattern: Adapter Pattern

- Rationale: Normalizes disparate third-party JSON schemas (from off-campus partner lots and physical campus gate sensors) into standardized internal domain entities (ParkingLot, SpotStatus), preventing external API updates from breaking client code.

**Member 5 — Scalability & High-Throughput Concurrency**

- MVVC Layer: Backend Controller Layer (Microservices & Concurrency Control)

- Architectural Tactic: Scalability & Concurrency Control

- Design Pattern: Factory Pattern

- Rationale: Centralizes the instantiation of Redis connection pools and atomic locking mechanisms (SETNX), ensuring concurrent booking requests during peak morning arrivals (7:30–9:00 AM) do not cause double-booking race conditions.

**Member 6 — Reliability & Fault Tolerance**

- MVVC Layer: Controller Network Wrapper (HTTP Client)

- Architectural Tactic: Reliability & Fault Tolerance

- Design Pattern: Circuit Breaker Pattern

- Rationale: Wraps outbound HTTP calls in a stateful monitor that trips after a 1.5-second timeout during subterranean signal drops, instantly serving cached local models to keep the app responsive instead of hanging the UI

**Nicolas Bobadilla (iOS) — Security & Service Layer**

- Layer: Service Layer of the iOS app (`BackendAuthService`, `BackendParkingService`, `APIClient`, `ResponseCache`, `KeychainSessionStore`, `TelemetryService`, `LocationService`, `ParkedCarStore`)

- Architectural Tactic: Security. Users authenticate with a JWT signed by the backend (7-day expiry), passwords are stored as salted scrypt hashes on the server, and the token is kept in the iOS Keychain (`AfterFirstUnlockThisDeviceOnly`).

- Architectural contribution: the MVVM Service layer of the iOS app (View → ViewModel → Service → Backend) and the backend `/auth` endpoints (`register`, `login`, `me`).

- Design Pattern: Facade (with dependency injection through the `AuthServicing`, `ParkingServicing` and `SessionStoring` protocols, so mocks can replace them in tests)

- Rationale: One entry point per concern keeps security-sensitive code (tokens, hashing, Keychain) in a single place that can be reviewed and tested, instead of spread across the views.

# List of Implemented Features

ParkWise Platform 
Smart Features | Context-Aware (CAS) | Architecture & Infrastructure 
 -- | -- | -- 
Ocuppancy Prediction | Underground Offline | Full Stack MVVC Pattern
15-Min Hold Countdown |  Map Caching (Hive) | Observable ViewModel State
Interactive SVG Grids | Full Capacity Redirect | Controller Flow Logic
Spot-Level Wayfinding | Smart Spot Filtering (EV & Accesibility) | Atomic Redis Spot Locking
Persona Lead Timing | | Telemetry Logging Pipeline


### 1. Smart Features

- Occupancy Prediction Engine: Forecasts level-by-level fullness (P1, P2, P3) in 15-minute time slots prior to departure, shifting driver behavior from reactive searching to proactive planning.

- Short-Window Spot Reservation & Live Countdown: Guarantees a specific stall for a 15-minute window, enforced via an active countdown ring (DM Mono timer) synced against server timestamps.

- Interactive SVG Level Map & Spot-Level Grid: Renders floor layouts visually with color-coded status indicators (Green = Free, Red = Occupied) using lightweight inline SVGs without reliance on heavy external map CDNs.

- Proximity Walking Time Calculator: Computes and displays walking duration in minutes from individual parking stalls to designated campus building entrances directly on search cards.

- Find My Car Wayfinding: Automatically stores vehicle coordinates and floor level post-park, providing step-by-step pedestrian walking guidance upon return.

- Personalized Reservation Lead Time: Analyzes individual user travel history to recommend the optimal moment to create a reservation, preventing expired holds.

### 2. Context-Aware System (CAS) Features

- Subterranean Network Degradation Sensing (Offline Mode): Detects loss of cellular connectivity in deep underground levels (P2/P3) and automatically transitions to offline mode, serving cached inline SVG maps and offline reservation tokens via Hive storage.

- Capacity-Aware Conditional Flow (Off-Campus Redirect): Monitors real-time campus lot saturation; when capacity hits 100%, the app bypasses internal booking and redirects drivers to verified external partner lots complete with pedestrian walking times to campus gates.

- Specialized Spot Smart Filtering: Filters floor grids based on user profile constraints, dynamically highlighting accessible stalls near elevators or stalls with active EV charging stations (Zap and Accessibility semantic tokens).

### 3. Core Mobile & UI Features (MVVC Aligned)

- ViewModel Reactive State Management: Separates UI widgets from business rules, using observable streams to emit live spot color matrices and countdown timer updates directly to stateless views.

- Controller Navigation & Flow Coordination: Centralizes screen routing, user action validation, and asynchronous model request scheduling inside client controllers.

- Multimodal Search Input (Voice & Text): Supports both text-based queries and hands-free voice search for destination selection, backed by usage telemetry to evaluate underground acoustics performance.

- Interactive Parking Level Switcher: Allows seamless toggling between levels P1, P2, and P3 with instant status pill updates and zoomable SVG vector rendering.

### 4. Backend & Infrastructure Features

- Backend Controller Endpoint Routing: Structured MVC/MVVC backend controllers handling incoming REST JSON payloads, JWT authentication, and request validation.

- Atomic Redis Concurrency Lock (SETNX): Enforces 15-minute atomic reservation locks on individual spot keys to eliminate race conditions and double-booking during peak arrival bursts.

- Decoupled Machine Learning Microservice: Runs time-series forecasting models in an isolated Python microservice, ensuring prediction computations do not impact core API booking latency.

- External Integration Adapters: Normalizes heterogeneous payloads from university gate sensors and third-party parking APIs into standardized internal domain models (ParkingLot, SpotStatus).

- Telemetry & Anonymized Analytics Queue: Captures end-to-end user navigation events, map load performance, and unmet demand statistics while stripping personally identifiable information (PII) before storage.

### 5. iOS App — Features Implemented by Nicolas Bobadilla

| Requirement | Feature | Contribution |
| :--- | :--- | :--- |
| **a. Sensor** | Find My Car with GPS (CoreLocation) | `LocationService` (location permission, live location, distance and walking time) and `ParkedCarStore` (saves the car position on the device) |
| **b. Type 2 BQ** | Walking Time per Spot (BQ2) | Walking minutes from the backend shown on the live map and the `walking_time_viewed` telemetry event, aggregated by the backend |
| **c. Context-aware** | Offline data in P2/P3 | `ResponseCache`: levels and spots are saved with their date and served as `fromCache` when there is no signal; the session and pending telemetry events also survive without connection |
| **d. Smart feature** | Recommended level for the arrival time | Home card with `GET /recommendations/level`: arrival time defaults to now + 20 minutes and the driver can change it; the app suggests the level with the lowest predicted occupancy |
| **e. Authentication** | Email/password login with JWT | `BackendAuthService`, `AuthViewModel`, `KeychainSessionStore`, `LoginView`, `RegisterView`, `ProfileView`; backend `/auth/register`, `/auth/login`, `/auth/me`; `sessionExpired` notification on 401 |
| **f. External service** | Moviles-Backend REST API (live data) | `APIClient` and `BackendParkingService`: levels, spots, buildings, predictions, recommended level and nearby lots from the shared backend, so what Android reserves is visible on iOS |

- **Authentication (e):** register, login and logout against our own REST backend. The JWT is stored in the Keychain and the session is restored automatically on launch through `GET /api/v1/auth/me`. In the backend, Nicolas fixed user persistence (registered users were not saved to disk), added `/auth/me` and the optional `name` field, and wrote the automated auth tests.

- **Live data (f) and offline cache (c):** Home loads the level summary from `GET /levels` (and switches to the full-campus view when `campusFull` is true), and the map loads the spots of the selected level from `GET /levels/:code/spots`, refreshing every 5 seconds while it is visible. Each successful response is cached on disk; without signal the app shows the last copy instead of failing.

- **Recommended level (d):** `HomeViewModel` asks `GET /recommendations/level` for the arrival time chosen by the driver (now + 20 minutes by default) and shows the level with the lowest predicted occupancy and its expected percentage.

- **Analytics instrumentation:** besides BQ2, the iOS app sends `map_loaded` (level, duration, success, error type, device model, OS version, platform) for BQ1 and `app_opened` with the session token for BQ3. Telemetry is sent with the token, queued on the device without signal, and retried when the backend answers 429.

- **Sensor (a):** `LocationService` wraps the phone's GPS (CoreLocation). It asks for "When In Use" permission, publishes the live location, and calculates the distance and walking minutes (1.3 m/s) to any coordinate. `ParkedCarStore` saves where the car was parked (coordinates, accuracy, level, spot and time) so Find My Car still works after the app is closed. Since GPS barely works underground, the position is captured when the driver parks or at the entrance, and inside P2/P3 the app shows the last saved position together with the spot code.

**Views implemented (iOS):**

- **LoginView:** email and password sign-in with inline validation, a loading state and error banners mapped from the backend (wrong credentials, no connection).

- **RegisterView:** account creation (name, email, password and confirmation). The button stays disabled until the form is valid and the passwords match.

- **ProfileView:** shows the signed-in user (initials, name, email) and the sign-out button, which clears the Keychain session.

- **HomeView** (with `HomeViewModel`): live level summary from the backend and the recommended-level card with the editable arrival time.

- **ParkingMapView** (with `ParkingMapViewModel`): live spot grid per level, refreshed every 5 seconds while visible, with the walking time of the selected spot.

**Repository and pull requests:**

- iOS repository: https://github.com/nbobadillah/Parkwise
- [PR #2 — Sprint 2 integration (teammates' views)](https://github.com/nbobadillah/Parkwise/pull/2)
- [PR #3 — Backend authentication](https://github.com/nbobadillah/Parkwise/pull/3)
- [PR #4 — GPS location sensor](https://github.com/nbobadillah/Parkwise/pull/4)
- [PR #5 — BQ2 walking time telemetry](https://github.com/nbobadillah/Parkwise/pull/5)
- [PR #6 — Live data: models, parking service with offline cache, live map and recommended level](https://github.com/nbobadillah/Parkwise/pull/6)
- [Moviles-Backend PR #2 — Auth fixes (`/auth/me`, user persistence) and BQ2 walking-time analytics](https://github.com/Andres-acg-source/Moviles-Backend/pull/2)




