# Business Questions

## Type 1. Technical System Health

* **Map Load Performance and Failure Rate:** What is the loading time of the interactive floor map and the rate of failed loads, broken down by device model, OS version and parking level (P1, P2, P3)?
  * **Data Source:** App telemetry and error logs.
  * **Rationale:** Underground levels (P2 and P3) have no cell signal, so we measure load times and failure rates to ensure our offline maps load reliably when drivers enter signal dead zones.

* **Reservation Flow Latency and Crashes:** What is the response time of the reservation confirmation and the crash/ANR rate along the reservation flow, broken down by device model and OS version?
  * **Data Source:** App telemetry and error logs.
  * **Rationale:** Booking happens under high pressure at the gate, so tracking app speed and crashes ensures drivers don't lose their spot or block traffic due to a frozen screen.

---

## Type 2. Direct User Experience

* **Predicted Occupancy by Level:** What is the predicted occupancy of each level (P1, P2, P3) in 15-minute time slots for the arrival time the user indicates?
  * **Data Source:** Historical check-ins and fulfilled reservations, aggregated by level and slot. Displayed as the main card on the home screen.
  * **Rationale:** Showing forecasted availability on the home screen lets students plan before leaving home, saving them from driving over during peak congestion.

* **Walking Time per Spot:** What is the walking time from each available spot to the entrance of the user's destination building?
  * **Data Source:** Parking floor plan with spot/entrance coordinates, combined with user destination. Displayed on spot cards in search.
  * **Rationale:** Displaying walking minutes from a spot to a specific building helps drivers quickly pick a space that fits their class schedule and destination.

* **Specialized Spot Availability:** What proportion of the time is at least one accessible spot and at least one charging spot free, by time slot and level?
  * **Data Source:** Per-spot occupancy state cross-referenced with floor plan spot types. Displayed inside filter indicators.
  * **Rationale:** Showing live availability for accessible and EV spots gives these drivers confidence before commuting and prevents wasted trips.

* **Personal Reservation Lead Time:** How far in advance should this specific user reserve for the reservation to still be valid on arrival, based on travel history?
  * **Data Source:** Personal history of created, fulfilled, and expired reservations cross-referenced with transit times.
  * **Rationale:** Recommending when to reserve based on a driver's personal travel history prevents expired bookings and keeps spots from being held unnecessarily.

---

## Type 3. Feature Analysis & Capability Feasibility

* **Reservation Conversion Gap:** Among users who check live availability, what percentage completes a reservation, and at which step do others drop off?
  * **Data Source:** Navigation events across the reservation funnel.
  * **Rationale:** Tracking where users drop off in the booking process shows us exactly which steps cause friction so we can simplify the screen design.

* **Filter Usage Distribution:** How many times per month does an active user apply each filter (Available, VIP, Electric, Accessible), and what percentage has never used one?
  * **Data Source:** Filter application events per user.
  * **Rationale:** Knowing how often each filter is used helps us remove untouched buttons, keeping the app clean and reducing unnecessary code maintenance.

* **Voice Versus Text Search:** What proportion of searches is performed by voice rather than text, and which modality has a higher selection rate?
  * **Data Source:** Search events tagged with modality and outcome.
  * **Rationale:** Testing voice search against text in noisy parking garages tells us if voice input is actually helpful or just a feature we should drop.

* **Prediction Versus Live-Only Usage:** What proportion of sessions rely on occupancy predictions versus only the live map on arrival, and does predicting change spot-finding success?
  * **Data Source:** Session events tagged with prediction view and outcome.
  * **Rationale:** Seeing if drivers actually rely on predictions helps us decide whether to keep investing in forecasting models or focus purely on live maps.

---

## Type 4. Operational & Business Expansion

* **Unmet Demand by Time Slot and Zone:** What is the volume of availability queries in which no campus spot was available, segmented by time slot and origin zone?
  * **Data Source:** Availability queries with no positive result, timestamp, and geographic origin.
  * **Rationale:** Tracking when campus parking fills up gives the university hard data to negotiate student discounts with nearby private lots and justify transit options.

