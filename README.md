
# Is Extraversion Related to Emotional Stability?

A Python analysis of Big Five personality data, testing whether people who score higher in Extraversion also score higher in Emotional Stability.

- **Full report:** [Mini Project Example.pdf](Mini%20Project%20Example.pdf)
- **Code:** [Using Python.ipynb](Using%20Python.ipynb)


## Summary

Using a random sample of 300 respondents from a large public dataset, this project tests whether higher Extraversion is associated with higher Emotional Stability, using a Pearson correlation. See the full report for results.
## Research Question and Hypotheses

- **Question:** Do people who score higher in Extraversion also tend to score higher in Emotional Stability?
- **H1:** The two traits are positively related.
- **H0:** There is no relationship between the two traits.
- **Significance level:** α = .05

Previous studies disagree (some report a weak negative link, others a positive one), so this project tests the question in a new, independent sample.

## Data

- **Source:** [Open-Source Psychometrics Project](https://openpsychometrics.org/_rawdata/), *IPIP Big Five Factor Markers* (2016-2018, 1,015,341 responses)
- **Measure:** 50 questionnaire items rated 1 to 5. This project uses the 10 Extraversion items and the 10 Emotional Stability items.
- The raw file (`data-final.csv`) is too large for GitHub. Download it from the link above to run the code.

## Method

1. **Cleaned the data**
   - Treated answers of 0 as skipped and removed participants who skipped any of the 20 items: 1,015,341 → 949,614
   - Checked that all answers were between 1 and 5 (none invalid) and that no completion times were zero or negative (none found)
   - Kept one response per IP address (`IPC = 1`): 949,614 → **653,214**
2. **Drew a random sample** of 300 participants (random seed 42, so it is reproducible). A small sample was chosen on purpose, because with hundreds of thousands of rows even tiny correlations look "significant".
3. **Reverse-scored** negatively worded items (score = 6 minus the answer):
   - Extraversion: EXT2, EXT4, EXT6, EXT8, EXT10
   - Emotional Stability: EST1, EST3, EST5, EST6, EST7, EST8, EST9, EST10
4. **Calculated trait scores** as the mean of the 10 items per trait (range 1 to 5).
5. **Analysed** the data with a Pearson correlation, reporting *r*, the 95% confidence interval, *n*, and the *p*-value.

## Results

| Trait | Mean | SD | Min | Max |
|---|---|---|---|---|
| Extraversion | [M] | [SD] | [MIN] | [MAX] |
| Emotional Stability | [M] | [SD] | [MIN] | [MAX] |

Pearson correlation: **r(298) = [R], 95% CI [[CI_LOW], [CI_HIGH]], p [P_VALUE]**. [H0 was rejected and H1 was supported / H0 was not rejected.]

![Scatterplot of Extraversion and Emotional Stability](figure1.p<img width="841" height="393" alt="figure2" src="https://github.com/user-attachments/assets/a052fc8a-879f-46ee-927e-2a5aa5688208" />
<img width="567" height="432" alt="figure1 (1)" src="https://github.com/user-attachments/assets/487a4f25-0199-4435-b88d-a0622aecf44e" />
ng)

![Distributions of Extraversion and Emotional Stability scores](figure2.png)

## Limitations

- Self-reported, anonymous online data, so the sample may not represent all groups and answers may be affected by mood or self-presentation
- Cross-sectional design, so the study cannot show whether one trait influences the other
- Only one random sample of 300 was used, and a different sample could give slightly different results

## Next Steps

- Repeat the analysis with many random samples (or bootstrapping) to check how stable the result is
- Test whether age, gender, or country changes the relationship
- Explore how self-image and negative self-talk relate to Emotional Stability over time

## How to Run

```bash
pip install pandas scipy matplotlib
```

1. Download the dataset from the link above and put `data-final.csv` in the same folder as the notebook.
2. Open `Using Python.ipynb` in Jupyter or Google Colab.
3. Run all cells from top to bottom.

## Repository Files

```
├── README.md
├── Mini Project Example.pdf
├── Using Python.ipynb
└── Yuliia Novosilska Resume .pdf
```

## Tools

Python · pandas · SciPy · matplotlib · Google Colab

## Author

**Yuliia Novosilska**, Santa Monica College

Email: novosilska_yuliia01@student.smc.edu
