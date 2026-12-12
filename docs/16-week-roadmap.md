# 16-Week 5G NR Learning Roadmap

## Overall objective

Build a working understanding of the 5G NR physical layer, from the resource grid and OFDM waveform to coding, synchronization, channel estimation, MIMO, and link-level performance evaluation.

The sequence moves from **specification → mathematical model → MATLAB implementation → validation → engineering practice**.

The roadmap is a practical learning sequence, not a claim that every 3GPP procedure can be fully implemented in 16 weeks. Each week should leave behind a note, code or a clearly documented reason why implementation is deferred.

## Weekly plan

### Week 01 — 5G NR system overview

**Topics**
- 5G system architecture: UE, gNB, NG-RAN, 5GC
- Relationship between PHY, MAC, RLC, PDCP, RRC, and core network
- NR frequency ranges, duplexing concepts, and deployment scenarios
- What the physical layer is responsible for

**3GPP reading**
- TS 38.300: NR and NG-RAN overall description
- TS 38.211: introductory structure and terminology

**Practice**
- Draw the end-to-end protocol stack and identify the PHY/MAC boundary.
- Create a glossary of at least 30 frequently used NR terms.

**Deliverables**
- `notes/week-01-nr-overview.md`
- Protocol-stack diagram and glossary

### Week 02 — Numerology, frame structure, resource grid, and OFDM

**Topics**
- Subcarrier spacing and numerology μ
- Radio frame, subframe, slot, and OFDM symbol
- Resource element, resource block, and carrier grid
- Normal cyclic prefix and extended cyclic prefix where applicable
- CP-OFDM and the role of the FFT/IFFT

**3GPP reading**
- TS 38.211: frame structure, numerology, and resource-grid clauses

**Practice**
- Generate an OFDM waveform for at least two subcarrier spacings.
- Plot the resource grid and time-domain waveform.
- Verify the relationship between subcarrier spacing and useful symbol duration.

**Deliverables**
- `notes/week-02-numerology-ofdm.md`
- MATLAB scripts and waveform plots

### Week 03 — Modulation and physical-layer processing

**Topics**
- QPSK, 16-QAM, 64-QAM, and 256-QAM
- Gray labeling and constellation normalization
- Scrambling, modulation, layer mapping, and precoding concepts
- Resource-element mapping and OFDM modulation

**3GPP reading**
- TS 38.211: modulation, scrambling, and physical-channel processing clauses

**Practice**
- Implement QPSK and QAM mapping/demapping.
- Compare Gray and non-Gray labeling under AWGN.
- Verify average constellation energy and symbol error rate.

**Deliverables**
- `notes/week-03-modulation.md`
- Modulation/demodulation code and SER/BER plots

### Week 04 — CRC, LDPC, Polar coding, and rate matching

**Topics**
- Transport blocks, code blocks, and CRC attachment
- LDPC coding for shared-channel data
- Polar coding for relevant control information
- Segmentation, interleaving, rate matching, and rate recovery
- Code rate and effective coding overhead

**3GPP reading**
- TS 38.212: multiplexing and channel coding

**Practice**
- Explain the high-level transmit/receive coding chain.
- Implement or use a verified coding example for CRC and one channel-code family.
- Compare uncoded and coded BER/BLER under a controlled channel.

**Deliverables**
- `notes/week-04-channel-coding.md`
- Coding-chain block diagram and test results

### Week 05 — NR physical channels and physical signals

**Topics**
- Downlink: PBCH, PDCCH, PDSCH
- Uplink: PRACH, PUCCH, PUSCH
- Reference and synchronization signals
- Mapping physical channels/signals onto the resource grid

**3GPP reading**
- TS 38.211: physical channels and signals
- TS 38.212: corresponding channel coding and multiplexing

**Practice**
- Build a table comparing each physical channel by direction, purpose, and key associated signals.
- Map a simplified channel allocation onto a resource grid.

**Deliverables**
- `notes/week-05-physical-channels.md`
- Channel comparison table and resource-grid illustration

### Week 06 — Synchronization, cell search, SSB, and PBCH

**Topics**
- Initial cell search
- PSS and SSS sequence roles
- Physical Cell ID
- SS/PBCH block structure and beam-sweeping concepts
- PBCH processing and MIB delivery

