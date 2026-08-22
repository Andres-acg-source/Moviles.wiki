# Brainstorming process

![Brainstorming](https://github.com/Andres-acg-source/Moviles/blob/a392001a5c797321aee79e1a2b40a4e28bb13bf8/MS3/Brainstorming/Brainstorming_2026-08-22_02-51-31.png)

# Decision process 

The decision process was made after evaluating many different options produced by the brainstorming process.
As a group, we took into consideration different criterias but concluded that using the Impact vs Viability Matrix was the best solution.
By using this method we evaluated two main metrics, how easy it was to build the solution (viability) and how big was the pain (impact), this allowed us to select and take decisions based on the options provided by the brainstorming process. 

* **Y-Axis: USER IMPACT (1 to 5):** Evaluates how effectively the idea solves key user pain points.
* **X-Axis: IMPLEMENTATION VIABILITY (1 to 5):** Evaluates technical simplicity, lower cost, and deployment speed.

### Decision Matrix Graph

```mermaid
quadrantChart
    title Impact vs Viability Matrix
    x-axis Low Viability 1 --> High Viability 5
    y-axis Low Impact 1 --> High Impact 5
    quadrant-1 Resource Intensive
    quadrant-2 Strategic Winners
    quadrant-3 Discarded
    quadrant-4 Quick Wins
    "Info System with Prediction": [0.82, 0.92]
    "Reduced Mobility Module": [0.92, 0.78]
    "Multi Story Building": [0.12, 0.92]
    "IoT Sensors per Spot": [0.32, 0.78]
    "P2P Driveway Rental": [0.22, 0.62]
    "Carpooling Platform": [0.58, 0.52]
    "Physical LED Gate Board": [0.42, 0.58]
    "Valet Parking Service": [0.25, 0.45]
    "Static Digital Map": [0.90, 0.22]
    "Student Chat Forum": [0.72, 0.35]
    "Manual Paper Tokens": [0.42, 0.18]
    "Dynamic Surge Pricing": [0.18, 0.12]
```
Thanks to this method, we concluded that the best option was an Information system with prediction and reservation since it scored the highest in our matrix and after discarding some other options that we discovered already existed and still weren't the solution for the problem, such as the LED display of available spots, multistory parking facility and some kind of carpooling platform.

# Empathy maps

## 1. Students who don't get a parking spot in university and have to park somewhere around

![Empathy Map 1](https://github.com/Andres-acg-source/Moviles/blob/6d27b1c99d7e699358095950bfd48f5ba14ca5a6/MS3/Empathy_Maps/Empathy%20map_2026-08-21_22-43-14.png)

## 2. Students who go by car everyday to university

![Empathy Map 2](https://github.com/Andres-acg-source/Moviles/blob/6d27b1c99d7e699358095950bfd48f5ba14ca5a6/MS3/Empathy_Maps/WhatsApp%20Image%202026-08-21%20at%2015.04.44.jpeg)

## 3. Students with reduced mobility who need an accessible spot close to the entrance
<img width="834" height="1026" alt="Empathy Map 3" src="https://github.com/user-attachments/assets/9a78df07-0ccd-4ef7-ae3e-90218b2b2d85" />

## 4. Student who goes to university occasionally, and sometimes during off-peak hours.

![Empathy Map 4](https://github.com/Andres-acg-source/Moviles/blob/8c0f8aed5726fc270dc0c9af3e0db919543a783b/MS3/Empathy_Maps/Empathy%20map.png)

## 5. Student who goes to university everyday on electric vehicle

![](https://github.com/Andres-acg-source/Moviles/blob/main/MS3/Empathy_Maps/ev.jpeg)

# Personas

![Persona 1](https://github.com/Andres-acg-source/Moviles/blob/6d27b1c99d7e699358095950bfd48f5ba14ca5a6/MS3/Personas/Persona.drawio.png)

# Description of solution

<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Description of solution</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">What ParkWise is</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>ParkWise</strong><span class="Apple-converted-space"> </span>is the mobile solution that came out on top of our Impact vs Viability matrix: an<span class="Apple-converted-space"> </span><strong>information system with occupancy prediction and spot reservation</strong><span class="Apple-converted-space"> </span>for the parking facilities of Universidad de los Andes and the surrounding area. Instead of driving to campus hoping a spot is free, the driver opens the app and sees, in real time, how many spaces are available on each level, gets a prediction of how full the lot will be at their arrival time, and is guided to the nearest free spot.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The core idea is to remove the uncertainty that turns a five‑minute arrival into a twenty‑minute problem. Every screen is built around one question the user has every morning:<span class="Apple-converted-space"> </span><em>"where can I park right now, and how do I get there?"</em></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">How it solves the problem</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The problem we picked was the<span class="Apple-converted-space"> </span><strong>lack of parking spots at the university and the time and stress it costs students who drive every day</strong>. ParkWise attacks each pain point identified in the personas and empathy maps:</p>
Pain point | How ParkWise addresses it
-- | --
Lack of parking spots / not knowing if there is space | Real‑time availability per level, zone and individual spot, updated live.
Long waiting times and circling around | Navigation straight to the nearest free spot, so the driver stops guessing.
Arriving late because of traffic + waiting | Occupancy prediction: the user checks availability before leaving home and can plan the departure time.
Lack of security when parking outside campus | The system also surfaces availability in nearby verified lots, with walk‑time, instead of parking on the street.
Accessibility for reduced‑mobility users | Filters let the user find accessible spots close to the entrance.
Electric‑vehicle drivers | An Electric filter shows spots with charging, so EV users don't waste time.

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Why this solution</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">As documented in the decision process,<span class="Apple-converted-space"> </span><em>Information system with prediction and reservation</em><span class="Apple-converted-space"> </span>scored highest on both<span class="Apple-converted-space"> </span><strong>user impact</strong><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><strong>implementation viability</strong><span class="Apple-converted-space"> </span>in the Impact vs Viability matrix. It directly relieves the strongest pains (uncertainty, waiting, arriving late) while remaining technically feasible to build as a mobile app, and it avoids the drawbacks of the discarded options (physical LED boards, multi‑story construction, carpooling platforms) that were either already tried, too costly, or didn't actually solve the parking‑availability problem.</p>