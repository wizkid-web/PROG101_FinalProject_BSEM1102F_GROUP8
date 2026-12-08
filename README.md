[Algorithm_and_Pseudocode.md](https://github.com/user-attachments/files/36013414/Algorithm_and_Pseudocode.md)[README (2).md](https://github.com/user-attachments/files/35954382/README.2.md)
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
[Up# FloodWatch SL: Algorithm and Pseudocode

**Course:** PROG101 Principles of Programming Logic and Design (Final Group Project)
**SDG:** SDG 11 (Sustainable Cities and Communities)

> Design only. The thresholds below are illustrative and must be calibrated with SLMet, NWRMA and NDMA before any real use.

## 1. Step-by-step algorithm (main monitoring cycle)

1. Start. Set the constants: rain, water level, soil and report thresholds, the score limits for each alert level (3, 6 and 9) and MAX_RETRIES (2).
2. Load the list of zones with the slope class of each zone. Set the previous level of every zone to GREEN.
3. Set running = TRUE and cycleNumber = 0.
4. While running is TRUE, add 1 to cycleNumber and start with the first zone.
5. For each zone, read the latest rain in 24 hours, the forecast rain, the water level (percent of drain or river capacity), the soil saturation (percent) and the number of community reports.
6. Validate the data. If a value is negative, above 100 where a percentage is expected, or the slope class is unknown, log a data error, keep the previous level and move to the next zone.
7. Calculate effective rain = rain in 24 hours + forecast rain divided by 2.
8. Convert each factor to risk points: rain 0 to 3, water level 0 to 3, soil saturation 0 to 2, slope class 0 to 2 and community reports 0 to 2. Add them to get the risk score (0 to 12).
9. Choose the base alert level: score 9 or more is RED, 6 to 8 is ORANGE, 3 to 5 is YELLOW and below 3 is GREEN.
10. Apply two safety rules. Rule A: if slope is HIGH AND soil saturation is 90 or more AND effective rain is 100 or more, the level is RED. Rule B: otherwise, if there are 5 or more reports AND water points are 2 or more AND the level is GREEN or YELLOW, the level is ORANGE.
11. If the new level is the same as the previous level, send no alert and move to the next zone. This avoids repeated alerts that people stop trusting.
12. If the level has changed and it is ORANGE or RED, ask the duty officer to approve the alert. If it is not approved, log this and move to the next zone. (YELLOW, GREEN and downgrade messages are approved automatically.)
13. Build the alert message: level, zone, what to do, and a reply code (1 = safe, 2 = need help).
14. Disseminate the alert. For ORANGE and RED, broadcast on radio and sound the siren. For each recipient with a phone, send an SMS and retry up to 2 more times if it fails. A recipient who still has not received it goes on a manual follow-up list. A recipient with no phone goes on the community leader and loudspeaker list. Show a delivery report.
15. If the level is RED, allocate households to shelters using first-fit: place each household in the first shelter that has enough space for the whole household. Flag households that cannot be placed for the supervisor.
16. Set the zone's previous level to the new level, add 1 to the alerts issued and write the event in the log.
17. After the last zone, show the cycle summary and ask if monitoring should continue.
18. If the answer is No, set running = FALSE. Generate the final summary report and stop. End.

A separate process, `ProcessCommunityReport`, runs whenever a volunteer or resident sends a report. It adds 1 to the zone's report count, and the new count is used in the next monitoring cycle.

## 2. Pseudocode

```text
START FloodWatchSL
  // ----- Constants (set with SLMet, NWRMA and NDMA; they can be changed without changing the logic) -----
  CONSTANT RAIN_L1 = 50 ; RAIN_L2 = 100 ; RAIN_L3 = 150
  CONSTANT WATER_L1 = 60 ; WATER_L2 = 75 ; WATER_L3 = 90
  CONSTANT SOIL_L1 = 70 ; SOIL_L2 = 90
  CONSTANT REPORT_L1 = 2 ; REPORT_L2 = 5
  CONSTANT YELLOW_SCORE = 3 ; ORANGE_SCORE = 6 ; RED_SCORE = 9
  CONSTANT MAX_RETRIES = 2
  CONSTANT MAX_ZONES = 50

  // ----- Variables -----
  zoneName[1..MAX_ZONES], slopeClass[1..MAX_ZONES], reportCount[1..MAX_ZONES], previousLevel[1..MAX_ZONES]
  alertsIssued = 0 ; cycleNumber = 0 ; running = TRUE

  numberOfZones = ReadZoneList()          // names and slope class of each zone; previousLevel = "GREEN"
  WHILE running = TRUE
    cycleNumber = cycleNumber + 1
    FOR z = 1 TO numberOfZones
      READ rain24h, forecastRain, waterLevel, soilSaturation FOR zone z      // from SLMet, NWRMA, sensors or volunteers
      valid = ValidateZoneData(rain24h, forecastRain, waterLevel, soilSaturation, slopeClass[z], reportCount[z])
      IF NOT valid THEN
        LogEvent("Data error in " + zoneName[z] + ": previous level kept")
      ELSE
        score = CalculateRiskScore(rain24h, forecastRain, waterLevel, soilSaturation, slopeClass[z], reportCount[z])
        newLevel = DetermineAlertLevel(score, rain24h, forecastRain, waterLevel, soilSaturation, slopeClass[z], reportCount[z])
        IF newLevel <> previousLevel[z] THEN
          approved = GetApproval(newLevel)
          IF approved THEN
            message = BuildAlertMessage(zoneName[z], newLevel, previousLevel[z])
            DisseminateAlert(zoneName[z], newLevel, message, recipients FOR zone z)
            IF newLevel = "RED" THEN
              AllocateShelters(households FOR zone z, shelters FOR zone z)
            END IF
            previousLevel[z] = newLevel
            alertsIssued = alertsIssued + 1
            LogEvent("Alert issued for " + zoneName[z] + ": " + newLevel)
          ELSE
            LogEvent("Alert for " + zoneName[z] + " not approved by the duty officer")
          END IF
        END IF
      END IF
    END FOR
    DisplayCycleSummary(cycleNumber, previousLevel, alertsIssued)
    INPUT answer ("Continue monitoring? Y or N")
    IF answer = "N" THEN
      running = FALSE
    END IF
  END WHILE
  GenerateSummaryReport(zoneName, previousLevel, alertsIssued, cycleNumber)
END FloodWatchSL

FUNCTION ValidateZoneData(rain24h, forecastRain, waterLevel, soilSaturation, slopeClass, reportCount)
  IF rain24h < 0 OR forecastRain < 0 THEN RETURN FALSE
  IF waterLevel < 0 OR waterLevel > 100 THEN RETURN FALSE
  IF soilSaturation < 0 OR soilSaturation > 100 THEN RETURN FALSE
  IF slopeClass <> "LOW" AND slopeClass <> "MEDIUM" AND slopeClass <> "HIGH" THEN RETURN FALSE
  IF reportCount < 0 THEN RETURN FALSE
  RETURN TRUE
END FUNCTION

FUNCTION CalculateRiskScore(rain24h, forecastRain, waterLevel, soilSaturation, slopeClass, reportCount)
  effectiveRain = rain24h + forecastRain / 2
  rainPts = RainPoints(effectiveRain)
  waterPts = WaterPoints(waterLevel)
  soilPts = SoilPoints(soilSaturation)
  slopePts = SlopePoints(slopeClass)
  reportPts = ReportPoints(reportCount)
  RETURN rainPts + waterPts + soilPts + slopePts + reportPts
END FUNCTION

FUNCTION RainPoints(effectiveRain)
  IF effectiveRain >= RAIN_L3 THEN RETURN 3
  ELSE IF effectiveRain >= RAIN_L2 THEN RETURN 2
  ELSE IF effectiveRain >= RAIN_L1 THEN RETURN 1
  ELSE RETURN 0
END FUNCTION

FUNCTION WaterPoints(waterLevel)
  IF waterLevel >= WATER_L3 THEN RETURN 3
  ELSE IF waterLevel >= WATER_L2 THEN RETURN 2
  ELSE IF waterLevel >= WATER_L1 THEN RETURN 1
  ELSE RETURN 0
END FUNCTION

FUNCTION SoilPoints(soilSaturation)
  IF soilSaturation >= SOIL_L2 THEN RETURN 2
  ELSE IF soilSaturation >= SOIL_L1 THEN RETURN 1
  ELSE RETURN 0
END FUNCTION

FUNCTION SlopePoints(slopeClass)
  IF slopeClass = "HIGH" THEN RETURN 2
  ELSE IF slopeClass = "MEDIUM" THEN RETURN 1
  ELSE RETURN 0
END FUNCTION

FUNCTION ReportPoints(reportCount)
  IF reportCount >= REPORT_L2 THEN RETURN 2
  ELSE IF reportCount >= REPORT_L1 THEN RETURN 1
  ELSE RETURN 0
END FUNCTION

FUNCTION DetermineAlertLevel(score, rain24h, forecastRain, waterLevel, soilSaturation, slopeClass, reportCount)
  effectiveRain = rain24h + forecastRain / 2
  waterPts = WaterPoints(waterLevel)
  IF score >= RED_SCORE THEN level = "RED"
  ELSE IF score >= ORANGE_SCORE THEN level = "ORANGE"
  ELSE IF score >= YELLOW_SCORE THEN level = "YELLOW"
  ELSE level = "GREEN"
  END IF
  landslideRisk = (slopeClass = "HIGH") AND (soilSaturation >= SOIL_L2) AND (effectiveRain >= RAIN_L2)
  floodReports = (reportCount >= REPORT_L2) AND (waterPts >= 2) AND (level = "GREEN" OR level = "YELLOW")
  IF landslideRisk THEN
    level = "RED"
  ELSE IF floodReports THEN
    level = "ORANGE"
  END IF
  RETURN level
END FUNCTION

FUNCTION GetApproval(level)
  IF level = "ORANGE" OR level = "RED" THEN
    DISPLAY "Duty officer approval needed for " + level + " alert"
    INPUT decision ("Approve? Y or N")
    RETURN decision = "Y"
  ELSE
    RETURN TRUE
  END IF
END FUNCTION

FUNCTION BuildAlertMessage(zoneName, level, previousLevel)
  // The message answers: what, where, how bad, what to do (key facts of a good public warning)
  IF level = "RED" THEN action = "Move now to the nearest shelter."
  ELSE IF level = "ORANGE" THEN action = "Get ready to leave. Move children, elders and valuables to safe ground."
  ELSE IF level = "YELLOW" THEN action = "Be alert. Clear drains and listen to radio updates."
  ELSE action = "Danger has reduced. Follow official advice before returning home."
  END IF
  RETURN level + " ALERT for " + zoneName + ". " + action + " Reply 1 if safe, 2 if you need help."
END FUNCTION

FUNCTION DisseminateAlert(zoneName, level, message, recipients[1..n])
  sent = 0 ; manual = 0 ; noPhone = 0
  IF level = "ORANGE" OR level = "RED" THEN
    BroadcastRadioAndSiren(message)
  END IF
  FOR r = 1 TO n
    IF recipients[r].hasPhone THEN
      attempt = 1 ; delivered = FALSE
      WHILE attempt <= MAX_RETRIES + 1 AND NOT delivered
        delivered = SendSMS(recipients[r], message)
        attempt = attempt + 1
      END WHILE
      IF delivered THEN
        sent = sent + 1
      ELSE
        manual = manual + 1             // volunteer calls or visits this recipient
      END IF
    ELSE
      noPhone = noPhone + 1             // alert through community leader, loudspeaker or siren
    END IF
  END FOR
  DisplayDeliveryReport(zoneName, n, sent, manual, noPhone)
END FUNCTION

FUNCTION AllocateShelters(households[1..H], shelters[1..S])
  unassignedCount = 0
  FOR i = 1 TO H
    j = 1 ; placed = FALSE
    WHILE j <= S AND NOT placed
      IF shelters[j].remaining >= households[i].size THEN
        assign households[i] to shelters[j]
        shelters[j].remaining = shelters[j].remaining - households[i].size
        placed = TRUE
      END IF
      j = j + 1
    END WHILE
    IF NOT placed THEN
      unassignedCount = unassignedCount + 1
      flag households[i] for the supervisor
    END IF
  END FOR
  DisplayShelterReport(shelters, unassignedCount)
END FUNCTION

FUNCTION ProcessCommunityReport(reportType, zoneName, peopleAffected)
  IF reportType <> "FLOOD" AND reportType <> "LANDSLIDE" AND reportType <> "BLOCKED_DRAIN" AND reportType <> "DAMAGE" THEN
    DISPLAY "Error: invalid report type"
    RETURN "rejected"
  END IF
  z = 1 ; found = FALSE
  WHILE z <= numberOfZones AND NOT found
    IF zoneName[z] = zoneName THEN
      found = TRUE
      foundZone = z
      reportCount[z] = reportCount[z] + 1
    END IF
    z = z + 1
  END WHILE
  IF NOT found THEN
    DISPLAY "Error: zone not found"
    RETURN "rejected"
  END IF
  IF reportCount[foundZone] >= REPORT_L2 THEN
    FlagForReassessment(zoneName)
  END IF
  SendAcknowledgment()
  RETURN "accepted"
END FUNCTION

FUNCTION CheckAccess(role, action)
  IF role = "DUTY_OFFICER" THEN RETURN TRUE
  ELSE IF role = "VOLUNTEER" AND (action = "SUBMIT_REPORT" OR action = "ENTER_READING") THEN RETURN TRUE
  ELSE IF role = "ANALYST" AND action = "VIEW_REPORT" THEN RETURN TRUE
  ELSE RETURN FALSE
  END IF
END FUNCTION
```
loading Algorithm_and_Pseudocode.md…]()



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