* **Off-Campus Redirect Value:** When campus is full, what share of redirected drivers actually parks in a suggested nearby lot, and what is the resulting volume?
  * **Data Source:** Redirect events cross-referenced with partner lot check-ins or user-confirmed arrivals.
  * **Rationale:** Measuring how many drivers park at recommended partner lots when campus is full gives us leverage to negotiate formal referral deals and better rates.

---

## Type *. Mixed Strategic Alignment

* **Reported Versus Verified Occupancy:** What is the deviation between the occupancy ParkWise reports and real gate-verified occupancy, by level and time slot?
  * **Data Source:** System occupancy state compared against official gate counts.
  * **Rationale:** Comparing app data against physical gate counts shows if we need official hardware integration and tells us how accurate our predictions really are.

* **Reservation Policy Optimization:** What reservation-window length and held-spot count per level maximize fulfilled reservations without turning away punctual drivers?
  * **Data Source:** Prediction outputs combined with reservation history (created, fulfilled, expired).
  * **Rationale:** Analyzing no-shows and overstays helps us set the perfect hold time, ensuring guaranteed spots without leaving empty spaces behind.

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

ParkWise is structured around an **Offline-First, Layered Microservices-Oriented Architecture**. The system decouples client-side presentation and offline resilience from backend data processing, machine learning predictions, and external partner integrations.

```mermaid

flowchart TD
    subgraph Client["Mobile Client - MVVC Pattern"]
        View["View Layer - UI Screens & Widgets"]
        ViewModel["ViewModel Layer - Presentation State & Observables"]
        Controller["Controller Layer - Business Logic & Flow Coordinator"]
        Model["Model Layer - Entities & Repositories"]
        LocalStorage[("Local Storage - Hive Cache")]
    end

    subgraph Backend["ParkWise Backend Infrastructure (MVVC)"]
        APIGateway["API Gateway - Router / Auth Controller"]
        ParkingController["Parking & Reservation Controller"]
        PredictionController["Occupancy Prediction Controller"]
        AnalyticsController["Analytics & Operations Controller"]
        Database[("Primary DB - PostgreSQL")]
        Cache[("In-Memory Cache - Redis")]
    end

    subgraph External["External Integrations"]
        GateHardware["Campus Gate Sensors"]
        PartnerLots["Partner Parking APIs"]
    end

    %% Client MVVC Flow
    View --> ViewModel
    ViewModel --> Controller
    Controller --> Model
    Model <--> LocalStorage

    %% Client-Backend Interfacing
    Controller <--> APIGateway

    %% Backend Controller Routing
    APIGateway --> ParkingController
    APIGateway --> AnalyticsController
    APIGateway --> PredictionController
    ParkingController <--> Cache
    ParkingController <--> Database
    PredictionController <--> Database

    %% External
    ParkingController <--> GateHardware
    ParkingController <--> PartnerLots
```

### System Components

- Mobile Client (Flutter App): Handles presentation, map rendering (inline SVG), local route calculation, and reactive state management. Designed to operate autonomously when disconnected from the network.

- Local Offline Storage (Hive): Lightweight key-value database storing cached level maps, user preferences, offline reservation tokens, and historical check-in data on the device.

- API Gateway: Entry point for client requests, enforcing JWT authentication, rate limiting, and request routing to backend microservices.

- Parking & Reservation Microservice: Core business logic service handling real-time spot availability, active 15-minute reservations, and campus gate synchronization.

- Occupancy Prediction Engine: Dedicated Python-based service running time-series models to forecast floor-level fullness based on historical data, weather, and university schedules.

- In-Memory Cache (Redis): High-speed cache storing real-time spot counts and atomic reservation locks (SETNX) to prevent double-booking during peak windows.

- Primary Relational DB (PostgreSQL): Persistent storage for user accounts, historical occupancy logs, reservation audits, and partner lot configurations.

- External Integration Gateway: Translates API calls to verified third-party off-campus parking systems and receives hardware signals from campus entrance/exit gates.

### Diagram Rationale

- Decoupling Client and Server via Repositories: The client interacts exclusively with the Data Repository layer, which dynamically decides whether to serve data from local disk or cloud APIs, isolating network instability from the UI.

