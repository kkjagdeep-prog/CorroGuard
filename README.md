# CorroGuard

**An interactive learning tool for exploring corrosion behaviour, material selection and prevention.**

CorroGuard combines introductory corrosion science with browser-based calculators, reference information and simplified virtual experiments. It is designed for learning and preliminary exploration—not for certifying materials, predicting service life or making engineering decisions.

## What you can explore

- **Environmental risk explorer** — change material, temperature, relative humidity, pH and salt-exposure inputs to see how the project's illustrative score responds.
- **Mass-loss rate calculator** — calculate an average mass-loss rate from initial and final sample mass, exposed area and exposure time.
- **Material reference library** — browse 11 example metals and alloys, from iron and carbon steel to stainless steels, aluminium, copper, zinc and titanium.
- **Galvanic compatibility guide** — explore selected dissimilar-metal combinations and practical precautions.
- **Virtual experiments** — adjust inputs in simplified rusting, salt-exposure and galvanic-corrosion demonstrations.
- **Prevention and learning sections** — review coating approaches, corrosion types, case studies, environmental context and a knowledge quiz.
- **Theme preference** — switch between light and dark appearance.

## How it is built

This is a static front-end project using plain HTML, CSS and JavaScript.

- `index.html` contains the page structure, navigation, calculator fields, material information, learning sections and experiment interface.
- `style.css` contains the responsive layout, component styling and light/dark theme variables.
- `script.js` contains the interactive behaviour: risk-score calculation, recommendations, galvanic-pair guidance, mass-loss calculation, virtual experiments, charts, quiz interactions and PDF export.
- Chart.js is loaded from a CDN for chart rendering.
- jsPDF is loaded from a CDN for the PDF export feature.

There is no application server or database in this repository. The main learning tools run in the browser. An internet connection is needed to load the externally hosted libraries.

## Run locally

From the repository root, start a local web server:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

## Understanding the calculations

### Environmental risk explorer

The displayed 0–100 score is a **project-defined illustrative index**, not a corrosion rate or probability. The current code combines four normalised input scores:

| Input | Weight |
| --- | ---: |
| Relative humidity | 35% |
| Temperature (scaled from the selected 0–60 °C range) | 20% |
| Salt exposure | 30% |
| Absolute pH distance from 7 (scaled against 7) | 15% |

The combined environmental score is multiplied by a fixed factor assigned to the selected material and rounded to an integer. Those material factors and weights are demonstration assumptions in the source code; they are not derived from a documented experimental dataset or a recognised corrosion prediction standard. The low/moderate/high labels describe score bands in this model only.

### Mass-loss rate calculator

The calculator uses:

`Mass loss rate = (initial mass − final mass) ÷ (exposed area × exposure time)`

With the current input units, the output is **g/cm²/hour**. This is an average mass-loss rate from the values entered. It is not a penetration rate such as mm/year; converting to penetration rate would require additional material-density and unit-conversion steps. Reliable laboratory results also depend on specimen preparation, cleaning procedure, exposed-area definition, measurement precision and test conditions.

### Galvanic guide and virtual experiments

The galvanic guide uses a small set of authored material-pair explanations. It is not a complete galvanic series database. Actual galvanic behaviour depends on the specific alloy, surface/passive-film condition, electrolyte, temperature, electrical continuity and relative exposed areas.

The rusting and salt-exposure experiments use simple weighted scores to demonstrate relationships between selected inputs. They are visual learning aids, not kinetic models or measured laboratory outcomes. The galvanic experiment checks basic conditions such as dissimilar materials, electrical contact and electrolyte presence; it does not calculate a galvanic current or corrosion rate.

## Known limitations

- The environmental score uses fixed weights and material multipliers that have not been calibrated or validated against laboratory or field measurements.
- The material compatibility guide covers selected pairs only; absence of a pair from the guide does not mean the combination is safe.
- The virtual experiments simplify complex electrochemical processes and should not be interpreted quantitatively.
- The rate calculator reports mass loss per area per hour, not a standardised penetration rate or remaining service life.
- Chart.js and jsPDF are loaded from third-party CDNs, so those features may not load when the browser is offline or the CDN is unavailable.
- The project has not yet completed a documented end-to-end test pass across desktop and mobile browsers.

## Safety and scope

CorroGuard is an educational project. Its scores, suggestions, material descriptions and experiment outputs are not substitutes for material datasheets, applicable standards, laboratory testing, inspection or qualified engineering assessment. Do not use the outputs alone to select materials or coatings for safety-critical equipment or infrastructure.

## Repository

[kkjagdeep-prog/CorroGuard](https://github.com/kkjagdeep-prog/CorroGuard)
