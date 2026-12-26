# Are there more goals in women's World Cup matches?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Do women's World Cup matches have more goals than men's?

- Is the difference changing?
- Do women's matches more often end with a big win?

## 2. Data and source
752 World Cup matches since 2002 (488 men, 264 women), including the men's World Cup of 2026. Source: international results by Mart Jürisoo ([men](https://github.com/martj42/international_results), [women](https://github.com/martj42/womens-international-results)), CC0.

## 3. Tools
Python, pandas, SciPy, Matplotlib

## 4. What I did
- Put the two tables together and kept only matches since 2002.
- Looked at the shape of the data before choosing a test.
- Used the Mann-Whitney test, because the goals are not normally distributed.
- Compared every tournament and the share of big wins.

## 5. What I found
**The test:** women's matches had 2.88 goals on average and men's 2.61, but this can still be luck (p = 0.083, my limit is 0.05).

![Goals](images/goals.png)

**Over time:** the gap is closing. In 2023 women's matches had fewer goals than the men's matches of 2022 and 2026.

![Tournaments](images/tournaments.png)

**Big wins:** 14% of women's matches end with a difference of four or more goals, against 5.5% of men's.

## 6. What was tricky in this project
- Goals are whole numbers with a long tail to the right. A t-test expects something closer to a normal distribution, so another test is better.
- The averages look clearly different, but the test does not confirm it. It is easy to say too much here.

## 7. Limits
- The scores include extra time.
- Matches in one tournament are not fully independent.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook world_cup_goals.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
