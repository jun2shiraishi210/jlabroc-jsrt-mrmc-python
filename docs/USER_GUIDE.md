# JLABROC/JSRT-MRMC Python - Beginner User Guide

This guide is for first-time users of JLABROC/JSRT-MRMC Python version 1.0.2. It explains how to install the package, run known examples, interpret the main outputs, and prepare your own input files.

> **Recommended first step:** Run `TestSample1`, `TestSample2`, and `TestSample3` before using your own data. Compare the displayed results with the files in `examples/expected_outputs/`.

## 1. What the software does

- **JLABROC** performs single-reader binormal ROC fitting from actually negative and actually positive rating data.
- **JSRT-MRMC** compares two systems in a multi-reader multi-case study. Reader-system AUCs are estimated with JLABROC, followed by the validated JSRT-MRMC jackknife/ANOVA procedure.
- Version 1.0.2 accepts both the numeric matrix format and the original JSRT-MRMC reader-block format.
- These are **legacy-method reproductions**, not implementations of LABROC4/LABROC5 maximum-likelihood fitting or a modern MRMC confidence-interval procedure. Read Section 6 before interpreting results.

## 2. Requirements and installation

Requirements: Python 3.10 or later (tested with Python 3.10-3.12), NumPy 1.24 or later, and SciPy 1.10 or later.

```bash
python --version
python -m pip install .
jlabroc_jsrt_mrmc --help
```

The help message should list the `jlabroc` and `mrmc` subcommands. On Linux distributions that enforce PEP 668, use a virtual environment or `pipx install .` if installation into the system Python is blocked.

## 3. JLABROC example: TestSample1

```bash
jlabroc_jsrt_mrmc jlabroc examples/jlabroc/TestSample1.txt
```

Expected final values:

```text
Negative N : 50
Positive N : 50
Fit points : 69
a          : 1.517405
b          : 0.852443
AUC        : 0.875909
```

## 4. JSRT-MRMC matrix example: TestSample2

```bash
jlabroc_jsrt_mrmc mrmc examples/mrmc/TestSample2.txt --readers 5 --negative 50 --positive 50
```

Expected key values:

```text
Mean AUC System 1 : 0.8647
Mean AUC System 2 : 0.8058
Difference        : 0.0589
95% CI            : (0.0371, 0.0807)
F                 : 13.2157
df                : (1, 9)
p                 : 0.005440
```

Rows are cases. Negative cases come first, followed by positive cases. For `R` readers, each row contains `2R` columns: all system-1 reader ratings followed by all system-2 reader ratings.

## 5. JSRT-MRMC legacy example: TestSample3

```bash
jlabroc_jsrt_mrmc mrmc examples/mrmc/TestSample3.txt --readers 5 --negative 50 --positive 50
```

`TestSample3.txt` contains the same 5-reader data as `TestSample2.txt`, but in the original JSRT-MRMC reader-block format. It should produce the same numerical MRMC results.

The canonical two-system separator is `* *`; version 1.0.2 also accepts a single `*` separator for robustness with historical sample files.

## 6. Statistical methods and interpretation: important limitations

### JLABROC is not LABROC4/LABROC5 maximum-likelihood fitting

The JLABROC algorithm uses the conventional binormal ROC model, but its
parameter-estimation method differs from Metz and colleagues' LABROC4 and
LABROC5. The JLABROC calculation:

1. Concatenates negative ratings followed by positive ratings and applies the
   legacy descending comparison-and-swap sort.
2. Adds one observation at a time to the cumulative false-positive or
   true-positive count, producing sequential empirical operating points.
3. Excludes points with FPF or TPF equal to 0 or 1.
4. Transforms each retained point using `x = Phi^-1(FPF)` and
   `y = Phi^-1(TPF)`.
5. Estimates `a` and `b` in `y = a + b*x` by **unweighted ordinary least
   squares (OLS)**, not maximum likelihood.
6. Calculates `AUC = Phi(a / sqrt(1 + b^2))`.

