# Repository Workflow

## 1. One learning topic, one traceable record

Each weekly topic should connect four things:

1. Specification clauses
2. Learning note
3. Code or implementation artifact
4. Experiment configuration and results

A reader should be able to move from a plotted result back to the script and parameter set that generated it.

## 2. Naming conventions

Recommended names:

- Notes: `notes/week-XX-short-topic.md`
- MATLAB scripts: `code/matlab/week-XX_short_topic.m`
- MATLAB functions: descriptive snake_case names
- Experiments: `experiments/week-XX/experiment-name/`
- Figures: `figures/week-XX/figure-description.png`
- Data: `results/week-XX/experiment-name/`

Use zero-padded week numbers (`01` to `16`) so files remain in learning order.

## 3. What to include in a code submission

Every non-trivial simulation should include:

- Purpose and short description
- Required MATLAB / GNU Radio / Python version
- Main parameters and units
- Random seed, if randomness is used
- How to run the script
- Expected outputs
- Any known simplifications or limitations

Avoid machine-specific absolute paths. Use relative paths or derive paths from the script location.

## 4. What to include in an experiment record

At minimum, record:

- Experiment ID and date
- Specification release and versions
- Channel and noise assumptions
- Waveform and numerology parameters
- Modulation and coding configuration
- SNR definition and normalization convention
- Number of Monte Carlo trials
- Random seed
- Metrics and stopping conditions
- Result file names and conclusions

See [the experiment template](../templates/experiment-template.md).

## 5. Result management

Prefer committing:
- Source code
- Small configuration files
- CSV summaries
- Lightweight plots
- Concise result reports

Large raw datasets, generated binaries, recordings, or proprietary material should not be committed automatically. If a result is too large, document how to regenerate it and where it is stored.

## 6. Learning session workflow

At the end of a learning session, summarize:

- What was learned
- Which specification clauses were covered
- What code was written or changed
- What was tested
- What the result shows
- What remains unclear
- The next concrete task

The repository should preserve verified learning outcomes, not every intermediate scratch file.