**3GPP reading**
- TS 38.211: synchronization signals and SS/PBCH block
- TS 38.213: physical-layer procedures related to synchronization and broadcast
- TS 38.331: MIB information elements and RRC context

**Practice**
- Generate and correlate PSS/SSS sequences.
- Demonstrate detection under AWGN and frequency offset.
- Explain the information flow from SSB/PBCH to initial system information acquisition.

**Deliverables**
- `notes/week-06-cell-search-ssb.md`
- PSS/SSS generation and detection scripts

### Week 07 — PDCCH, CORESET, SearchSpace, and DCI

**Topics**
- Control-resource set (CORESET)
- SearchSpace and PDCCH monitoring
- CCE and REG concepts
- DCI purpose and common fields
- Relationship between control signaling and scheduled data

**3GPP reading**
- TS 38.211: PDCCH physical-channel processing
- TS 38.212: DCI coding
- TS 38.213: PDCCH monitoring and control procedures

**Practice**
- Draw a simplified CORESET and candidate-monitoring example.
- Trace how DCI conveys scheduling information to a UE.

**Deliverables**
- `notes/week-07-pdcch-dci.md`
- CORESET/SearchSpace diagram and DCI field notes

### Week 08 — PDSCH and downlink data reception

**Topics**
- PDSCH processing chain
- MCS, modulation order, target code rate, and transport-block size
- Resource allocation and layers
- HARQ process basics and soft combining
- From DCI scheduling to decoded transport block

**3GPP reading**
- TS 38.211: PDSCH mapping and processing
- TS 38.212: DL-SCH coding
- TS 38.214: PDSCH procedures and transport-block-related rules

**Practice**
- Implement a simplified PDSCH link under AWGN.
- Plot BER and BLER versus SNR for at least two modulation/coding configurations.
- Document every simplification relative to the standard.

**Deliverables**
- `notes/week-08-pdsch.md`
- Downlink link-level simulation

### Week 09 — DM-RS, PT-RS, and channel estimation

**Topics**
- DM-RS purpose and mapping
- PT-RS purpose and phase-tracking motivation
- Channel estimation: LS and a basic interpolation method
- Equalization: ZF and MMSE
- Effects of pilot density, Doppler, delay spread, and SNR

**3GPP reading**
- TS 38.211: reference-signal sequences and mapping
- TS 38.214: relevant data-channel procedures

**Practice**
- Generate a simple DM-RS pattern.
- Estimate a frequency-selective channel and compare LS with an improved estimator.
- Compare ZF and MMSE equalization.

**Deliverables**
- `notes/week-09-reference-signals-channel-estimation.md`
- Channel-estimation and equalization comparison plots

### Week 10 — NR receiver chain and link-level evaluation

**Topics**
- Receiver synchronization and FFT processing
- Resource extraction and channel estimation
- Equalization, soft demapping, descrambling, and decoding
- Noise variance and LLR conventions
- BER, BLER, throughput, and confidence from Monte Carlo trials

**3GPP reading**
- Review relevant clauses from TS 38.211, 38.212, and 38.214

**Practice**
- Assemble a modular receiver for the simplified downlink chain.
- Check each block independently with unit tests or known input/output vectors.
- Produce reproducible BLER-versus-SNR curves.

**Deliverables**
- `notes/week-10-nr-receiver-link-level.md`
- End-to-end simulation scripts and test report

### Week 11 — PRACH and random access

**Topics**
- Purpose of random access
- PRACH preamble and sequence concepts
- Random-access occasions and configuration
- Four-step random access at a high level
- Timing acquisition and the role of the random-access response

**3GPP reading**
- TS 38.211: PRACH
- TS 38.213: random-access-related physical procedures
- TS 38.321: MAC random access procedure

**Practice**
- Generate a simplified PRACH-like sequence and study correlation-based detection.
- Draw the four-step random-access message flow.
- Distinguish physical-layer processing from MAC procedure logic.

**Deliverables**
- `notes/week-11-prach-random-access.md`
- Sequence detection experiment and procedure diagram

### Week 12 — PUSCH, PUCCH, UCI, and SRS

**Topics**
- Uplink shared and control channels
- Uplink data coding and modulation
- UCI multiplexing and transmission
- Sounding reference signal (SRS)
- Uplink resource allocation and power-control concepts

