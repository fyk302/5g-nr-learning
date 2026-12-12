# 3GPP Specification Reading Guide

## 1. Where to obtain specifications

Use the official 3GPP specification archive and specification reports:

- [3GPP specifications archive — Series 38](https://www.3gpp.org/ftp/Specs/archive/38_series/)
- [3GPP specification portal](https://www.3gpp.org/DynaReport/38-series.htm)

Download the specification version that matches the release selected for an experiment. Do not silently mix clauses from different releases.

## 2. Core NR specifications

| Specification | Main subject | Why it matters |
|---|---|---|
| TS 38.211 | Physical channels and modulation | Waveform, numerology, resource grid, physical signals and channels |
| TS 38.212 | Multiplexing and channel coding | CRC, LDPC, Polar, rate matching, DCI and UCI coding |
| TS 38.213 | Physical-layer procedures for control | PDCCH monitoring, control procedures, timing and HARQ-ACK-related procedures |
| TS 38.214 | Physical-layer procedures for data | PDSCH/PUSCH procedures, MCS, TBS, CSI-related data procedures |
| TS 38.215 | Physical-layer measurements | Measurement definitions and quantities |
| TS 38.300 | NR and NG-RAN overall description | Overall system and architecture context |
| TS 38.321 | Medium Access Control (MAC) protocol specification | MAC procedures, including random access and HARQ operation context |
| TS 38.331 | Radio Resource Control (RRC) protocol specification | RRC messages and configuration of physical-layer-related parameters |
| TS 38.101 series | UE radio transmission and reception | UE RF requirements |
| TS 38.104 | Base Station radio transmission and reception | Base-station RF requirements |

The table is a starting point, not an exhaustive list. Always check the specification's scope and the exact release before relying on a clause.

## 3. Recommended reading order

For a physical-layer learner, a productive order is:

1. **TS 38.300** — understand the system context.
2. **TS 38.211** — understand what is transmitted and how it maps to time/frequency resources.
3. **TS 38.212** — understand how information bits are coded and multiplexed.
4. **TS 38.213** — understand control-related physical procedures.
5. **TS 38.214** — understand data-channel procedures and scheduling-related PHY behavior.
6. **TS 38.215** — understand measurement definitions.
7. Read **TS 38.321** and **TS 38.331** when a PHY operation depends on MAC/RRC procedures or configuration.

## 4. How to read a specification clause

For every topic, record:

- **Purpose:** What problem or function does this clause define?
- **Inputs:** What configuration, bits, symbols, or measurements are assumed?
- **Outputs:** What sequence, resource mapping, decision, or procedure results?
- **Parameters:** What are the valid ranges, tables, and dependencies?
- **Processing order:** Which operation happens first, next, and last?
- **Conditions:** Are there different cases for numerology, channel, mapping type, or configuration?
- **Cross-references:** Which other clauses or specifications are referenced?
- **Implementation impact:** Which part of a transmitter, receiver, or protocol state machine does this affect?

Do not copy long sections of the standard into notes. Summarize the operation, retain the clause reference, and write down the equations and tables needed for implementation.

## 5. Version and release management

Every note and experiment should record:

| Field | Example |
|---|---|
| 3GPP release | Release 17 |
| Specification | TS 38.211 |
| Version | Exact version shown on the downloaded document |
| Clause | Exact clause/subclause |
| Download date | YYYY-MM-DD |
| Implementation status | Read / modeled / coded / validated |

The example release above is illustrative only. Select and record the actual baseline used for the project.

When a later specification version changes a parameter, table, or procedure, record the difference instead of overwriting the historical experiment assumptions.

## 6. Specification-to-code workflow

For each algorithm:

1. Locate the normative clause and any referenced tables.
2. Translate the clause into a block diagram or ordered pseudocode.
3. Define all inputs, outputs, dimensions, and parameter constraints.
4. Implement the smallest testable unit.
5. Test against a hand-calculated example or an independent reference.
6. Record any omitted options or simplifications.
7. Link the implementation and test results from the corresponding weekly note.

## 7. Useful distinction

- **Normative requirement:** behavior required by the selected 3GPP specification version.
- **Learning model:** a deliberately simplified model used to understand one mechanism.
- **Engineering implementation:** code that implements a stated subset of the specification.
- **Standards-compliant implementation:** an implementation that satisfies all applicable requirements for its declared scope.

Use these labels accurately in notes and reports.