The empirical ROC points share underlying cases; their errors can be
correlated and heteroscedastic. Consequently, the JLABROC OLS parameter
estimates are **not interchangeable** with LABROC4/LABROC5 likelihood estimates.
Numerical agreement with the legacy JLABROC implementation establishes
software reproduction, not superiority or statistical equivalence of the
estimators.

### Tied ratings and input-order sensitivity

The default code preserves the original comparison-and-swap sorting sequence
for legacy numerical compatibility. This is **not a stable sort**. Tied
negative and positive ratings are processed one observation at a time rather
than as a single common threshold. Thus, even with the same set of ratings,
changing the order of cases with equal ratings **can alter the fitted ROC
points, binormal parameters, and AUC**. This is especially relevant to
discrete confidence scales. The software does not claim tie-invariant
estimation; users should preserve and document their input order.

### Interpretation of the JSRT-MRMC 95% CI

For reader `r`, let `d_r = AUC_(system 1, r) - AUC_(system 2, r)`. The
legacy 95% confidence interval printed by the software is

`mean(d) +/- t_(0.975, R-1) * sd(d) / sqrt(R)`,

where `sd(d)` is the sample standard deviation of the `R` reader-specific
differences. This **reader-based interval** is calculated separately from
the JSRT-MRMC jackknife ANOVA and does not explicitly account for variation
from sampling a different set of cases. It is **not the random-reader,
random-case MRMC ANOVA confidence interval**, and is **not algebraically
paired** with the reported MRMC F statistic and p-value. The interval may
exclude zero even when the MRMC F-test is not significant, or vice versa.

For the example in Section 4, `95% CI: (0.0371, 0.0807)` is this **legacy
reader-based CI**, not an MRMC-adjusted CI. The ANOVA result
`F = 13.2157`, `df = (1, 9)`, `p = 0.005440` is reported separately.
The CI is retained for numerical compatibility and should not be used as a
substitute for the MRMC ANOVA inference.

### Study-design scope

JSRT-MRMC expects **exactly two systems** (modalities, reconstruction methods,
or reading conditions), the same readers and cases under both systems, and
complete ratings with no missing reader-case-system observations. The legacy
ANOVA procedure is preserved for reproducibility; this software should not be
assumed to implement newer MRMC variance-estimation methods.

## 7. Using your own data

For JLABROC, place actually negative ratings before the first `*` separator and actually positive ratings between the first and second separators.

For JSRT-MRMC matrix input, use exactly `2R` columns for `R` readers, with negative cases first and positive cases second. Keep the same reader order for both systems.

## 8. Troubleshooting

| Problem | What to check |
|---|---|
| `python` is not recognized | Try `py` on Windows or `python3` on macOS/Linux. Confirm Python 3.10+ is installed. |
| `No module named jlabroc_jsrt_mrmc` | Run `python -m pip install .` from the repository root. On Linux with a PEP 668 error, use a virtual environment or `pipx install .`. |
| Input file not found | Check the current folder and path; quote paths containing spaces. |
| MRMC row/column error | Confirm `--readers`, `--negative`, `--positive`, and that a matrix has `2R` columns. |
| Legacy MRMC parse error | Confirm each `ReaderN` block has two numeric columns and the expected row counts. |
| JLABROC non-analyzable | Check for insufficient non-boundary ROC points or non-finite values. |

## 9. Optional full software checks

```bash
python -m pip install pytest
python -m pytest -q
python validation/run_validation.py --log validation/logs/validation_local.txt
python validation/simulation/run_simulation_validation.py --log validation/simulation/logs/simulation_validation_local.txt
```

The validation tolerances are numerical-equivalence criteria, not statistical significance thresholds.

## 10. Documentation and provenance

- [`QUICK_START.md`](../QUICK_START.md)
- [`QUICK_START_JA.md`](../QUICK_START_JA.md)
- [`docs/INPUT_FORMATS.md`](INPUT_FORMATS.md)
- [`examples/README.md`](../examples/README.md)
- [`examples/PROVENANCE.md`](../examples/PROVENANCE.md)

The beginner examples are copies of files already present in the validated v1.0.1 repository. The original files remain unchanged.