- Microservice Isolation for ML: Isolating the Prediction Engine from the Reservation Service prevents heavy machine learning computations from blocking latency-sensitive spot bookings.

- In-Memory Caching for Peak Traffic: Redis is placed in front of PostgreSQL to handle high-frequency reads during peak arrival windows (7:30 AM – 9:00 AM), maintaining sub-50ms response times for spot availability

## 2. Component Interaction & Communication
Components communicate synchronously via HTTPS/REST during online transactions and failover asynchronously to Local Caching during subterranean network loss.

### A. Live Occupancy & Offline Fallback Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant UI as Flutter View
    participant BLoC as State Manager
    participant Repo as Data Repository
    participant Local as Local Storage (Hive)
    participant API as API Gateway / Backend

    Driver->>UI: Opens Level Map (e.g., Level P2)
    UI->>BLoC: FetchLevelMap(levelId="P2")
    BLoC->>Repo: getLevelData("P2")
    
    alt Device is Online
        Repo->>API: GET /api/v1/levels/P2/occupancy
        alt Network Request Successful
            API-->>Repo: 200 OK (Live Spot Status JSON)
            Repo->>Local: Cache latest map & spot state
            Repo-->>BLoC: Return Live Data
            BLoC-->>UI: Render Map (Green/Red Spots)
        else Network Timeout / Underground Signal Loss
            API--xRepo: Connection Failed / Timeout
            Repo->>Local: Fetch Cached Level P2 Data
            Local-->>Repo: Return Stale Cache + Timestamp
            Repo-->>BLoC: Return Cached Data (IsOffline = true)
            BLoC-->>UI: Render Offline Banner & Cached Map
        end
    else Device is Offline
        Repo->>Local: Fetch Cached Level P2 Data
        Local-->>Repo: Return Stale Cache + Timestamp
        Repo-->>BLoC: Return Cached Data (IsOffline = true)
        BLoC-->>UI: Render Offline Banner & Cached Map
    end
```

**Diagram Rationale**

- Circuit-Breaking Timeout: The repository executes a strict 1.5-second timeout on network requests. If unfulfilled in underground levels (P2/P3), it immediately falls back to local storage rather than freezing the screen.

- Transparent Cache Refresh: Every successful online request silently overwrites local Hive storage, keeping offline fallback data up to date without requiring manual sync triggers from the user.

### B. Spot Reservation Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant UI as Map / Reserve View
    participant BLoC as Reservation BLoC
    participant Repo as Reservation Repository
    participant API as Backend Service
    participant Redis as Redis Cache
    participant DB as PostgreSQL DB

    Driver->>UI: Selects Spot "A-42" & Taps "Reserve"
    UI->>BLoC: SubmitReservation(spotId="A-42")
    BLoC->>Repo: createReservation("A-42")
    Repo->>API: POST /api/v1/reservations {spotId: "A-42"}
    
    API->>Redis: SETNX lock:spot:A-42 (15-min TTL)
    alt Lock Acquired (Spot Free)
        Redis-->>API: Lock Success
        API->>DB: Persist Reservation Record
        DB-->>API: Transaction Committed
        API-->>Repo: 201 Created (Reservation Token + Expiry)
        Repo->>Repo: Start Local Countdown Timer
        Repo-->>BLoC: Reservation Confirmed State
        BLoC-->>UI: Display Active Reservation Screen & Timer
    else Lock Failed (Spot Already Taken)
        Redis-->>API: Lock Denied
        API-->>Repo: 409 Conflict ("Spot Occupied")
        Repo-->>BLoC: Reservation Error State
        BLoC-->>UI: Show Alert ("Spot taken, select another")
    end
```

**Diagram Rationale**

- Atomic Locking with Redis (SETNX): Prevents race conditions when multiple drivers attempt to reserve the same spot simultaneously. The lock automatically expires after 15 minutes if unfulfilled.

- Server-Driven Time Expiration: The backend returns an absolute expiration timestamp (expires_at), which the client uses to drive its local countdown display. This avoids time drift caused by unsynchronized device clocks.


## 3. Design Patterns and Architectural Tactics

To maintain responsiveness, availability, and modularity across the system, each member of the development team is responsible for implementing one architectural tactic and one software design pattern.

