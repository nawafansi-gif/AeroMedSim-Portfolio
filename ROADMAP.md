# AeroMedSim — Roadmap

**Author:** Nawaf AL-Ansi  
**Program:** M.Sc. Aerospace Engineering, TU Braunschweig  
**Last updated:** 2026-05-14

This roadmap documents the development history of the AeroMedSim v1.x project line
and outlines the planned future direction toward AeroMedSim-X as a separate project concept.

---

## Release Roadmap

| Version | Focus | Status |
|---|---|---|
| v1.0.0 | Initial Stable Release | Completed |
| v1.1.0 | Scientific Foundation and Validation Upgrade | Completed |
| v1.2.0 | Scenario and Model Expansion | Completed |
| v1.3.0 | Final Portfolio and Presentation Release | Final v1.x release |
| v2.0.0 / AeroMedSim-X | Diversion Engineering Tool | Planned as separate future project |

---

## Version Overview

### v1.x — Project Line / Development Prototypes and Technical Exploration

The AeroMedSim v1.x project line focuses on building a structured training and research prototype for in-flight medical emergency simulation.

Early development phase before the first stable public release.

This phase included:
- Initial project structure and architecture decisions
- Early risk assessment logic exploration
- Scenario data structure design
- Report generation experiments
- Technical exploration with Python and Streamlit

---

### v1.0.0 — Initial Stable Streamlit MVP and Portfolio Release

**Status: ✅ Released**

First stable public release of AeroMedSim.

This version includes:
- Streamlit-based web interface
- **8 in-flight medical emergency scenarios:**
  - Chest Pain
  - Shortness of Breath
  - Unconsciousness
  - Allergic Reaction / Anaphylaxis
  - Seizure / Convulsion
  - Stroke Suspicion
  - Hypoglycemia
  - Trauma / Turbulence Injury
- Passenger status and symptom input (consciousness, breathing, SpO₂, heart rate)
- Aviation context input (flight phase, time to destination, alternate airport, resources)
- Rule-based, explainable risk scoring engine (0–100 scale)
- Green / Yellow / Orange / Red risk classification
- Individual risk drivers listed with point contributions (Explainable AI)
- Active mitigation factors listed with point reductions
- Scenario-specific crew checklist generation with interactive completion
- Cockpit communication template with pre-filled data
- Downloadable Markdown and plain-text simulation reports
- Safety disclaimer displayed at all times
- GitHub documentation, screenshots and release notes

---

### v1.1.0 — Scientific Foundation and Validation Upgrade

**Status: ✅ Released**

Focus: establishing the scientific and engineering foundation that makes
AeroMedSim credible as a research prototype.

This version adds:

**Documentation:**
- `docs/scientific_background.md` — epidemiological basis with literature references:
  - Peterson et al., N Engl J Med, 2013 (11,920 events, 1 per 604 flights)
  - Martin-Gill et al., JAMA, 2018 (review)
  - Alves et al., JAMA Network Open, 2025 (77,790 events, 84 airlines, 1 per 212 flights)
- `docs/risk_model.md` — full documentation of every scoring weight and its rationale
- `docs/easa_ai_alignment.md` — conceptual alignment with EASA AI Roadmap 2.0
  (design reference only — not a regulatory classification or certification)
- `docs/validation_matrix.md` — 20 defined behavioral test cases
- `docs/requirements_specification.md` — formal functional and non-functional requirements
  with traceability matrix
- `ROADMAP.md` — full development roadmap

**Testing:**
- `tests/test_risk_engine.py` — 18 unit tests covering score clamping, level classification,
  monotonicity, mitigation values, output completeness

---

### v1.2.0 — Scenario and Model Expansion

**Status: ✅ Released**

Focus: improving model realism and user-facing scientific transparency.

This version adds:
- **Symptom severity grading** — none / mild / moderate / severe (replaces binary yes/no)
- **Altitude-corrected SpO₂ thresholds** — cabin pressure effect modeled
  (<96% low, <93% critical — raised 3% vs. sea-level clinical standards)
- **Risk Driver Contribution Chart** — Altair bar chart per factor in results
- **Science & Validation page** — `pages/2_Science_and_Validation.py`
  5-tab page with scientific background, risk model tables,
  EASA alignment, live validation test results, and v1.2.0 changelog
