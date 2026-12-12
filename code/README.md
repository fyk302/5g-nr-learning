# Code

This directory stores implementation code for the weekly learning modules.

## Suggested structure

```text
code/
├── matlab/
│   ├── common/
│   ├── week-02/
│   ├── week-03/
│   └── ...
├── gnuradio/
│   ├── week-15/
│   └── ...
└── python/
    └── utilities/
```

Directories can be added as the corresponding work begins; empty folders are not tracked by Git.

## MATLAB conventions

- Keep scripts short and move reusable operations into functions.
- Define units and parameter meanings near the configuration section.
- Use fixed random seeds for reproducible comparisons.
- Separate configuration, transmitter, channel, receiver, and metric calculation where practical.
- Avoid hidden workspace dependencies; scripts should initialize what they need.
- Save numeric results in CSV or MAT format and figures separately.
- Include a short header describing purpose, inputs, outputs, and run instructions.

## Validation

Before treating a result as verified:

1. Check dimensions and energy normalization.
2. Test a simple limiting case (for example, AWGN or a single path).
3. Compare one intermediate signal with an independent calculation.
4. Check that BER/BLER trends are physically plausible.
5. Record the number of trials and statistical limitations.

## Standards scope

A custom OFDM or link-level simulation is not automatically a complete NR implementation. State which TS 38.xxx procedures are implemented and which are simplified, omitted, or represented by placeholders.
