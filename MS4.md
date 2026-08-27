# Problem Description

It's well known that Los Andes University's parking lots are limited, all potential users (specially students), have to make long lines and wait tens of minutes for being able to park inside the only parking lot that this institution has. One of the biggest problems is not knowing when a parking lot is free, if they are full or what's the approximate time in line for getting a place to park. Knowing the actual situation, if the potential users of the parking lot could get real time information about the parking lot state, statistics about it or even make a reservation, lots of problems related with it could be solved.

# Solution Description

## What ParkWise is

**ParkWise** is the mobile solution that came out on top of our Impact vs Viability matrix: an **information system with occupancy prediction and spot reservation** for the parking facilities of Universidad de los Andes and the surrounding area. Instead of driving to campus hoping a spot is free, the driver opens the app and sees, in real time, how many spaces are available on each level, gets a prediction of how full the lot will be at their arrival time, and is guided to the nearest free spot.

The core idea is to remove the uncertainty that turns a five‑minute arrival into a twenty‑minute problem. Every screen is built around one question the user has every morning: *"where can I park right now, and how do I get there?"*

## How it solves the problem

The problem we picked was the **lack of parking spots at the university and the time and stress it costs students who drive every day**. ParkWise attacks each pain point identified in the personas and empathy maps:

| Pain point | How ParkWise addresses it |
| --- | --- |
| Lack of parking spots / not knowing if there is space | Real‑time availability per level, zone and individual spot, updated live. |
| Long waiting times and circling around | Navigation straight to the nearest free spot, so the driver stops guessing. |
| Arriving late because of traffic + waiting | Occupancy **prediction**: the user checks availability *before leaving home* and can plan the departure time. |
| Lack of security when parking outside campus | The system also surfaces availability in nearby verified lots, with walk‑time, instead of parking on the street. |
| Accessibility for reduced‑mobility users | Filters let the user find accessible spots close to the entrance. |
| Electric‑vehicle drivers | An **Electric** filter shows spots with charging, so EV users don't waste time. |

## Key features (smart features)

- **Live availability dashboard** – total free spaces and a capacity bar for the whole lot, plus a breakdown by level.
- **Occupancy prediction** – estimates how full each level will be at a chosen time, so the user decides *when* and *where* to go before driving.
- **Spot‑level map** – a visual layout of each floor where free spots are green and occupied ones are red, with the user's live position.
- **Guided navigation** – a route to the closest available spot, with an estimated walking distance from the spot to the entrance.
- **Smart filters** – *Available*, *VIP*, *Electric* (and accessible) so each user type finds exactly the spot they need.
- **Reservation** – hold a specific spot for a short window so it is guaranteed on arrival.
- **Search** – find a zone, floor or specific spot by text or voice.

## Prototype walkthrough
The current prototype ("ParkWise") demonstrates the three main flows of the app:

**1. Overview / home.** The entry screen shows the live status of the main lot: *Total Available 142 / 500* with a capacity bar, followed by the list of levels (P1 – Ground Floor / Premium Access, P2 – Underground 1 / Standard, P3 – Underground 2 / Long-term), each with its own free-spot count and a color cue (red when a level is nearly full, green when there is plenty of space). This gives the driver an at-a-glance decision in one second.

![Overview](https://github.com/Andres-acg-source/Moviles/blob/0f3832a9e0fc0e69f010ecb7f375779506bc7379/MS2/Prototype/preview-2.webp)

**2. Level map.** Selecting a level (e.g. *Level P1 – North Terminal*) opens a visual map of that floor. Each spot (A1–A3, C1–C3, B1–B4) is drawn as a tile: **green = available, red = occupied**. A bar summarizes the level (*35 Available / 85 Occupied*), a G / P1 / P2 selector switches floors, and a live marker shows where the driver is, with dashed guide lines toward the spots. This is where the user picks and navigates to a concrete spot.

![Level map](https://github.com/Andres-acg-source/Moviles/blob/0f3832a9e0fc0e69f010ecb7f375779506bc7379/MS2/Prototype/preview.webp)

**3. Search & filter.** The search view lets the user type or dictate a zone, floor or spot, and filter by *All / Available / VIP / Electric*. Results are shown as cards (e.g. *A-42 · Zone A · L2 · Standard · 2 min walk · LIBRE*), each with a **GO** action to start navigation; full spots are clearly marked and disabled. This flow supports users who know what kind of spot they want (closest, VIP, electric) and want the best match fast.

![Search](https://github.com/Andres-acg-source/Moviles/blob/0f3832a9e0fc0e69f010ecb7f375779506bc7379/MS2/Prototype/preview-3.webp)
## How the solution maps to our personas

| Persona | What ParkWise gives them |
| --- | --- |
| Student who can't get a spot and parks around campus | Nearby verified‑lot availability with walk‑time, avoiding unsafe street parking. |
| Student who drives to university every day | Prediction + reservation + navigation to arrive on time without circling. |
| Student with reduced mobility | Filter for accessible spots close to the entrance. |
| Occasional / off‑peak student | Real‑time availability removes the need to learn the lot's dynamics; walk‑time helps them plan. |
| Everyday EV student | *Electric* filter to locate spots with charging quickly. |

## Why this solution

As documented in the decision process, *Information system with prediction and reservation* scored highest on both **user impact** and **implementation viability** in the Impact vs Viability matrix. It directly relieves the strongest pains (uncertainty, waiting, arriving late) while remaining technically feasible to build as a mobile app, and it avoids the drawbacks of the discarded options (physical LED boards, multi‑story construction, carpooling platforms) that were either already tried, too costly, or didn't actually solve the parking‑availability problem.


# Analytics Persona

# Problems-Alternative-Solutions (PAS)

# Context Canvas

# Business Questions

# VD Map