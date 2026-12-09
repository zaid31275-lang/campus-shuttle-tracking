# Experiment 1: Analysis and Identification of Suitable Process Models

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof. Anil Kumar K, SCOPE, VIT Vellore  
**Date:** 9 December 2026  
**Project:** Campus Shuttle Tracking and Bus Pass  
**Student:** Mohammad Zaid  
**Registration number:** 24BAI0186  
**Selected model:** Scrum with one-week development sprints, preceded by a one-week Sprint 0 risk-driven GPS prototype.

> This is an individual experiment. The student performs Product Owner, Architect, Quality Lead, Scrum Master and repository-owner responsibilities.

## 1. Project description

Campus Shuttle Tracking and Bus Pass is a web and mobile system for a university's internal shuttle service. Students see live bus locations and estimated arrival times on a map, apply for a bus pass online, and carry a digital pass with a QR code. Drivers start and end trips and scan passes. The transport office manages routes, stops and timetables, approves or rejects pass applications, and monitors buses for delays or lost signals. A GPS device on each bus is the external system that sends location updates to the platform.

**Actors:** Student, Driver, Transport Office, GPS device (external system).  
**Design-depth feature:** Live location updates from IoT devices.  
**In scope:** Live tracking, trips, routes and stops, pass application and approval, QR pass and scan, delay alerts.  
**Out of scope:** Fee payment gateway, driver payroll, vehicle maintenance.

## 2. Project characteristics

| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 3 | Core needs are clear, but data accuracy, update rate and driver workflow are not yet defined. |
| Expected requirement change | 3 | Routes, stops and pass rules may shift as the transport office and students react to early versions. |
| Technical risk | 4 | Live GPS updates can fail through weak network, battery drain or inaccurate fixes. |
| Need for early delivery | 4 | A usable bus pass and basic bus location are valuable before the next semester begins. |
| Availability of users for feedback | 4 | Students and transport-office staff are on campus; drivers are reachable but busy. |
| Need for formal documentation or compliance | 2 | There is no regulator, but location data is personal and the lab requires UML models for Experiments 3–8. |

## 3. Models considered

Waterfall, V-Model, Incremental, Spiral, Prototyping, and Scrum. These six models provide a comparison across sequential, verification-focused, staged-delivery, risk-driven, prototype-driven, and Agile approaches.

## 4. Weighted decision matrix

Weights: changing requirements 20; technical risk control 25; early working release 20; frequent user feedback 15; one-person student project suitability 10; documentation and traceability 10. Total = 100.

| Criterion | Weight | Waterfall | V-Model | Incremental | Prototyping | Spiral | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Handles changing requirements | 20 | 1 | 2 | 3 | 4 | 4 | 5 |
| Technical risk control | 25 | 2 | 3 | 3 | 3 | 5 | 4 |
| Early working release | 20 | 1 | 2 | 4 | 2 | 2 | 5 |
| Frequent user feedback | 15 | 1 | 2 | 3 | 5 | 3 | 5 |
| Fits a one-person student project | 10 | 4 | 3 | 4 | 4 | 2 | 3 |
| Documentation and traceability | 10 | 5 | 5 | 3 | 2 | 4 | 2 |
| **Weighted score** | **100** | **1.95** | **2.65** | **3.30** | **3.30** | **3.50** | **4.25** |

Formula: Weighted score = Σ(weight × model rating) ÷ 100.

- **Waterfall:** (20×1 + 25×2 + 20×1 + 15×1 + 10×4 + 10×5) ÷ 100 = **1.95/5**.
- **V-Model:** (20×2 + 25×3 + 20×2 + 15×2 + 10×3 + 10×5) ÷ 100 = **2.65/5**.
- **Incremental:** (20×3 + 25×3 + 20×4 + 15×3 + 10×4 + 10×3) ÷ 100 = **3.30/5**.
- **Prototyping:** (20×4 + 25×3 + 20×2 + 15×5 + 10×4 + 10×2) ÷ 100 = **3.30/5**.
- **Spiral:** (20×4 + 25×5 + 20×2 + 15×3 + 10×2 + 10×4) ÷ 100 = **3.50/5**.
- **Scrum:** (20×5 + 25×4 + 20×5 + 15×5 + 10×3 + 10×2) ÷ 100 = **4.25/5**.

