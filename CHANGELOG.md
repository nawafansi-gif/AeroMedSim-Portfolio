# Changelog

**Author:** Nawaf AL-Ansi  
**Program:** M.Sc. Aerospace Engineering, TU Braunschweig  
**Last updated:** 2026-05-13

All notable changes to the AeroMedSim project are documented in this file.

This project follows a simple academic versioning approach:

- **v0.x** = development prototypes and technical exploration
- **v1.0** = stable terminal-free Streamlit MVP / portfolio release candidate
- **v1.x** = planned improvements after the first stable version

### **Safety Note**
> AeroMedSim is a training and research prototype only. It is not a certified medical device and is not intended for operational aviation use.

---

## [v1.3.0] — Final Portfolio and Presentation Release

### Release Goal

AeroMedSim v1.3.0 marks the final release of the v1.x line.
The goal of this release is to make the project fully polished, documented,
and presentable for academic review, portfolio use, GitHub, and professional networking.

No changes to the scoring logic or risk model vs. v1.2.0.

### Added
**`docs/technical_report.md`**
Full academic-style technical report covering:
- Abstract and motivation
- Background: in-flight medical emergency literature (Peterson 2013, Martin-Gill 2018, Alves 2025)
- System architecture diagram
- Risk model documentation: formula, thresholds, weights, severity grading, SpO₂ thresholds
- Validation: 18 behavioral unit tests + 20 defined test cases
- EASA AI framework design reference (with explicit disclaimer)
- Scenario table with base scores and literature basis
- Version history, limitations, future work (AeroMedSim-X)
- Full reference list with DOIs

**`README.md`** — Completely updated for v1.3.0:
- Accurate feature table reflecting v1.2.0 + v1.3.0 state
- Updated screenshot references
- Correct version history table (v1.0.0–v1.3.0 + v2.0.0 planned)
- Updated project structure reflecting `pages/` folder
- Corrected literature references (Alves et al. 2025)
- AeroMedSim-X defined as separate future project

### Changed
**`app.py`**
- Version string: `1.2.0` → `1.3.0`
- Page title: `AeroMedSim v1.2.0` → `AeroMedSim v1.3.0`
- Sidebar label: `v1.2.0` → `v1.3.0 · Final Portfolio Release`
- Footer: updated to `AeroMedSim v1.3.0`
- CRLF line endings → LF (fixes Streamlit file-watcher warning on Windows)

**`src/risk_engine.py`**
- Version: `1.2.0` → `1.3.0`
- `VERSION` constant: `"1.2.0"` → `"1.3.0"`
- Cockpit message footer: `AeroMedSim v1.2.0` → `AeroMedSim v1.3.0`
- CRLF → LF line endings fixed

**`src/report_generator.py`**
- Version: `1.2.0` → `1.3.0`
- Report header: `AeroMedSim v1.2.0` → `AeroMedSim v1.3.0`
- CRLF → LF line endings fixed

**`ROADMAP.md`**
- v1.3.0 marked as ✅ Released
- v2.0.0 / AeroMedSim-X explicitly defined as a **separate future research project**,
  not part of the v1.x release line

### Fixed
- Replaced deprecated Streamlit `use_container_width=True` usage where applicable.
- Improved final version consistency across the application interface.
- CRLF line endings in `app.py`, `src/risk_engine.py`, `src/report_generator.py`
  — resolves Streamlit file-watcher warning visible on Windows systems

### Validation
- Existing risk-engine test suite passed successfully.

```text
18 passed / 0 failed / 18 total
```

### Confirmed unchanged

- `src/risk_engine.py` — scoring logic, weights, thresholds: identical to v1.2.0
- `data/scenarios.json` — all 8 scenarios: identical to v1.2.0
- `tests/test_risk_engine.py` — 18 tests: all pass, identical to v1.1.0/v1.2.0
- `pages/2_Science_and_Validation.py` — identical to v1.2.0

### Status
- **AeroMedSim v1.3.0** is the final portfolio and presentation release of the current **AeroMedSim v1.x** project line.

- The project remains a training and research prototype only and is not intended for operational or clinical use.

---

## [v1.2.0] — Scenario and Model Expansion

### Focus
Model realism improvement and scientific transparency.

### Added

**Symptom severity grading** (`src/risk_engine.py`)
- Symptoms are no longer binary (yes/no).
- Each symptom now accepts four levels: `none / mild / moderate / severe`.
- Score contribution = base score × severity multiplier (0.0 / 0.4 / 0.7 / 1.0).
- Backward-compatible: boolean `True` inputs (from existing tests) treated as `"severe"`.
- All 18 existing unit tests continue to pass.

