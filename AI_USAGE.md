# AI Usage

## 1. Tools used

- **Claude (Anthropic)**, through the chat interface: the main assistant for code suggestions, debugging, and reviewing the project against the assignment.

No AI tool ran code on my behalf in the notebooks. Every result in the notebooks comes from code that I ran and checked myself.

## 2. Tasks delegated to AI

| Task | What AI did | What I did |
|---|---|---|
| Q1 model design | Suggested generating spike times as the cumulative sum of ISIs, and the Exponential / Gamma distributions for the irregular and bursting neurons | Chose the parameters, added the refractory period and the minimal quiet gap after a burst, and wrote down the assumptions |
| Q1 analysis | Suggested the CV, the Fano factor and log-spaced ISI histograms | Added the fraction of ISIs < 10 ms and the median vs. mean ISI comparison, and interpreted the results |
| Q1 validation | Helped phrase the checks as `assert`s | Derived the expected values myself (see section 5) and chose the edge cases |
| Q2 cleaning | Wrote a first version of the regular expression for `Memory` and of the resolution parsing | Wrote the validation checks and decided how to handle combinations such as `SSD + HDD` |
| Q2 analysis | Suggested Spearman correlation and the Mann-Whitney test for skewed prices | Chose the three questions, controlled for RAM and laptop type, and wrote the interpretations |
| Plots | Helped with matplotlib details (log axes, jitter, bar labels) | Chose what each figure should show |
| Final review | Reviewed the code against the assignment PDF, split the work into the two required notebooks, and drafted the README | Checked every change and re-ran both notebooks from a clean state |

## 3. Examples of important AI-generated code

**Spike times from ISIs (Q1).** This guarantees ordered spike times and a minimal ISI by construction:

```python
def to_times(isis, T, t0=0.0):
    t = t0 + np.cumsum(np.maximum(isis, REF))
    return t[(t >= 0) & (t < T)]
```

**Parsing `Memory` into devices (Q2).** One match per storage device, so `128GB SSD + 1TB HDD` gives two rows:

```python
parts = df["Memory"].str.extractall(r"([\d.]+)(GB|TB) (SSD|HDD|Flash Storage|Hybrid)")
```

**Robust outlier score (Q2-D).** The residual of log(price) on log2(RAM), scaled by the median and MAD instead of the mean and SD, so the outliers do not hide themselves:

```python
z = (res - res.median()) / stats.median_abs_deviation(res, scale="normal")
```

## 4. How I verified the results

- **Q1: expected values from theory.** For every model parameter I wrote down the value the model *should* produce and compared it with a long simulation (2000 s) within 5% (Check 2). A KS test checks that the irregular ISIs are Exponential, and a figure overlays the simulated ISIs on the theoretical curve.
- **Q1: behaviour, not just "the code runs".** I checked that the regular neuron never skips a spike, that the bursting neuron has no ISIs between 20 and 100 ms, that recordings from 1 ms to 1000 s are valid, and that the same seed gives the same output.
- **Q1: classification on new data.** The thresholds were tested on realizations (seeds 200–299) that were not used to choose them.
- **Q2: every transformation is asserted.** For example, the number of storage devices found equals the number of `+` signs plus one, each storage type appears in `Storage type` exactly when it appears in the original text, and two examples were checked by hand (`128GB SSD + 1TB HDD` = 1128 GB, `1.0TB Hybrid` = 1000 GB).
- **Q2: numbers in the text.** I compared every number in the written interpretations with the printed outputs.
- **Reproducibility.** Both notebooks were re-run from start to end in a fresh session before submission.

## 5. Suggestions I challenged, changed or verified independently

**1. Expected CV of the irregular neuron (Q1).** The AI said a Poisson neuron has CV = 1, so the check should compare with 1. The check failed with 5% tolerance (measured 0.96). The reason is the refractory period: ISI = 2 ms + Exponential, so SD = 1/rate − REF = 48 ms while the mean is 50 ms, giving CV = 1 − rate·REF = 0.96. I changed the expected value to this formula, and the measured CV now matches it to three decimals.

**2. Spikes per burst (Q1).** The expected value was first set to 5 (the Poisson mean), but the code uses `max(2, Poisson(5))`, which raises the mean. I computed E[max(2, N)] = 5 + 2·P(N=0) + P(N=1) = 5 + 7e⁻⁵ ≈ 5.047 and used that instead.

**3. Removing outliers (Q2-D).** The AI's first suggestion was to remove all laptops above the IQR limit before analysis. I did not accept this without checking: I compared the mean, median, correlations and regression with and without them. The outliers are real high-end laptops that lie *on* the RAM–price trend, and removing them changes the correlations by less than 5%, so I kept them. I also found that the IQR rule on log(price) flags only 1 laptop instead of 28, which shows that most of them are simply the tail of a skewed distribution.

**4. Operating-system mapping (Q2-B).** A suggested mapping merged Chrome OS and Android into Linux, because both are based on Linux. I kept them as separate categories, since buyers see them as different products, and documented each mapping decision in a table.

**5. Portability found in the final review.** The review pointed out that my original data-loading code searched folders such as `Downloads` in the home directory, and that `select_dtypes("str")` works only in pandas 3. I changed the notebook to read the CSV from the repository folder and to detect text columns with `pd.api.types.is_string_dtype`, which does not depend on pandas 3, then re-ran it and confirmed that all results stayed identical.
