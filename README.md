# Who survived the Titanic?

A Python notebook that cleans and explores data on 891 Titanic passengers to see which characteristics went with survival.

![Survival by sex and class](figures/fig_sex_class.png)

## What the data shows

- **Sex mattered most.** 74% of women survived, against 19% of men.
- **Class mattered too, but differently for each sex.** Among women, survival dropped sharply in third class (97%, 92%, then 50%). Among men, it dropped after first class (37%, 16%, then 14%).
- **Boys did much better than men.** 57% of boys aged 12 and under survived, against 9% to 23% of older males.
- **Small families did best.** Families of two to four survived more often than people alone or in families of five or more.
- **Missing data was not random.** Age was unknown for 28% of third class but only 6% of second class, so deleting incomplete rows would have skewed the results.

These are patterns, not causes.

## What the notebook does

1. Checks the raw data for gaps, duplicate columns and odd values
2. Cleans it and explains each decision
3. Repeats the cleaning as a scikit-learn pipeline and checks that both give the same table
4. Compares the data before and after
5. Explores survival by sex, class, age, fare, family size and port

## Technologies

Python 3.12, Jupyter Notebook, pandas, NumPy, Matplotlib, seaborn and scikit-learn.

## Run it

```
pip install -r requirements.txt
jupyter notebook titanic_analysis.ipynb
```

The first run needs an internet connection, because seaborn downloads the data.

## Files

| File | What it is |
|---|---|
| `titanic_analysis.ipynb` | The analysis, with results |
| `titanic_clean.csv` | The cleaned table the notebook produces |
| `figures/` | Three of the charts |

## Background

By Mohanad Qasem. It began as an assignment for a data mining course at Bishop's University. An AI assistant helped draft the code, figures and text of the original, and helped edit this version.

The dataset comes from [seaborn](https://github.com/mwaskom/seaborn-data).

## Known limitations

- It prepares data for a prediction model but does not train one.
- The dataset covers 891 passengers and no crew.
- About 20% of ages were missing and were filled with the median for the same class and sex.