Scrum receives the highest weighted score (4.25/5), followed by Spiral (3.50/5).

## 5. Selected model and justification

Scrum is selected with one-week development sprints and a one-week Sprint 0 risk-driven prototype of live GPS tracking. It supports changing routes and pass rules, delivers a usable map and digital pass early, allows frequent feedback from students and transport staff, and lets the main GPS risk be tested before full development. Sprint 0 borrows the Spiral model's risk-first idea without adopting its heavier full-cycle process.

## 6. Tailoring

- **Sprint 0 (one week):** Prove a phone or simulated GPS feed can update a map every few seconds; record update rate, delay and failure behaviour.
- **Development iterations:** One week each.
- **Planning:** About 30 minutes at the start of each sprint.
- **Daily check-in:** A 10-minute written update on completed work, today's work and blockers.
- **Review:** Demonstrate the increment and record feedback.
- **Retrospective:** About 20 minutes to identify one improvement.
- **Artefacts:** Product Backlog, Sprint Backlog, Increment, Definition of Done and lab outputs for Experiments 2–10.
- **Tools:** GitHub and Google Sheets were used for repository and spreadsheet work. Other tools such as draw.io, Modelio, ProjectLibre, MySQL Workbench, JUnit, Selenium and JMeter may be used in later experiments where required.

## 7. Risks and mitigation

- **Working alone:** Record planning, reviews and retrospectives; invite a classmate to reviews where possible.
- **Scope creep:** Prioritise the backlog and do not add work mid-sprint.
- **Documentation lag:** Require relevant diagrams/documents in the Definition of Done.
- **GPS failure or no hardware:** Test in Sprint 0 using phone GPS or a simulated feed.
- **Unknown velocity:** Treat initial estimates as provisional.
- **Location privacy:** Collect only necessary bus-location data and restrict access.

## 8. Initial product backlog

The initial product backlog contains 12 user stories, with priorities, story points and sprint allocation recorded in the accompanying decision-matrix workbook's **Product Backlog** sheet (51 story points total).

## 9. Repository and record details

**Repository URL:** https://github.com/zaid31275-lang/campus-shuttle-tracking  
**Process-model report path:** `docs/exp1-process-model-final.md`  
**Decision matrix path:** `docs/exp1-decision-matrix-final.xlsx`  
**Tag:** `exp1-final`  
**GitHub Projects board:** https://github.com/zaid31275-lang/campus-shuttle-tracking/projects  
**Lab record PDF:** `docs/Experiment_1_Report_Record_Format.pdf`

The lab record contains the experiment procedure, outputs, screenshots and captions, consistency check, result, repository details and AI-use declaration.

## 10. AI-use declaration

AI assistants (Claude by Anthropic and ChatGPT by OpenAI) were used for limited assistance during this experiment, mainly for clarification, suggestions, organising information and reviewing calculations.

| Assistance requested | How the AI was used |
|---|---|
| Project and process-model selection | Suggestions for a suitable project topic and process model. |
| Project characteristics | Clarification of project factors and help considering appropriate ratings. |
| Weighted decision matrix | Suggestions for criteria and weights, and help checking the model scores and calculations. |
| Report preparation | Guidance on organising the report according to the prescribed format. |
| Scrum and project planning | Clarification of Scrum, Sprint 0, project risks and initial product-backlog/user-story ideas. |

**Review and verification:** I reviewed the AI-generated suggestions, edited the content, and checked the decision-matrix ratings and weighted-score calculations before including them in the report.

**Student responsibility:** I selected the project topic and process model, reviewed the project factors and ratings, checked the weighted decision-matrix calculations, and prepared the final report and repository contents. I am responsible for the submitted work and can explain the project, model selection, calculations and decisions during the viva.

**Data protection:** No passwords or account credentials were shared with AI assistants.
