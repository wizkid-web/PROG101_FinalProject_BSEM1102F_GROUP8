[README (2).md](https://github.com/user-attachments/files/35954382/README.2.md)
# FloodWatch SL: Community Flood and Landslide Early Warning and Response System

**Course:** PROG101 Principles of Programming Logic and Design (Final Group Project, 20%)
**Repository name:** `PROG101_FinalProject_BSEM1102_Group8`
**Group:** GroupName | **Class:** Class
**Examiner:** Elijah Fullah

> This repository contains a **software design and algorithm development** project. No working application or source code is required by the brief.

## 1. The problem

Freetown is exposed to floods and landslides every rainy season. In August 2017 a landslide and floods in the Regent area left 1,141 people dead or missing (GFDRR, 2017). Many warnings still arrive late, inconsistently or not at all in informal settlements, because of gaps in data flow and last-mile dissemination (CREWS, 2026).

## 2. The proposed solution

**FloodWatch SL** is a logical design for a system that repeats a monitoring cycle for every flood-prone zone:

1. Read rainfall, forecast, water level, soil saturation and community reports.
2. Validate the data and calculate a **risk score** (0 to 12).
3. Decide the alert level: **GREEN, YELLOW, ORANGE or RED**, using safety rules for landslide and flood reports.
4. Ask a duty officer to approve ORANGE and RED alerts.
5. Send the alert by radio, siren and SMS (with retries) and track delivery.
6. For RED alerts, allocate households to shelters.
7. Record everything for after-action review.

## 3. Selected Sustainable Development Goal

**SDG 11: Sustainable Cities and Communities**

- Target 11.5: reduce deaths and the number of people affected by disasters, including water-related disasters
- Target 11.b: integrated policies and disaster risk management for resilient settlements

## 4. Open source and Digital Public Good

The design is intended to be released under an open licence (CC BY 4.0 for documents, MIT for future software) so that NDMA, SLMet, councils, universities and NGOs can reuse and improve it. It follows the Digital Public Goods Standard and the Common Alerting Protocol (CAP) idea of one message sent over many channels.

## 5. Repository contents

| Folder / file | Description |
|---------------|-------------|
| `report/PROG101_Final_Project_Report.docx` | Full project report (export to PDF for submission) |
| `pseudocode/Algorithm_and_Pseudocode.md` | Step-by-step algorithm and pseudocode for all modules |
| `flowcharts/` | Five flowcharts (PNG) and editable draw.io files in `flowcharts/drawio/` |
| `docs/Project_Documentation.md` | Data dictionary, module specifications, glossary and project log |
| `meeting_minutes/` | Meeting minutes template and meeting plan |
| `presentation/` | Presentation outline and 5-minute script |

## 6. Alert levels

| Risk score | Base level | Meaning |
|-----------:|------------|---------|
| 0 to 2 | GREEN | Normal conditions |
| 3 to 5 | YELLOW | Be alert |
| 6 to 8 | ORANGE | Get ready to leave |
| 9 to 12 | RED | Move to a shelter now |

Safety rules: **Landslide rule** (high slope AND soil at 90 percent or more AND effective rain at 100 mm or more gives RED) and **Flood report rule** (5 or more reports AND high water level raises GREEN or YELLOW to ORANGE).

## 7. Modules

`MonitorZones (main)`, `ValidateZoneData`, `CalculateRiskScore`, `DetermineAlertLevel`, `GetApproval`, `BuildAlertMessage`, `DisseminateAlert`, `AllocateShelters`, `ProcessCommunityReport`, `CheckAccess`.

## 8. Flowchart preview

```mermaid
flowchart TD
    A([START]) --> B[Load zones]
    B --> C{Monitoring on?}
    C -- No --> Z[Final report] --> END([END])
    C -- Yes --> D[For each zone: read data]
    D --> E{Data valid?}
    E -- No --> L[Log error, keep level] --> D
    E -- Yes --> F[Risk score and alert level]
    F --> G{Level changed?}
    G -- No --> D
    G -- Yes --> H{Approved?}
    H -- No --> D
    H -- Yes --> I[Build and send alert]
    I --> J{RED?}
    J -- Yes --> K[Allocate shelters] --> D
    J -- No --> D
```

## 9. Team

| Name | Student ID | Role |
|------|-----------|------|
| Member 1 | | Project Manager |
| Member 2 | | Requirements and Problem Analyst |
| Member 3 | | Algorithm and Pseudocode Designer |
| Member 4 | | Flowchart Designer (draw.io) |
| Member 5 | | GitHub and Documentation Manager |

## 10. Licence and contributions

Documents: Creative Commons Attribution 4.0 (CC BY 4.0). Any future software: MIT Licence. Open an issue or pull request to suggest better thresholds, translations (Krio, Mende, Temne), new alert channels or test data. **Never post real personal data.**

## 11. References

Climate Risk and Early Warning Systems (CREWS) Initiative (2026) *Sierra Leone: strengthening emergency and preparedness response*. Available at: https://crews-initiative.org/wp-content/uploads/2026/04/CREWS-ASW-Sierra-Leone-2.0-Project-Document.pdf

Global Facility for Disaster Reduction and Recovery (GFDRR) (2017) *Sierra Leone: rapid damage and loss assessment*. Available at: https://www.gfdrr.org/en/publication/sierra-leone-rapid-damage-and-loss-assessment
