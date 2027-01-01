# SLA-PROOF NTN

**A system that monitors service quality in hybrid 5G networks and helps find which equipment is causing extra delay.**

[Türkçe](README.md) · [Architecture diagrams (PDF)](docs/SLA-PROOF-NTN-Architecture.pdf)

SLA-PROOF NTN is a browser-based research prototype for networks that combine terrestrial (TN) and satellite (NTN) links. It is intended for network operations, performance and service assurance teams.

> **Status:** Working web prototype (V14). All results come from synthetic simulation; there has been no field validation yet. This repository is a project showcase and contains no source code.

## The problem

When a user's delay increases, the cause may be the radio link, the satellite, the ground station (gateway), the core network or the server. Low Earth orbit satellites move all the time, so delay also changes when nothing is wrong. Measuring every point of the network all the time uses up link capacity.

SLA-PROOF NTN handles these three difficulties together:

- **It separates the effect of satellite motion.** The natural change in delay is calculated and removed from the measurement.
- **It works with few measurements.** By default, measurement traffic is at most 1% of user traffic.
- **It points to equipment.** It combines the measurements of terminals that use the same equipment (network tomography).

## How does it work?

![Locating a fault in four steps](assets/sema-teshis-en.png)

## Screens from the application

The interface is in Turkish.

### Finding the faulty equipment

In this example, 20 ms of round-trip delay was deliberately added at the Ankara gateway in a LEO satellite scenario. The system estimated the extra delay as 20.16 ms and raised an alarm for all 13 of the 13 terminals that use the gateway. It named the satellite-to-ground link (feeder) and the gateway at the Ankara site as suspects; the available measurements cannot tell these two apart.

![Suspect equipment in the network tomography panel](assets/ekran-supheli-donanim.png)

The same fault on the path of one terminal:

![Suspect segments on a terminal's path](assets/ekran-terminal-yolu.png)

### Current status

Hybrid Türkiye scenario: 25 terminals, at 120 seconds.

![Current status screen](assets/ekran-genel.png)

### Map

Green: terminal, orange: gateway, purple: base station, blue: satellite. All locations and equipment are synthetic.

![Network map](assets/ekran-harita.png)

## Measured results

The results were measured with the final version on 21 December 2026. The diagnosis method was not told where the fault had been placed. F1 is a score that takes both detected faults and false alarms into account; 100 is the best value.

**Controlled experiment:** 4 scenarios, 100 trials for each scenario and setting. Was the faulty part of the path found correctly?

| Measurement method | F1, 1% budget | F1, 0.5% budget | Highest false alarm rate (1% / 0.5% budget) |
|---|---|---|---|
| **Adaptive (default)** | **91.7** (90.5–92.9) | **85.7** (83.5–87.7) | 0.11% / 0.15% |
| Fixed order | 92.4 (91.3–93.6) | 86.8 (84.8–88.9) | 0.05% / 0.05% |
| Endpoint only | 94.9 (93.9–95.9) | 90.8 (89.3–92.5) | 0% / 0.10% |

Values in parentheses are 95% confidence intervals. The false alarm rate is for healthy terminals in the worst scenario.

Measuring only the endpoint catches faults more often. The adaptive and fixed-order methods also measure intermediate points, so they can narrow the location down to a smaller part of the path. These two methods perform similarly; the adaptive method has not been shown to be better than the fixed order.

**Live diagnosis:** 400 sessions in the same 4 scenarios; 25 terminals in three of them and 5 in the rural one. Did the terminals affected by the fault raise an alarm?

| Method (same sessions) | F1, 1% budget | F1, 0.5% budget |
|---|---|---|
| **SLA-PROOF NTN** | **97.2** | **93.1** |
| Classic end-to-end delay threshold | 81.1 | 69.2 |
| Classic threshold + our satellite motion correction | 91.3 | 85.5 |

Of the 561 faults that affected terminals, the faulty equipment was named as a suspect in **84.1%** of cases with the 1% budget and in 75.9% with the 0.5% budget. The classic threshold does not point to equipment.

Both methods in the table use adaptive measurement. If all measurements go to the endpoint, the classic threshold reaches 87.0 and 81.6 with the 1% and 0.5% budgets, and SLA-PROOF NTN reaches 98.6 and 96.0.

The two tables measure different things, so their values should not be compared with each other.

**Software tests:** 159 core and regression, 75 orbit and geometry, and 10 API tests; all pass.

## Known limits

- The results have not been validated on a real operator network. The simulator is not a validated 3GPP implementation.
- The weakest result is in the rural satellite scenario: F1 74.7 with the 0.5% budget.
- If measurement packets wait in the same queue as user data in a full satellite beam, the false alarm rate rises well above the 1% target. This is not solved yet.
- Faults that start in the first 35 seconds of a session can be missed, because the system learns the healthy state of the network during that time.
- If the equipment records are wrong, wrong suspects are shown more often.

## System structure

![System overview](assets/sema-sistem-en.png)

The simulation engine is written in TypeScript and the interface in React. A server based on Python and FastAPI runs the same engine for experiments without the interface. The system does not use a trained AI model; it relies on mathematical and statistical methods. A diagnosis is an inference, and the final decision belongs to the user.

## What is in this repository?

Only showcase documents, screenshots and summary results. Source code, runnable packages, model parameters, decision thresholds and raw experiment data are not shared. No real subscriber or operator data was used. No open-source license is granted by this repository.
