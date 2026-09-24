# Business Questions

## Type 1.

- Map Load Performance and Failure Rate: What is the loading time of the interactive floor map and the rate of failed loads, broken down by device model, OS version and parking level (P1, P2, P3)? Data source: app telemetry and error logs. Rationale: The breakdown by level matters because P2 and P3 are underground and have no signal, so a map that depends on the network fails exactly where the driver needs it.

- Reservation Flow Latency and Crashes: What is the response time of the reservation confirmation and the crash/ANR rate along the reservation flow, broken down by device model and OS version? Data source: app telemetry and error logs. Rationale: Reservation happens under time pressure at the gate, so a slow or crashing confirmation directly makes the driver lose the spot they were promised.

## Type 2.

- Predicted Occupancy by Level: What is the predicted occupancy of each level (P1, P2, P3) in 15-minute time slots for the arrival time the user indicates? Data source: historical check-ins and fulfilled reservations, aggregated by level and slot. Displayed as the main card on the home screen, before the user leaves home. Rationale: Showing forecasted availability on the home screen lets students plan before leaving home, saving them from driving over during peak congestion.

- Walking Time per Spot: What is the walking time from each available spot to the entrance of the user's destination building? Data source: parking floor plan with spot and entrance coordinates, combined with the destination declared by the user. Displayed as a minutes label on each spot card in the search view. Rationale: Displaying walking minutes from a spot to a specific building helps drivers quickly pick a space that fits their class schedule and destination.

- Specialized Spot Availability: What proportion of the time is at least one accessible spot and at least one charging spot free, by time slot and by level? Data source: per-spot occupancy state cross-referenced with spot type from the floor plan. Displayed as an availability indicator inside the accessibility and Electric filters, so the user decides whether to come at all. Rationale: Showing live availability for accessible and EV spots gives these drivers confidence before commuting and prevents wasted trips.

- ⁠Personal Reservation Lead Time: How far in advance should this specific user reserve for the reservation to still be valid on arrival, based on their own history of travel times? Data source: personal history of reservations created, fulfilled and expired, cross-referenced with observed travel times. Displayed as a suggested reservation moment on the reservation screen. Rationale: Recommending when to reserve based on a driver's personal travel history prevents expired bookings and keeps spots from being held unnecessarily.


## Type 3. 

- Reservation Conversion Gap: Among users who check live availability, what percentage completes a reservation, and at which step of the flow does the rest drop off? Data source: navigation events across the reservation funnel. Supports the decision of whether to reduce steps in the flow or relocate it in the interface. Rationale: Tracking where users drop off in the booking process shows us exactly which steps cause friction so we can simplify the screen design.

- Filter Usage Distribution: How many times per month does an active user apply each filter (Available, VIP, Electric, accessible), and what percentage of users has never used one of them? Data source: filter application events per user. Supports the decision of whether to keep the four filters or consolidate them, since a filter nobody touches occupies screen space and code that must be maintained. Rationale: Knowing how often each filter is used helps us remove untouched buttons, keeping the app clean and reducing unnecessary code maintenance.

- ⁠Voice Versus Text Search: What proportion of searches is performed by voice rather than text, and which modality has the higher rate of a result being selected? Data source: search events tagged with modality and outcome. Supports the decision of whether voice search should be kept, improved or removed, since engine noise in an underground level makes the assumption that voice performs better a hypothesis to verify rather than to assume. Rationale: Testing voice search against text in noisy parking garages tells us if voice input is actually helpful or just a feature we should drop.

- Prediction Versus Live-Only Usage: What proportion of sessions rely on the occupancy prediction (checked before leaving home) versus only the live map on arrival, and does predicting change whether the user ends up finding a spot? Data source: session events tagged with prediction view and outcome. Supports the decision of whether to invest further in the forecasting feature or simplify it, since a prediction users ignore is model cost that must be maintained without payoff. Rationale: Seeing if drivers actually rely on predictions helps us decide whether to keep investing in forecasting models or focus purely on live maps.


## Type 4.

- Unmet Demand by Time Slot and Zone: What is the volume of availability queries in which no campus spot was available, segmented by time slot and by the user's origin zone? Data source: availability queries with no positive result, with timestamp and geographic origin. This is quantified unmet demand that no parking operator in the area currently has. It supports negotiating preferential rates with the verified nearby lots the solution already contemplates, and gives the university numerical evidence to justify additional capacity or alternative transport incentives. The insight is delivered aggregated by zone and slot, never at the individual user level, and sharing it with a third party requires explicit consent in the terms and conditions. Rationale: Tracking when campus parking fills up gives the university hard data to negotiate student discounts with nearby private lots and justify transit options.

- Off-Campus Redirect Value: When campus is full, what share of redirected drivers actually parks in a suggested nearby lot, and what is the resulting volume by lot and time slot? Data source: redirect events cross-referenced with subsequent check-ins at partner lots (where integrated) or user-confirmed arrivals. This quantifies the traffic ParkWise sends to each partner lot, giving a basis to negotiate referral agreements or preferential rates. The figure is delivered aggregated by lot and slot, never at the individual level, and sharing it with a partner requires explicit consent in the terms and conditions. Rationale: Measuring how many drivers park at recommended partner lots when campus is full gives us leverage to negotiate formal referral deals and better rates.


