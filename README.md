# 🚨 AeroMedSim v1.3.0

**AI-supported simulation and decision-support prototype for in-flight medical emergencies**

AeroMedSim is a Python/Streamlit research and portfolio project that simulates medical emergencies on board commercial aircraft and translates passenger status, symptoms, aviation context and available onboard resources into a transparent, rule-based risk assessment.

## Current Release

**Current version:** AeroMedSim v1.3.0  
**Release type:** Final portfolio and presentation release  
**Status:** Training and research prototype only

AeroMedSim v1.3.0 represents the final polished release of the current AeroMedSim v1.x project line.  
It combines the interactive Streamlit simulation interface, severity-aware risk scoring, explainable risk drivers, cockpit communication templates, downloadable reports and a dedicated Science and Validation page.

## Safety Disclaimer

> ⚠️ **Training and research prototype only**  
> AeroMedSim is **not** a certified medical device, **not** an operational aviation system and **not** a substitute for professional medical judgement, airline procedures, cabin crew training, flight crew decision-making or ground medical support.
> All decisions in real aviation operations remain with trained crew, airline procedures and qualified medical professionals.

---

## Version History

| Version | Focus | Description |
|---|---|---|
| v1.0.0 | Initial Stable Release | First stable Streamlit MVP with scenario selection, risk assessment, cockpit communication and report generation. |
| v1.1.0 | Scientific Foundation and Validation Upgrade | Added scientific background, risk model documentation, requirements specification, validation matrix and project roadmap. |
| v1.2.0 | Scenario and Model Expansion | Added symptom severity grading, severity-aware scoring, cabin-altitude-aware SpO₂ handling, Science and Validation page and improved reports. |
| v1.3.0 | Final Portfolio and Presentation Release | Final polish release for academic, portfolio and professional presentation, including improved version consistency and final documentation structure. |

---

## Application Screenshots

The screenshots below show the final AeroMedSim v1.3.0 Streamlit interface, including scenario selection, patient status, symptom severity grading, aviation context, explainable risk assessment, cockpit communication, report generation and the Science and Validation page.

### 1. Home and Scenario Selection

![AeroMedSim home and scenario selection](docs/screenshots/01_home.png)

### 2. Patient Status and Symptom Severity

![Patient status and symptom severity grading](docs/screenshots/02_patient_status.png)

### 3. Aviation Context and Onboard Resources

![Aviation context and onboard resources](docs/screenshots/03_aviation_context.png)

### 4. Simulation Results – Risk Overview

![Simulation results and risk overview](docs/screenshots/04_simulation_results_01.png)

### 5. Simulation Results – Risk Drivers and Explanation

![Risk driver contribution and explanation](docs/screenshots/05_simulation_results_02.png)

### 6. Cockpit Communication Template

![Cockpit communication template](docs/screenshots/06_Cockpit_Communication_Template.png)

### 7. Simulation Report Output

![Simulation report output](docs/screenshots/07_Simulation_Report.png)

### 8. Science and Validation Page

![Science and validation page](docs/screenshots/08_science_validation_page.png)

---

## 1. Project Motivation

Medical events during flight are safety-critical situations. Cabin crew and flight crew must collect incomplete information quickly, communicate clearly, evaluate the severity of the event and decide whether continued monitoring, ground medical contact or diversion planning is required.

AeroMedSim was developed to explore how a transparent software prototype can support this type of training and research scenario. The project focuses on the interface between:

- **aviation safety** and operational decision-making,
- **human factors** and structured crew communication,
- **medical emergency simulation** in the cabin environment,
- **explainable decision support** instead of black-box automation,
- **engineering documentation** suitable for academic and industry review.

The system is designed according to the **Human-in-the-Loop** principle: AI informs,
humans decide. Its design is conceptually aligned with the principles described for
Level 1 AI systems in the EASA AI Roadmap 2.0 (2023).

> AeroMedSim has not been assessed or classified by EASA. The EASA reference describes  
> design intent only — not regulatory compliance or certification.

---

## 2. Project Overview

AeroMedSim v1.0 provides a terminal-free web interface for running simulated in-flight medical emergency cases. The application guides the user through three main input steps:

1. **Medical scenario selection**
2. **Patient status and symptoms**
3. **Aviation context and available onboard resources**

After running the simulation, the app generates:

- a risk score from 0 to 100,
- a color-coded risk level,
- an operational recommendation,
- explainable risk drivers and mitigations,
- a professional risk-driver contribution bar chart,
- a scenario-specific crew checklist,
- a cockpit communication template,
- downloadable Markdown and plain-text reports.

