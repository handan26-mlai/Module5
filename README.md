# Will the Customer Accept the Coupon?

Analysis of the [UCI in-vehicle coupon recommendation survey](https://archive.ics.uci.edu/dataset/603/in+vehicle+coupon+recommendation) (12,684 driving scenarios) to understand which drivers accept a coupon once it is delivered.

**Notebook:** [prompt.ipynb](prompt.ipynb)  
**Data:** [data/coupons.csv](data/coupons.csv)

## What was analyzed

1. Data cleaning: dropped the `car` column (99% missing) and fixed the `passanger` typo. Other missing values were under 2% and handled per analysis.
2. Overall acceptance: **56.8%** of coupons were accepted.
3. **Bar coupons** (41.0% accepted): acceptance compared across bar-visit frequency, age, passengers, occupation, marital status, restaurant habits and income.
4. **Independent investigation, coffee house coupons** (49.9% accepted): acceptance by habit, time of day, passenger, expiration, destination, weather, temperature, age and income, ranked with chi-square tests and Cramér's V.

## Summary of findings

**Bar coupons**
- Drivers who go to a bar more than 3 times a month accept **76.9%** of bar coupons, versus **37.1%** for everyone else (p ≈ 5e-27).
- Frequent bar-goers (more than once a month) with no kids in the car accept **71.3%**, versus **29.5%** for everyone else.
- Kids in the car sharply lower acceptance (21%). Cheap-restaurant habits and income were not significantly related to acceptance.

**Coffee house coupons**
- A driver's own coffee house habit is the strongest predictor: those who go at least monthly accept **66.0%**, versus **34.6%** of others (p ≈ 7e-86).
- Coupons delivered at 10AM or 2PM (59.7%), with friends or a partner in the car (59.4%), or valid for one day (58.5%) are accepted more often.
- Frequent customer + 10AM/2PM delivery + one-day coupon reaches **81.4%** acceptance (371 coupons).
- Acceptance is lowest when driving home (36%) and at 6PM or 10PM (about 41–42%).

## Recommendations

1. Target coupons at drivers who already visit that kind of venue; non-visitors rarely accept (19% for both bars and coffee houses).
2. Send coffee house coupons in the late morning or early afternoon, and avoid evening deliveries and drivers heading home.
3. Prefer one-day expiration over two-hour expiration for coffee house coupons (about 15 points higher).
4. Do not send bar coupons when children are in the car.

## Limitations and next steps

- The data are stated intentions from a survey, not actual redemptions.
- Survey bands are coarse (for example `1~3` visits per month), so thresholds such as "more than once a month" are approximations.
- The tests show association, not causation, and the combined segments were chosen after exploring the data.
- Next steps: build a predictive model (logistic regression or decision tree), repeat the analysis for carry out and restaurant coupons, and A/B test the timing and expiration recommendations.

## Repository contents

| Path | Description |
| --- | --- |
| `prompt.ipynb` | Analysis notebook with code, plots and written findings |
| `data/coupons.csv` | Survey data |
| `README.md` | This summary |

## Running the notebook

Requires Python with `pandas`, `numpy`, `matplotlib`, `seaborn` and `scipy`. Open `prompt.ipynb` in Jupyter or VS Code and run all cells from the repository folder so that `data/coupons.csv` is found.