## Type *.

- ⁠Reported Versus Verified Occupancy: What is the deviation between the occupancy ParkWise reports and the real occupancy verified at the gates, by level and time slot? Data source: system occupancy state compared against the official gate counts, which we do not yet have. This question is mixed because it is type 1 in that it measures the quality of the data collection mechanism, type 3 in that it decides whether an official source must be integrated or the spots instrumented, and type 2 in that the confidence indicator shown next to every prediction is derived from it. It supports the decision of whether to pursue an agreement with the university for access to the official count, and with what margin of error the prediction is communicated to the user. Rationale: Comparing app data against physical gate counts shows if we need official hardware integration and tells us how accurate our predictions really are.

- Reservation Policy Optimization: Given predicted occupancy and this segment's historical no-show and overstay rates, what reservation-window length and how many held spots per level maximize fulfilled reservations without turning away drivers who arrive on time? Data source: prediction outputs combined with reservation history (created, fulfilled, expired) by level and segment. This question is mixed: type 4 because it turns behavioral data into a policy decision, type 2 because the recommended reservation window is shown to the user, and type 3 because a poor result may mean redesigning or removing open-ended reservations. It supports setting the reservation rules that balance guaranteed spots against lot utilization. Rationale: Analyzing no-shows and overstays helps us set the perfect hold time, ensuring guaranteed spots without leaving empty spaces behind.

# Analytics pipeline

# Architectural Design

## 1. Overall System Architecture

ParkWise is structured around an **Offline-First, Layered Microservices-Oriented Architecture**. The system decouples client-side presentation and offline resilience from backend data processing, machine learning predictions, and external partner integrations.

```mermaid
flowchart TD
    subgraph Client ["Mobile Client (Flutter App)"]
        UI ["Presentation Layer (Views & Widgets)"]
        BLoC ["State Management (BLoC / Cubit)"]
        Domain ["Domain Layer (Use Cases & Entities)"]
        Repo ["Data Layer (Repository Pattern)"]
        LocalStorage [("Local Offline Storage\nHive / Encrypted SharedPrefs")]
    end

    subgraph Backend ["ParkWise Cloud Infrastructure"]
        APIGateway ["API Gateway (Authentication & Rate Limiting)"]
        ParkingService ["Parking & Reservation Microservice"]
        PredictionService ["Occupancy Prediction Engine (Python ML)"]
        AnalyticsService ["Analytics & Operations Service"]
        Database [("Primary Relational DB\nPostgreSQL")]
        Cache [("In-Memory Cache\nRedis")]
    end

    subgraph External ["External Integrations"]
        GateHardware ["Campus Gate Sensors / Camera System"]
        PartnerLots ["Partner Parking Lot APIs"]
    end

    %% Client Internal
    UI --> BLoC
    BLoC --> Domain
    Domain --> Repo
    Repo <--> LocalStorage

    %% Client to Backend
    Repo <==> APIGateway

    %% Backend Internal
    APIGateway --> ParkingService
    APIGateway --> AnalyticsService
    ParkingService <--> Cache
    ParkingService <--> Database
    ParkingService <--> PredictionService
    PredictionService <--> Database

    %% External Connections
    ParkingService <--> GateHardware
    ParkingService <--> PartnerLots

```

## System Components

- Mobile Client (Flutter App): Handles presentation, map rendering (inline SVG), local route calculation, and reactive state management. Designed to operate autonomously when disconnected from the network.

- Local Offline Storage (Hive): Lightweight key-value database storing cached level maps, user preferences, offline reservation tokens, and historical check-in data on the device.

- API Gateway: Entry point for client requests, enforcing JWT authentication, rate limiting, and request routing to backend microservices.

- Parking & Reservation Microservice: Core business logic service handling real-time spot availability, active 15-minute reservations, and campus gate synchronization.

- Occupancy Prediction Engine: Dedicated Python-based service running time-series models to forecast floor-level fullness based on historical data, weather, and university schedules.

- In-Memory Cache (Redis): High-speed cache storing real-time spot counts and atomic reservation locks (SETNX) to prevent double-booking during peak windows.

- Primary Relational DB (PostgreSQL): Persistent storage for user accounts, historical occupancy logs, reservation audits, and partner lot configurations.

- External Integration Gateway: Translates API calls to verified third-party off-campus parking systems and receives hardware signals from campus entrance/exit gates.

## Diagram Rationale

- Decoupling Client and Server via Repositories: The client interacts exclusively with the Data Repository layer, which dynamically decides whether to serve data from local disk or cloud APIs, isolating network instability from the UI.

- Microservice Isolation for ML: Isolating the Prediction Engine from the Reservation Service prevents heavy machine learning computations from blocking latency-sensitive spot bookings.

- In-Memory Caching for Peak Traffic: Redis is placed in front of PostgreSQL to handle high-frequency reads during peak arrival windows (7:30 AM – 9:00 AM), maintaining sub-50ms response times for spot availability

# list of Implemented Features