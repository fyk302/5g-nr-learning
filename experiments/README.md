# Experiments and Results

This directory contains reproducible experiment records.

## Suggested structure

```text
experiments/
├── week-02/
│   └── numerology-ofdm/
│       ├── config.md
│       ├── results.csv
│       └── report.md
├── week-03/
└── ...
```

For each experiment, keep the configuration and interpretation close to the result. The corresponding source code should be linked from the report.

## Minimum experiment metadata

- Experiment ID
- Date and software version
- 3GPP release and specification versions
- SNR definition and power normalization
- Carrier/numerology parameters
- Modulation and coding parameters
- Channel model and noise assumptions
- Monte Carlo trial count and random seed
- Metrics, stopping conditions, and output files

Use [the experiment template](../templates/experiment-template.md).

## Data policy

Commit small, useful, reproducible outputs. For large generated files, preserve the scripts and configuration needed to regenerate them and document the external storage location. Do not commit credentials, private keys, personal data, licensed proprietary files, or large binaries without a clear reason.