Team Implementation Matrix
Team Member | Architectural Tactic | Software Design Pattern | Implementation Responsibility & Target Module
-- | -- | -- | --
Member 1 | Availability: Offline-First & Graceful Degradation | Repository Pattern | Manages local storage (Hive), subterranean caching for levels P2/P3, and network failure fallback logic in the Flutter Data Layer.
Member 2 | Maintainability: Layered Architecture (Clean Architecture) | Observer Pattern | Manages reactive state binding via BLoC/Cubit streams, updating map grids and countdown timers in real time without UI coupling.
Member 3 | Performance & Modularity: Extensible Filtering | Strategy Pattern | Implements the Smart Search engine (Available, VIP, EV, Accessible) and dynamic off-campus redirect ranking rules.
Member 4 | Security & Interoperability: Access Control & External API Translation | Adapter Pattern | Converts third-party partner lot APIs and campus gate sensor protocols into standardized domain models, managing JWT auth checks.
Member 5 | Scalability & Concurrency: Concurrency Control & High Throughput | Factory Pattern | Manages Redis cache connections, atomic reservation lock creation (SETNX), and database connection pooling to prevent double-booking.
Member 6 | Reliability & Fault Tolerance: Failure Isolation | Circuit Breaker Pattern | Implements network timeout triggers, subterranean fallback routing, and error logging across API client calls.

### Detailed Implementation Responsibilities

**Member 1 — Availability & Offline Resilience**

- Architectural Tactic: Offline-First & Graceful Degradation. Guarantees that loss of cellular coverage in deep underground levels (P2/P3) does not crash the application or prevent map rendering.

- Design Pattern: Repository Pattern. Abstracts remote APIs and local disk storage behind a single interface (IParkingRepository), executing network failovers transparently.

- Rationale: Decoupling data access from the UI ensures the presentation layer remains completely agnostic to network conditions.

**Member 2 — Maintainability & Reactive State**

- Architectural Tactic: Layered Architecture (Clean Architecture). Enforces clear separation between Presentation, Domain, and Data layers to facilitate unit testing and UI iterations.

- Design Pattern: Observer Pattern (via BLoC / Streams). UI components subscribe to state streams emitted by business logic controllers, automatically re-rendering upon data updates.

- Rationale: Eliminates tight coupling between UI widgets and background business logic, keeping components modular and easily testable.

**Member 3 — Performance & Extensible Search**

- Architectural Tactic: Modularity & Microservices Isolation. Ensures search filtering and ranking logic run independently of reservation state management.

- Design Pattern: Strategy Pattern. Encapsulates filtering algorithms (EVFilterStrategy, AccessibilityFilterStrategy, ProximityFilterStrategy) behind a common interface.

- Rationale: Allows new filtering rules or ranking algorithms to be added without modifying existing UI search code or risking regression bugs.

**Member 4 — Security & Integration Flexibility**

- Architectural Tactic: Interoperability & Security Isolation. Shields internal domain logic from breaking changes in third-party partner lot APIs.

- Design Pattern: Adapter Pattern. Converts heterogeneous payloads from external APIs and gate hardware into standardized internal models (ParkingLot, SpotStatus).

- Rationale: Prevents external schema changes from cascading into the client application codebase.

**Member 5 — Scalability & High-Throughput Concurrency**

- Architectural Tactic: Scalability & Concurrency Control. Handles high transaction volume during morning arrival spikes without data corruption or double-booking.

- Design Pattern: Factory Pattern. Instantiates atomic Redis locking mechanisms and database transaction instances on demand.

- Rationale: Centralizes resource creation logic to enforce consistent concurrency rules across all booking transactions.

**Member 6 — Reliability & Fault Tolerance**

- Architectural Tactic: Fault Tolerance & Failure Isolation. Prevents network timeouts from hanging the user interface or cascading across backend microservices.

- Design Pattern: Circuit Breaker Pattern. Wraps outbound HTTP calls in a stateful monitor that automatically trips upon consecutive network errors, immediately redirecting traffic to local fallback logic.

- Rationale: Protects the user experience by failing fast and serving cached content rather than leaving the app unresponsive in bad network environments.

# list of Implemented Features