**Altitude-corrected SpO₂ thresholds** (`src/risk_engine.py`, `app.py`)
- At cruise altitude (~6,000–8,000 ft cabin equivalent), SpO₂ drops ~3–4% below sea-level values.
- Source: FAA cabin altitude regulations; fpnotebook.com aviation medicine.
- New thresholds: `<96%` = low, `<93%` = critical (raised 3% vs. sea-level clinical standards).
- Real-time SpO₂ feedback shown in the UI when a value is entered.
- Constants exported as `SPO2_CRITICAL_THRESHOLD` and `SPO2_LOW_THRESHOLD`.

**Science & Validation page** (`pages/2_Science_and_Validation.py`)
- Separate Streamlit page accessible via sidebar navigation.
- Does not change the main simulation in `app.py`.
- Four tabs:
  - Scientific Background: epidemiology with exact references and data
  - Risk Model: scoring tables, severity multipliers, SpO₂ thresholds, base scores
  - EASA Reference: design alignment with disclaimer (not certification)
- Validation:
  - Existing risk-engine test suite passed successfully.
  - 18 live tests rendered in-browser:
  ```text
  18 passed / 0 failed / 18 total
  ```

### Changed
- `app.py` version string: `1.0.0` → `1.2.0`
- `src/risk_engine.py` version string: `1.0.0` → `1.2.0`
- Sidebar updated with v1.2.0 feature summary and SpO₂ threshold info
- Symptom inputs changed from `st.checkbox` to `st.selectbox` with severity levels
- Reset function updated: symptom keys reset to `"none"` instead of `False`
- Cockpit message footer updated to `AeroMedSim v1.2.0`
- Improved explainability of risk drivers and mitigation factors.
- Updated report generation to display symptom severity consistently.

### Literature corrections (carried from v1.1.0 review)
- Corrected source for 77,790 events / 84 airlines / 1.7% diversion rate:
  **Alves PM et al. JAMA Network Open. 2025;8(9):e2533934.**
  DOI: 10.1001/jamanetworkopen.2025.33934
  (Previously incorrectly cited as "Nable et al. 2023")
- EASA Level 1 classification language softened throughout:
  "designed in alignment with Level 1 principles" (design reference only — not certification)

---
## [v1.0.0] — Stable Streamlit MVP

### Release Goal

AeroMedSim v1.0.0 marks the first stable web-based prototype of the project. The goal of this release is to provide a clean, reproducible and presentable simulation workflow for academic review, portfolio use and future technical development.

This version focuses on:

- a complete Streamlit web interface,
- structured in-flight medical emergency simulation,
- transparent rule-based risk scoring,
- explainable risk drivers and mitigations,
- crew checklist support,
- cockpit communication output,
- downloadable simulation reports,
- professional documentation for GitHub and external reviewers.

### Added

- Added Streamlit web application as the main user interface.
- Added scenario-based workflow for in-flight medical emergencies.
- Added patient status input section with:
  - approximate age,
  - gender,
  - consciousness status,
  - breathing status,
  - oxygen saturation,
  - heart rate.
- Added symptom selection for:
  - chest pain,
  - shortness of breath,
  - allergic signs,
  - visible bleeding,
  - severe pain,
  - sweating or pallor.
- Added aviation context input section with:
  - flight phase,
  - night flight indicator,
  - time to destination,
  - time to nearest alternate airport.
- Added onboard resource selection for:
  - AED availability,
  - oxygen availability,
  - medical kit availability,
  - medical volunteer availability.
- Added rule-based risk assessment output with:
  - risk score,
  - risk level,
  - diversion recommendation,
  - risk drivers,
  - mitigations.
- Added risk-driver contribution bar chart for visual explanation of risk score contributions.
- Added scenario-specific crew checklist with completion tracking.
- Added cockpit communication template.
- Added downloadable Markdown report.
- Added downloadable plain-text report.
- Added persistent simulation result handling through Streamlit session state.
- Added reset functionality to clear inputs, results and checklist state.
- Added custom Streamlit theme configuration in `.streamlit/config.toml`.
- Added professional `README.md` for GitHub and portfolio presentation.
- Added `SETUP_GUIDE.md` for installation, execution and troubleshooting.

### Improved

- Improved project structure for easier GitHub publication.
- Improved documentation clarity for academic and industry readers.
- Improved safety disclaimer language.
- Improved separation between user interface, risk engine and report generation.
- Improved readability of risk level cards in both dark and light display contexts.
- Improved checkbox appearance and checklist usability.
- Improved report generation for reviewers and portfolio documentation.

