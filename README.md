# Statistical Analysis and A/B Testing

Two independent case studies by Sofiia Kogan using Yandex Practicum datasets. The notebook leads with a product experiment for the BitMotion Kit online store, followed by an observational comparison of reading and listening activity in Yandex Books.

## BitMotion Kit | Interface A/B test

Seven-day purchase conversion was **29.54% with the new interface vs 27.81% in control**. The difference was **+1.73 percentage points** (90% confidence interval +0.24 to +3.22 pp, one-sided p = 0.028, two-sided p = 0.057).

The event log shows tracking gaps on December 25 and 30–31. Among the 6,208 participants whose windows avoided the flagged dates, the estimated lift was +1.16 pp (one-sided p = 0.152). Recorded revenue per assigned user was 7.9% higher in treatment, with a 95% confidence interval for the absolute difference of −1.42 to +3.85 in recorded units.

**Decision.** Hold the rollout and repeat the experiment with verified event capture and a predefined rollout criterion. The observed lift was below the +3 pp target, and the result was weaker in windows outside the tracking gaps.

## Yandex Books | Reading and listening activity by city

Mean activity was **11.26 hours in Saint Petersburg vs 10.85 hours in Moscow** (one-sided Welch p = 0.332). Rank and log-transformed checks gave similar conclusions. The observed spread and sample sizes give approximately 80% power for a 2.4-hour difference.

**Decision.** Keep a shared engagement strategy. The data provide insufficient evidence of higher mean activity in Saint Petersburg to support city-specific targeting.

## Reproduce the analysis

1. Clone or download the project and open its folder.
2. Use Python 3.13. The notebook was tested with Python 3.13.5.
3. On macOS or Linux, create and activate a virtual environment, then install the pinned dependencies. Use `python3.13` in the first command if `python3` points to a different version.

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

   On Windows, activate the environment with `.venv\Scripts\activate` in Command Prompt.

4. Open [the notebook](Statistical_Analysis_and_AB_Testing_EN.ipynb) in a Jupyter-compatible editor, select the `.venv` Python kernel and run all cells. The notebook also includes saved tables and plots for viewing without running it.

The loader checks `data/` and the notebook directory for `ab_test_participants.csv`, `ab_test_events.zip` and `yandex_knigi_data.csv`. If any file is missing, it downloads that file from the original Yandex Practicum dataset URL in the notebook.

[Analysis notebook](Statistical_Analysis_and_AB_Testing_EN.ipynb) · [Pinned dependencies](requirements.txt)