**3GPP reading**
- TS 38.211: PUSCH, PUCCH, and SRS
- TS 38.212: UL-SCH and UCI coding/multiplexing
- TS 38.213 and 38.214: relevant uplink procedures

**Practice**
- Build a simplified PUSCH transmit/receive chain.
- Study how reference signals support uplink channel estimation.
- Compare uplink and downlink processing chains.

**Deliverables**
- `notes/week-12-uplink-channels.md`
- Uplink simulation and comparison notes

### Week 13 — MIMO, precoding, and CSI

**Topics**
- MIMO channel models and spatial layers
- Rank, precoding, and codebooks
- CSI: CQI, PMI, and RI
- Beam management concepts
- Impact of channel knowledge on throughput

**3GPP reading**
- TS 38.211: layer mapping and precoding-related physical processing
- TS 38.214: CSI reporting and data procedures
- TS 38.215: physical-layer measurements

**Practice**
- Simulate a small 2x2 MIMO channel.
- Compare single-stream and spatial-multiplexing performance.
- Explore ZF and MMSE detection.

**Deliverables**
- `notes/week-13-mimo-csi.md`
- MIMO detector comparison

### Week 14 — Link adaptation, HARQ, BLER, and throughput

**Topics**
- MCS selection and link adaptation
- Transport-block size and resource overhead
- HARQ retransmission and soft combining
- BLER target and throughput trade-offs
- Goodput versus raw physical-layer rate

**3GPP reading**
- TS 38.214: MCS tables, TBS determination, and relevant procedures
- TS 38.213: HARQ-ACK and control procedures
- TS 38.212: rate matching and coding details

**Practice**
- Generate BLER curves for multiple MCS values.
- Implement a simple link-adaptation rule based on estimated channel quality.
- Compare throughput with and without HARQ in a controlled simulation.

**Deliverables**
- `notes/week-14-link-adaptation-harq.md`
- BLER/MCS/throughput analysis

### Week 15 — GNU Radio and SDR practice

**Topics**
- GNU Radio flowgraph model
- Sample rate, complex baseband I/Q, and buffering
- OFDM synchronization and receiver blocks
- SDR hardware constraints and RF impairments
- Difference between a custom OFDM demonstration and a standards-compliant NR implementation

**Reference reading**
- GNU Radio official documentation
- TS 38.101 and TS 38.104 for UE/base-station RF requirements, as needed

**Practice**
- Build a basic OFDM transmitter and receiver flowgraph.
- Validate synchronization and constellation recovery in a simulated or cabled setup.
- Record hardware, sample rate, center frequency, gain, and safety constraints if SDR hardware is used.

**Deliverables**
- `notes/week-15-gnuradio-sdr.md`
- GNU Radio flowgraph and test record

### Week 16 — Integrated NR link-level mini-project

**Project target**

Build a reproducible, simplified NR downlink link-level simulation that connects the major blocks learned in the previous weeks.

**Suggested chain**
1. Transport block generation
2. CRC attachment
3. Channel coding and rate matching
4. Scrambling and modulation
5. Resource mapping with reference signals
6. OFDM modulation
7. Channel and AWGN
8. Synchronization / OFDM demodulation
9. Channel estimation and equalization
10. Soft demapping, rate recovery, and decoding
11. CRC check and BLER calculation

**Evaluation**
- BLER versus SNR
- At least two MCS/modulation configurations
- Perfect-CSI versus estimated-CSI comparison
- Runtime and Monte Carlo trial count
- Reproducibility check using a fixed random seed

**Deliverables**
- `notes/week-16-final-project.md`
- Complete runnable code
- Configuration file and result data
- Figures and a concise technical report

## Weekly completion checklist

A week is considered complete when:
- [ ] The assigned specification sections have been read and recorded.
- [ ] The key concepts are explained in the learner's own words.
- [ ] Equations, assumptions, and parameter definitions are documented.
- [ ] Code or a justified non-coding deliverable is included.
- [ ] Results have been checked against an independent expectation or reference.
- [ ] Figures and raw result data are saved where applicable.
- [ ] Limitations and open questions are recorded.

## Important implementation principle

The 3GPP specification defines normative behavior. A learning simulation may simplify implementation details, but each simplification must be stated. Do not label a simplified OFDM simulation as a fully standards-compliant 5G NR implementation.