### Current Project Structure

```text
AeroMedSim/
│
├── app.py
├── README.md
├── SETUP_GUIDE.md
├── CHANGELOG.md
├── requirements.txt
│
├── .streamlit/
│   └── config.toml
│
├── data/
│   └── scenarios.json
│
├── docs/
│   └── concept_note.md
│
└── src/
    ├── risk_engine.py
    └── report_generator.py
```

### Validation Status

The current version has been manually tested in the local Streamlit environment. The following workflow is functional:

1. Start the app with `streamlit run app.py`.
2. Select a medical emergency scenario.
3. Enter patient status, symptoms and aviation context.
4. Select onboard resources.
5. Run the simulation.
6. Review simulation results.
7. Complete the crew checklist.
8. Download the cockpit message and reports.
9. Reset the simulation.

### Known Limitations

- The model is rule-based and intentionally simplified.
- The risk score is not clinically validated.
- The scenario database is limited to predefined cases.
- The cockpit message is generated from templates and not airline-specific.
- The project is not connected to real aircraft, medical databases or operational dispatch systems.
- The application is intended for simulation, research and portfolio demonstration only.

---

## [v0.9] — Documentation Expansion

### Added

- Added stronger project documentation structure.
- Added clearer explanation of project motivation, ethics and limitations.
- Added preparation for GitHub presentation.
- Added additional setup guidance for local execution.

### Result

The project became more suitable for external presentation to professors, companies and GitHub visitors.

---

## [v0.8] — Validation Report Generator

### Added

- Added automatic validation report generation.
- Added validation output saved as Markdown.
- Added summary of passed validation cases.
- Added better traceability of validation results.

### Result

The risk engine could be checked against predefined validation cases and documented more systematically.

---

## [v0.7] — Improved Risk Engine and Validation Tests

### Added

- Added simulated validation cases for multiple emergency situations.
- Added validation runner for risk engine testing.
- Added expected minimum risk levels for test cases.

### Improved

- Improved risk scoring logic.
- Improved explainable risk reasons.
- Improved handling of severe risk combinations.

### Result

The project became more testable and more transparent.

---

## [v0.6] — Automatic Simulation Report Generator

### Added

- Added Markdown report generation for simulation runs.
- Added report saving to the `reports/` folder during earlier development.
- Added report sections for scenario, inputs, risk assessment, checklist, cockpit message and disclaimer.

### Result

Each simulation could be documented and reviewed after execution.

---

## [v0.5] — Interactive Terminal Input

### Added

- Added terminal-based user input workflow.
- Added passenger condition input.
- Added symptom input.
- Added aviation context input.
- Added onboard resource input.

### Result

The simulator became interactive instead of using only fixed test data.

---

## [v0.4] — Scenario Selection from JSON

### Added

- Added external scenario data file.
- Added scenario loading from JSON.
- Added selectable medical emergency scenarios.

### Result

The project became easier to extend with new scenarios.

---

## [v0.3] — Crew Checklist and Cockpit Communication Modules

### Added

- Added crew checklist generation.
- Added cockpit communication message generation.
- Added scenario-specific outputs.

### Result

The simulation started to connect risk assessment with operational crew support outputs.

---

## [v0.2] — First Rule-Based Risk Engine

### Added

- Added first transparent risk scoring logic.
- Added basic risk levels.
- Added explainable risk reasons.

### Result

The project gained its first decision-support core.

---

## [v0.1] — Project Concept and Initial Structure

### Added

- Added initial project idea.
- Added project folder structure.
- Added concept note.
- Added first README draft.

### Result

AeroMedSim started as a structured student research and engineering portfolio project.

---

## Planned: [v1.1] — GitHub Portfolio Release

### Planned

- Prepare clean Git repository.
- Add `.gitignore` if not already present.
- Add screenshots for GitHub README.
- Add final repository description and topics.
- Add stable release commit.
- Upload project to GitHub.

---

## Planned: [v1.2] — Extended Documentation and Validation

### Planned

- Add more validation cases.
- Add better scenario documentation.
- Add further explanation of risk-score logic.
- Add optional screenshot-based user guide.
- Add a lightweight testing workflow.

---

## Planned: AeroMedSim-X

### Planned

- Diversion decision-support training.
- Alternate airport comparison.
- Route-based emergency simulation.
- More advanced aviation context modelling.
- Advanced explainable AI or hybrid decision-support modules.
- More structured human factors and crew communication analysis.

---
*AeroMedSim · Nawaf AL-Ansi · M.Sc. Aerospace Engineering · TU Braunschweig · 2026*