- EASA language softened: "design reference only — not certification"
- `pandas` added to requirements

---

### v1.3.0 — Final Portfolio and Presentation Release

**Status: ✅ Released**

Focus: finalizing the AeroMedSim v1.x project line for academic, portfolio and professional presentation.

This version includes:
- Updated final Streamlit interface labels for v1.3.0
- Final application screenshots for GitHub and portfolio presentation
- Improved screenshot documentation of the main app and Science & Validation page
- Cleaner distinction between the interactive simulation interface and the scientific validation page
- Minor Streamlit compatibility cleanup for final presentation
- Final `ROADMAP.md` positioning of AeroMedSim v1.x as a completed project line
- `docs/technical_report.md` — full academic-style technical report
- `README.md` — completely updated for v1.3.0 state
- `CHANGELOG.md` — professional v1.3.0 entry
- Version strings updated throughout: `app.py`, `risk_engine.py`, `report_generator.py`
- CRLF → LF line endings fixed (resolves Streamlit file-watcher warning)
- No changes to scoring logic vs. v1.2.0

AeroMedSim v1.3.0 is considered the final portfolio and presentation release of the current AeroMedSim v1.x line.

---

### v2.0.0 — AeroMedSim-X: Separate Future Research Project - Diversion Engineering Tool

**Status: 🔬 Research phase**

> **AeroMedSim-X is planned as a separate future research project —  
> not part of the current AeroMedSim v1.x release line.**

This is a **Multi-Criteria Decision Analysis (MCDA)** problem with real aerospace
engineering components, not just simulation. AeroMedSim-X would model this decision transparently.


**Core concept:**
When a Red or Orange risk level is declared, the crew faces a second critical decision:
*Should we divert, and if yes — to which airport?*

This is a Multi-Criteria Decision Analysis (MCDA) problem with real aerospace engineering
components.

**Planned engineering inputs:**
- Current aircraft position (latitude / longitude)
- Available alternate airports (from open aviation databases: OurAirports, OpenAIP)
- Runway length and surface data (public ICAO data)
- Real weather at alternate airports (METAR feeds — publicly available)
- Simplified fuel/time model
- Medical urgency level (from AeroMedSim v1 risk output)

**Planned outputs:**
- Ranked list of diversion candidates with distance and ETA
- Trade-off matrix: Medical urgency vs. Operational risk vs. Weather
- Transparent MCDA scoring — explainable by design
- Recommendation with full reasoning

**Aerospace engineering components:**
- Haversine formula for great-circle distance calculation
- Real open aviation data integration (OurAirports, METAR)
- MCDA methodology (weighted criteria matrix)
- Human-in-the-Loop design (crew always decides)

**Why this would be original:**  
Operational diversion decision tools exist in commercial aviation (ACARS-based, proprietary).
No open, documented, explainable research prototype for this decision process exists.
AeroMedSim-X would be the first.

---

## Scientific Foundation

AeroMedSim's development is grounded in peer-reviewed literature:

| Source | Role |
|---|---|
| Peterson DC et al. N Engl J Med. 2013;368:2075–2083. | Epidemiology, scenario basis, volunteer modeling |
| Martin-Gill C et al. JAMA. 2018;320(24):2580–2590. | Scenario design, cabin environment |
| Alves PM et al. JAMA Network Open. 2025;8(9):e2533934. | Updated incidence, diversion rates, oxygen data |
| EASA AI Roadmap 2.0, 2023. | HITL design reference (conceptual alignment — not certification) |
| EASA AI Concept Paper Issue 2, 2024. | Explainability design reference |

---

## Disclaimer

AeroMedSim is a training and research prototype only. It is not a certified medical device,
not an operational aviation system, and not a substitute for professional medical judgment,
airline SOPs, cabin crew training, flight crew decision-making, or ground medical support.

All scoring weights are transparent heuristic engineering values, not clinical probability
estimates. References to EASA AI framework principles describe design intent only —
AeroMedSim has not been assessed or classified under any regulatory AI framework.

---

*AeroMedSim · Nawaf AL-Ansi · M.Sc. Aerospace Engineering · TU Braunschweig · 2026*
