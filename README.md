# CorroGuard

**An interactive educational platform for exploring corrosion behaviour, risk factors and prevention strategies.**

CorroGuard brings together introductory corrosion concepts and browser-based tools to help learners explore how material choice and environmental conditions can influence corrosion.

## Features

- **Corrosion risk explorer** — adjust material and environmental inputs such as temperature, humidity, pH and salinity to view a relative educational risk score.
- **Corrosion rate estimator** — explore a mass-loss-based corrosion-rate calculation using metal weight and measurement inputs.
- **Metal reference library** — compare information for common metals and alloys, including iron, carbon steel, aluminium, copper, stainless steels, zinc and titanium.
- **Metal compatibility checker** — explore potential galvanic compatibility between selected material pairs.
- **Virtual experiments** — interactive demonstrations covering rusting, salt exposure and galvanic corrosion.
- **Prevention guidance** — explore protective coatings and corrosion-control approaches.
- **Learning resources** — corrosion types, case studies, environmental impact content and an interactive knowledge quiz.
- **Theme support** — light/dark appearance preference.

## Technology

- HTML, CSS and vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) for charts
- [jsPDF](https://github.com/parallax/jsPDF) for PDF generation

## Run locally

The project is a static front-end application. From the repository root, run:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

An internet connection is required for the externally hosted libraries referenced by the page.

## Important note about calculations

The interactive risk score uses a simplified, weighted educational model and material factors defined in the project code. It is **not** a validated corrosion prediction standard, inspection result or engineering design tool. The estimator and compatibility outputs are intended for learning and preliminary exploration only. Real corrosion behaviour depends on material grade, exposure conditions, geometry, surface state and many other factors; engineering decisions require appropriate standards, measurements and expert assessment.

## Project

Repository: [kkjagdeep-prog/CorroGuard](https://github.com/kkjagdeep-prog/CorroGuard)