---

## 3. Author

**Nawaf AL-Ansi**  
M.Sc. Aerospace Engineering / Luft- und Raumfahrttechnik  
Technische Universität Braunschweig  
Background: Mechanical Engineering, Hochschule Bremen

This project is intended as an academic learning project and an engineering portfolio project for aerospace, aviation safety, MRO, human factors and decision-support related applications.

---

## 4. Key Features

### 4.1 Streamlit Web Interface

The project provides a clean Streamlit-based web application with a structured workflow, a persistent sidebar, dark theme configuration and visually clear input sections.

### 4.2 Scenario-Based Medical Emergency Simulation

The user can choose from predefined in-flight medical emergency scenarios stored in `data/scenarios.json`. Each scenario includes metadata such as name, icon, base risk score, typical symptoms, red flags and a scenario-specific crew checklist.

### 4.3 Patient Status Input

The app collects relevant passenger information, including approximate age, gender, consciousness, breathing status, oxygen saturation, heart rate and symptoms, Altitude-corrected SpO₂ (Cabin-pressure adjusted thresholds (<96% low, <93% critical)).

### 4.4 Aviation Context Input

The app includes aviation-specific context, such as flight phase, night flight condition, time to destination and time to nearest alternate airport.

### 4.5 Onboard Resource Modelling

The model considers available mitigations such as oxygen, AED, medical kit and medical volunteer on board.

### 4.6 Rule-Based Risk Engine

The risk engine in `src/risk_engine.py` calculates a transparent risk score. Each rule adds or subtracts points based on scenario severity, symptoms, passenger condition, flight context and resources,  0–100 scale, four levels (Green / Yellow / Orange / Red).

### 4.7 Explainable AI / Explainable Decision Support

The app does not simply output a risk level. It also lists the factors that increased the risk score and the factors that reduced it. This makes the decision-support process transparent and reviewable.

### 4.8 Risk Driver Contribution Chart

AeroMedSim v1.0 includes a professional horizontal bar chart based on Altair. Positive values show risk-increasing factors, while negative values show mitigations that reduce the total risk score.

### 4.9 Crew Checklist

Each scenario contains a checklist intended for training and simulation. The checklist can be ticked during the simulation and includes progress tracking.

### 4.10 Cockpit Communication Template

The app automatically generates a structured cockpit communication message containing scenario, passenger status, risk level, flight context and recommended action.

### 4.11 Downloadable Reports

Each simulation can be exported as:

- Markdown report (`.md`)
- Plain-text report (`.txt`)
- cockpit message (`.txt`)

These reports support documentation, portfolio presentation and academic review.

---

## 5. Medical Scenario Table

| ID | Scenario | Icon | Base Risk Score | Typical Use Case |
|---|---:|:---:|---:|---|
| `chest_pain` | Chest Pain | ❤️ | 20 | Possible cardiac or respiratory event |
| `dyspnea` | Shortness of Breath | 🫁 | 15 | Breathing difficulty, oxygen concern or respiratory distress |
| `unconscious` | Unconsciousness | 🧠 | 35 | Passenger not responsive or not fully responsive |
| `allergic` | Allergic Reaction | ⚠️ | 20 | Rash, swelling, breathing difficulty or possible anaphylaxis |
| `seizure` | Seizure / Convulsion | ⚡ | 25 | Seizure activity, postictal confusion or convulsion |
| `stroke` | Stroke Suspicion | 🩺 | 30 | Neurological symptoms such as weakness or speech problems |
| `hypoglycemia` | Hypoglycemia | 🩸 | 12 | Low blood sugar suspicion, weakness, confusion or sweating |
| `trauma` | Trauma / Turbulence Injury | 🩹 | 15 | Injury during turbulence or cabin incident |

---

## 6. Risk Level Model

AeroMedSim uses a rule-based score from **0 to 100**. The risk level is determined by fixed thresholds.

| Score Range | Risk Level | Meaning | Example Operational Interpretation |
|---:|---|---|---|
| 0–25 | 🟢 Green — Low Risk | Low severity in the current simulation | Monitor passenger, document event, continue observation |
| 26–50 | 🟡 Yellow — Monitor | Moderate concern | Contact ground medical support and prepare escalation |
| 51–75 | 🟠 Orange — High Risk | Serious or worsening condition | Inform cockpit immediately, evaluate diversion options |
| 76–100 | 🔴 Red — Critical | Critical condition | URGENT cockpit communication and diversion evaluation |

