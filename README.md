# 5G NR Learning

A 16-week, hands-on learning repository for understanding and implementing the **5G New Radio (NR) physical layer**.

The repository combines:
- Structured weekly learning notes
- 3GPP specification reading records
- MATLAB baseband simulations
- GNU Radio / SDR practice (introduced after the baseband fundamentals)
- Reproducible experiments, plots, and technical reports

The goal is not just to read the protocol, but to understand how the specifications translate into transmitter and receiver algorithms.

## Learning scope

The first learning cycle focuses on the NR physical layer and link-level processing:

1. NR system overview and numerology
2. Time-frequency resource grid and OFDM
3. Modulation, scrambling, and physical-layer processing
4. CRC, LDPC, Polar coding, and rate matching
5. Physical channels and signals
6. Cell search, synchronization, and SSB/PBCH
7. PDCCH, CORESET, SearchSpace, and DCI
8. PDSCH scheduling and data reception
9. DM-RS, PT-RS, and channel estimation
10. Receiver implementation and link-level performance
11. PRACH and random access
12. PUSCH, PUCCH, and UCI
13. MIMO, precoding, and CSI
14. Link adaptation, HARQ, BLER, and throughput
15. GNU Radio / SDR implementation concepts
16. Integrated NR link-level mini-project

See [the complete 16-week roadmap](docs/16-week-roadmap.md) and the [day-by-day 16-week study plan](docs/daily-study-plan.md).

## Repository structure

```text
5g-nr-learning/
├── README.md
├── docs/
│   ├── 16-week-roadmap.md
│   ├── 3gpp-spec-guide.md
│   ├── repository-workflow.md
│   └── daily-study-plan.md
├── notes/
│   ├── README.md
│   └── daily-logs/
│       └── README.md
├── code/
│   └── README.md
├── experiments/
│   └── README.md
└── templates/
    ├── daily-learning-log-template.md
    ├── weekly-note-template.md
    └── experiment-template.md
```

As the project grows, weekly notes, source code, experiment configurations, and results will be added under these directories.

## Recommended toolchain

- **MATLAB**: primary environment for mathematical modeling, baseband simulation, and performance evaluation.
- **GNU Radio**: practical flowgraph and SDR experience after the core NR signal-processing chain is understood.
- **Python**: optional for data processing, plotting, and automation.
- **3GPP specifications**: normative source for protocol behavior and physical-layer procedures.

## How each week works

Each weekly module should produce tangible outputs:

1. Read the assigned 3GPP specification sections.
2. Write a concise concept note in your own words.
3. Implement at least one small algorithm or simulation.
4. Validate it with equations, reference examples, or a known test case.
5. Save plots, parameters, and conclusions.
6. Record unresolved questions and the next learning steps.

Use the templates in [templates/](templates/) to keep the notes and experiments consistent.

## Progress

- [ ] Week 01 — NR system overview
- [ ] Week 02 — Numerology, resource grid, and OFDM
- [ ] Week 03 — Modulation and physical-layer processing
- [ ] Week 04 — Channel coding and rate matching
- [ ] Week 05 — Physical channels and signals
- [ ] Week 06 — Synchronization, cell search, and SSB
- [ ] Week 07 — PDCCH and DCI
- [ ] Week 08 — PDSCH and downlink data reception
- [ ] Week 09 — DM-RS, PT-RS, and channel estimation
- [ ] Week 10 — NR receiver and link-level simulation
- [ ] Week 11 — PRACH and random access
- [ ] Week 12 — PUSCH, PUCCH, and UCI
- [ ] Week 13 — MIMO, precoding, and CSI
- [ ] Week 14 — Link adaptation and HARQ
- [ ] Week 15 — GNU Radio and SDR practice
- [ ] Week 16 — Integrated mini-project

> **Reproducibility rule:** every experiment should record the software version, specification release/version, random seed (when applicable), key parameters, and the exact command or script used to run it.

This is a learning and engineering practice repository. When a specification requirement is ambiguous, the applicable 3GPP release and clause should be recorded explicitly rather than relying on an undocumented assumption.
