## Which Women Are Missing? Sex Ratios by Last Name in Electoral Rolls

Using the [Indian Electoral Rolls](https://github.com/in-rolls/electoral_rolls) (parsed data [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/MUEGDT)), we describe the ratio of male to female records by inferred last name. Differences can also reflect registration, parsing and naming practices. These ratios alone cannot tell us how many women are missing.

Well over 90 million women are 'missing' in just seven Asian countries (see  [here](https://kar.kent.ac.uk/11409/1/WW-missingwomen-05.pdf) and [here](https://web.archive.org/web/20130504072819/http://ucatlas.ucsc.edu/gender/Sen100M.html) among other places). India alone accounts for over 12M missing women under 19 (see [here](https://en.wikipedia.org/wiki/Missing_women#Estimates)). Worse, "the vast majority of missing women in India ... are of adult age." (see [here](https://www.econ.nyu.edu/user/debraj/Papers/AndersonRay.pdf) and [here](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3190369)). The situation in India is not alarming everywhere. The sex ratio is above 1.10 in Daman and Diu, Dadra and Nagar Haveli, Chandigarh, Delhi, Haryana, Punjab, Andaman and Nicobar Islands, Sikkim, and Uttar Pradesh and .92 in Kerala and .96 in Puducherry (based on 2011 census; see [here](https://en.wikipedia.org/wiki/List_of_states_and_union_territories_of_India_by_sex_ratio)). But coarse geographies like states---in India, a state can have 200M people---can hide a bunch. To address this gap, we exploit the electoral roll data to describe variation in sex ratios by last names.

### Data and Methods

The [preparation notebook](notebooks/last_sex_prepare_in_rolls_dataset.ipynb) starts with 598,064,094 rows. After age and missing-name exclusions, 585,348,533 remain. The final base has 402,376,386 rows across 31 state and territory labels. These counts need not represent unique people.

### Last Names

We use the last word of a name as a candidate last name.

Removing one-word names and last words shorter than two characters costs 179,295,355 rows. We then exclude 115,924 nonalphabetic last words and 3,560,860 estimated birth years before 1900.

We exclude eight rows recorded as third gender. We lack a comparable population denominator for estimating underreporting.

We drop missing house numbers and the codes `-` and `0` for the initial search. Consecutive equal house numbers form a group. Without locality keys these groups can split or combine households. A word must occur at least twice in one group of at most 20 rows. We then count it across the full base, including rows outside those groups, and require more than 2,000 occurrences. This does not establish sharing in 1,000 households.

We retain words with a pooled male-to-female ratio from 0.5 through 1.5, so the distribution is truncated by design. The notebook writes [retained words](data/best_guess_last_name.txt.gz) and [other words](data/last_name_failed_sex_ratio.txt.gz), including words eliminated before the ratio test. Use these compressed lists for this version. The older plain text lists differ.

### Script

* [Notebook](notebooks/last_sex_best_guess_last_name.ipynb)

### Results

For the [aggregate table](tabs/sex_ratio_by_last_name.csv), we require more than 10,000 rows per retained word before counting male and female records. The 1,126 words account for 74,225,951 male and female records out of 74,600,228 selected rows. The tables do not explain the remaining 374,277 rows. We plot the 50 highest ratios among the retained words.

![](figs/top50_imbalanced.png)

Some final words may be given names. The plot ranks words that passed the filters.

For the [birth-year table](tabs/sex_ratio_by_last_name_birth_year.csv), we start again from the base with retained words, require more than 500 rows per word and estimated birth year before tabulating sex, and remove 201 ratios above 4. Five of the 26,098 remaining cells lack a ratio. The table covers 1,000 words. The [interactive plot](figs/plot-hover.html) includes the 469 with a ratio in at least 25 years.

Estimated birth year is roll year minus recorded age. In this 2021 release, 934 cells have birth years after 2003, too recent for an adult even in 2021. Excluding these cells leaves 462 words meeting the plot rule. This check cannot correct the underlying ages or dates. The linked files preserve the original results.

### Authors

Suriyan Laohaprapanon and Gaurav Sood