The thresholds are simplified for training purposes and must not be interpreted as certified medical or operational thresholds.

---

## 7. Technical Architecture

```text
AeroMedSim/
│
├── app.py                          ← Main Streamlit application
├── requirements.txt                ← Python dependencies
├── CHANGELOG.md                    ← Full version history
├── ROADMAP.md                      ← Development roadmap
├── SETUP_GUIDE.md                  ← Installation guide
└── README.md
    └── Main GitHub and portfolio documentation
├── src/
│       └── risk_engine.py              ← Rule-based risk scoring engine
│       └── report_generator.py         ← Markdown + text report generator
│
├── data/
│       └── scenarios.json             ← 8 medical scenario definitions
│
├── pages/
│       └── 2_Science_and_Validation.py ← Science & Validation Streamlit page
│
├── tests/
│   └── test_risk_engine.py        ← 18 behavioral unit tests
│
└── docs/
    ├── scientific_background.md   ← Epidemiology and literature review
    ├── risk_model.md              ← Scoring weights and rationale
    ├── easa_ai_alignment.md       ← EASA AI framework reference
    ├── validation_matrix.md       ← 20 defined test cases
    ├── requirements_specification.md ← Functional + non-functional requirements
    ├── technical_report.md        ← Full technical report
    └── screenshots/               ← Application screenshots
```

---

## 8. Data and Decision Flow

```text
User opens Streamlit app
        │
        ▼
Step 1: Select medical scenario
        │
        ▼
Scenario metadata loaded from data/scenarios.json
        │
        ▼
Step 2: Enter patient status and symptoms
        │
        ▼
Step 3: Enter aviation context and onboard resources
        │
        ▼
Run Simulation
        │
        ▼
src/risk_engine.py calculates:
        │
        ├── total risk score
        ├── risk level
        ├── risk drivers
        ├── mitigations
        ├── diversion recommendation
        └── cockpit message
        │
        ▼
Streamlit displays:
        │
        ├── simulation result card
        ├── risk-driver bar chart
        ├── risk drivers and mitigations
        ├── crew checklist
        ├── cockpit communication template
        └── downloadable reports
```

---

## 9. Installation

### 9.1 Requirements

- Python 3.10 or newer recommended
- pip
- Streamlit
- pandas
- Altair

The required Python packages are listed in `requirements.txt`.

### 9.2 Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AeroMedSim.git
cd AeroMedSim
```

### 9.3 Create a Virtual Environment

#### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 9.4 Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 9.5 Run the Application

```bash
streamlit run app.py
```

The app will open automatically in the browser at:

```text
http://localhost:8501
```

### 9.6 Run unit tests
```bash
python tests/test_risk_engine.py
```

---

## 10. Usage

1. Start the app with `streamlit run app.py`.
2. Select a medical emergency scenario.
3. Enter patient status such as age, gender, consciousness and breathing.
4. Add measured values such as SpO₂ and heart rate if available.
5. Select symptoms present.
6. Enter aviation context, including flight phase, destination time and alternate airport time.
7. Select available onboard resources.
8. Click **Run Simulation**.
9. Review risk score, risk level, drivers, mitigations, chart and checklist.
10. Download the cockpit message or full simulation report.

---

## 11. Safety, Ethics and Human Factors

AeroMedSim is intentionally designed as a **simulation and education prototype**. It must not be used for real operational or clinical decisions.

### AeroMedSim does not:

- diagnose passengers,
- replace cabin crew or flight crew,
- replace medical professionals,
- replace ground medical support,
- replace airline Standard Operating Procedures,
- provide certified aviation guidance,
- process real patient data,
- perform autonomous diversion decisions,
- claim regulatory compliance.

### AeroMedSim is intended for:

- aviation safety education,
- human factors discussion,
- simulation-based learning,
- structured decision-support research,
- explainability-focused software prototyping,
- aerospace engineering portfolio presentation.

### Design Philosophy

The project follows the principle:

> **The software supports structured thinking; trained humans remain responsible for final decisions.**

This is especially important because aviation medicine, cabin safety and diversion decisions involve uncertainty, incomplete information, operational constraints and professional judgement.

---

## 12. Academic and Portfolio Relevance

AeroMedSim demonstrates several engineering and aerospace-relevant competencies:

- requirements thinking for safety-related software,
- modular Python software design,
- scenario modelling with JSON,
- rule-based decision logic,
- explainability and traceability,
- Streamlit-based interface development,
- technical documentation,
- report generation,
- human-in-the-loop system design,
- aviation context awareness,
- responsible treatment of safety-critical domains.

The project can be presented as a portfolio project for roles or research interests in:

- aerospace engineering,
- aviation safety,
- cabin operations training,
- MRO and airline technical support,
- human factors,
- systems engineering,
- AI-assisted decision support,
- safety-critical software prototyping.

---

## 13. Current Status

**Current release:** AeroMedSim v1.0 — stable Streamlit-based MVP

Implemented:

- 8 predefined medical emergency scenarios,
- patient status input,
- symptom input,
- aviation context input,
- onboard resource input,
- rule-based risk engine,
- explainable risk drivers,
- mitigation logic,
- risk-driver contribution chart,
- crew checklist,
- cockpit communication template,
- Markdown and plain-text reports,
- Streamlit dark theme configuration,
- GitHub-ready documentation.

---

## 14. Roadmap

### v1.1 — Documentation and Portfolio Release Preparation

Planned improvements:

- final Git/GitHub project structure,
- improved screenshots for GitHub README,
- enhanced `docs/concept_note.md`,
- optional `CHANGELOG.md`,
- optional `LICENSE`,
- cleaner release notes,
- improved validation examples,
- additional sample reports.

### v1.2 — Validation and Scenario Expansion

Possible additions:

- larger scenario test set,
- validation table for expected score ranges,
- edge-case testing,
- more structured risk-engine comments,
- optional unit tests.

### v1.3.0 — Final Portfolio and Presentation Release

- Final Portfolio and Presentation Release,
- Final polish release for academic,
- portfolio and professional presentation,
- including improved version consistency and final documentation structure.

### AeroMedSim-X — v2.0.0 is planned as a separate future research and engineering project.

**v2.0.0 / AeroMedSim-X** is planned as a **separate future research project** —
not part of the current v1.x release line.

Long-term extension ideas:

**Planned concept:** a Diversion Decision Engineering Tool that computes and ranks
alternate airport options using real aviation data (OurAirports, METAR), a
Multi-Criteria Decision Analysis (MCDA) model, and Haversine-based distance
calculation. Fully explainable, Human-in-the-Loop by design. Streamlit Cloud or other demo deployment.

---

## 15. Ethical and Safety Boundaries

AeroMedSim v1.x does **not**:
- Provide medical diagnosis or clinical advice
- Make autonomous operational decisions
- Process or store real patient data
- Claim certification under EASA, EU AI Act, or EU MDR

AeroMedSim v1.x **is**:
- A training and simulation prototype
- A portfolio demonstration of engineering discipline
- A Human-in-the-Loop decision-support concept prototype
- Open-source and fully documented

---

## 16. Scientific Foundation

AeroMedSim's design is grounded in peer-reviewed literature:

| Reference | Role |
|---|---|
| Peterson DC et al. *N Engl J Med.* 2013;368:2075–2083. DOI: 10.1056/NEJMoa1212052 | Epidemiology basis, scenario selection, medical volunteer weighting |
| Martin-Gill C et al. *JAMA.* 2018;320(24):2580–2590. DOI: 10.1001/jama.2018.19842 | Scenario design, cabin environment constraints |
| Alves PM et al. *JAMA Network Open.* 2025;8(9):e2533934. DOI: 10.1001/jamanetworkopen.2025.33934 | Updated incidence (1 per 212 flights), diversion rate (1.7%), oxygen therapy data |
| EASA AI Roadmap 2.0, 2023 | Human-in-the-Loop design reference (conceptual alignment only) |
| FAA cabin altitude regulations | Basis for altitude-corrected SpO₂ thresholds |

---

## 17. Limitations

AeroMedSim v1.0 is intentionally simplified:

- It uses deterministic rule-based scoring.
- It does not use real medical data.
- It does not integrate with aircraft systems.
- It does not include certified clinical decision logic.
- It does not model airline-specific SOPs.
- It does not include regulatory approval.
- It is not validated for operational use.

These limitations are part of the safety boundary and are explicitly documented to avoid misuse.

---

## 18. License and Use

This project is currently provided for educational, academic and portfolio demonstration purposes.

© 2026 Nawaf AL-Ansi. All rights reserved unless a formal license is added later.

---

**AeroMedSim v1.0**  
Training & Research Prototype — Not for Operational Use
