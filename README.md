# Mobile Sensing of Everyday Computer Work (UCSD ExtraSensory)

**Authors:** Srikantth Gentela and Thaarak Sriram

<!-- AI-disclosure statement: We used generative AI on the GitHub Pages website for formatting code and rendering everything on the front end. We also used a combination of lecture notes and AI to help us understand some top topics better and for research.-->


## Introduction

**Research question.** How much does recorded phone app activity change between seated computer work and other seated activities, and how consistent is that change across people?

We chose the ExtraSensory dataset because both of us are very passionate about productivity and how technology has been impacting our lives. Thaarak is a frequent listener of the Hubermann Labs podcast, where Dr.Hubermann talks about many different aspects of productivity including technology and productivity and how it can have an impact on the human brain. Srikantth is a user of the screen-time app ScreenZen, which blocks apps on your phone in a way more sophisticated manner than Apple's screen-time limiters using psychological strategies. We’ve both tried to check our phones less while working. Srikantth uses ScreenZen to limit Snapchat, YouTube, Instagram, and TikTok because a quick check can turn into a stretch of scrolling. Phone usage is something we have both tried to reduce significantly because we saw the negative impact of it on our daily work schedules. This is why we were especially curious about the phone usage of other UCSD students during times when they are supposed to be focused on doing work. So, in order to explore this, we looked at one-minute recording windows from the [UC San Diego ExtraSensory](https://extrasensory.ucsd.edu/) dataset. Each participant contributed many windows, so we measured rates within people and then compared those rates from person to person. We think this is a question that people, espeically students should care about because phone sensors are already collecting these signals in everyday life. If app activity are able to reliably categorize computer work, context-aware systems could adapt without asking users to label every minute.

Dataset citation. Vaizman, Y., Ellis, K., & Lanckriet, G. (2017). Recognizing Detailed Human Context In-the-Wild from Smartphones and Smartwatches. *IEEE Pervasive Computing, 16*(4), 62–74. [Original paper](https://doi.org/10.1109/MPRV.2017.3971131)

The cleaned comparison sample used for exploration and hypothesis testing includes 26 participants with usable app-state readings in both seated conditions. The full archive has 377,346 windows from 60 participants.

| Column | Role |
| --- | --- |
| Participant ID | Pairs the two conditions within a person |
| `label:SITTING` | Keeps the analysis in seated windows |
| `label:COMPUTER_WORK` | Separates computer work (1) from other seated activity (0) |
| `discrete:app_state:is_active` | Whether the recorded app state is active |
| `discrete:app_state:missing` | Whether the app state was unavailable |
| `raw_acc:magnitude_stats:mean` | Mean phone acceleration magnitude |
| `discrete:time_of_day:between9and15` | Indicator for the 09:00–15:00 time band |

## Data Cleaning and Exploratory Data Analysis

### Cleaning

We keep seated windows with an explicit computer-work label of 0 or 1. An unknown activity label leaves the comparison group unknown, so those rows are excluded from the seated comparison. A numeric app-active value counts as usable only when `discrete:app_state:missing` is 0.

There is one important detail that we realized during the data-generating process: many rows flagged as missing still store a numeric 0 in the app-active column. Treating those zeros as real “inactive” readings would invent data. Applying the missing-state flag removes 41,292 seated windows and leaves 26 participants with usable windows in both conditions. Those 26 people are the ones that we ended up doing an analysis on.

Head of the cleaned comparison table:

| Participant | Seated condition | App active |
| ---: | --- | ---: |
| 1 | Other seated activity | 0 |
| 1 | Other seated activity | 1 |
| 1 | Other seated activity | 1 |
| 1 | Other seated activity | 1 |
| 1 | Other seated activity | 0 |

### Univariate view

Each of the 26 participants contributes one change in app-active rate. The median change is −0.84 percentage points, and the largest increase is +28.79 percentage points.

<div class="figure">
<iframe frameborder="0" height="420" src="assets/plots/univariate-rate-change.html" width="800"></iframe>
</div>

<p class="caption">App-active rates were lower during computer work for 19 of the 26 participants and higher for seven, compared with their rates during other seated activities.</p>

### Bivariate view

Comparing the two rates for each person shows that app activity is lower during computer work for 19 participants and higher for 7.

<div class="figure">
<iframe frameborder="0" height="420" src="assets/plots/aggregate-rates.html" width="800"></iframe>
</div>

<p class="caption">Equal-weighted participant means by seated condition. The two averages are almost the same.</p>

We thought it was really interesting how for 19 of the 26 people, the app was active less often during computer work. The average barely changed because a few larger increases offset many of those decreases. We would have thought that the app would be way more often during computer work time because people don't end up actually doing work for the most part because attention spans have reduced considerably for people our age.

### Interesting aggregate

We first computed every person’s app-active share within each condition, then averaged those shares across the 26 participants so people with more windows don't end up dominating.

| Seated condition | Participants | Usable windows | Mean participant app-active rate (%) |
| --- | ---: | ---: | ---: |
| Other seated activity | 26 | 42,528 | 6.54 |
| Seated computer work | 26 | 20,223 | 6.34 |

The mean paired change is −0.20 percentage points. A few large increases offset many smaller decreases, so the average difference is tiny even though individual people can look different.

## Assessment of Missingness

### NMAR

One thing that could potentially be an NMAR variable is the computer-work label itself. If people are less likely to open the labeling interface while doing work on a computer, the chance that a window is unlabeled can depend on the unobserved activity. A computer-use log or timestamped diary on its own could help explain which windows were missed and could move that missingness toward MAR instead.

For the recorded app-active indicator, the most obvious pattern in this seated sample looks more like missingness that depends on the observed variable: phone platform.

### Missingness dependency tests

We start from seated windows with a label that we know for computer-work (104,043 windows, where 41,292 had a missing app state). Platform labels come from the ExtraSensory dataset's official partition files.

**Test 1 · Platform (dependency found)**

**Null**: Mean participant missingness rates are the same on Android and iPhone.

**Alternative**: the means differ.

**Statistic**: absolute difference in mean missingness rates.

**Result**: Android mean missingness 100% (19 people), iPhone 0% (26 people), add-one permutation p ≈ 0.00010. We reject the null at α = 0.05. App-state missingness depends strongly on platform in this sample.

<div class="figure">
<iframe frameborder="0" height="420" src="assets/plots/missingness-platform.html" width="800"></iframe>
</div>

<p class="caption">In the labeled seated sample, the average participant-level app-state missingness rate was 100% for Android and 0% for iPhone.</p>

After we checked missingness by phone platform, the drop from 44 people to 26 made sense. We realized our comparison described iPhone participants who had usable readings during both seated activities.

**Test 2 · Seated activity within a person (no dependency found)**

**Null**: mean within-person missingness difference between computer work and other seated activity is zero.

**Alternative**: it differs from zero.

**Statistic**: absolute value of the mean within-person difference in missingness rates.

**Result**: All 44 paired participants had identical missingness rates in both conditions. The observed statistic and every permuted statistic were zero, giving p = 1. We fail to reject the null.

Of those 44 people, 18 Android participants were missing app state in both conditions. The remaining 26 iPhone participants are the complete cases used in Steps 2 and 4.

## Hypothesis Testing

We compared every participant’s app-active rate during seated computer work with their rate during other seated activities.

- **Null hypothesis:** The mean within-person difference is zero.
- **Alternative hypothesis:** The mean within-person difference is not zero.
- **Test statistic:** Absolute value of the mean paired difference, in percentage points.
- **Procedure:** Two-sided paired permutation test with 10,000 sign flips and an add-one p-value. Significance level 0.05.

We compared the two rates within each person because people can have different levels of app activity to begin with. Averaging the paired differences gives each person equal weight. We took the absolute value of that average because we wanted to detect either an increase or a decrease during computer work.

| Result | Value |
| --- | ---: |
| Paired participants | 26 |
| Observed mean difference | −0.1976 pp |
| Test statistic \|mean difference\| | 0.1976 pp |
| Add-one p-value | 0.9122 |

<div class="figure">
<iframe frameborder="0" height="420" src="assets/plots/hypothesis-null.html" width="800"></iframe>
</div>

<p class="caption">The dashed line is meant to show the observed absolute mean difference of about 0.20 percentage points. About 91% of the simulated differences were at least as large.</p>

At α = 0.05 we fail to reject the null. These data give little evidence of a systematic average difference in recorded app-active rates between seated computer work and other seated activity for the iPhone participants with usable readings in both conditions.

## Framing a Prediction Problem

**Prediction question.** Can phone sensors identify seated computer work for a participant the model has never seen before?

This is binary classification. The response is `label:COMPUTER_WORK` (1 = computer work, 0 = other seated activity). We evaluated this on seated windows with an explicit label and included both Android and iPhone participants.

We chose `label:COMPUTER_WORK` because it tells us whether a seated window was labeled as computer work. That is the activity we want to identify from phone measurements for people the model has never seen before.

At the end of each one-minute window, we predict whether it involved computer work, assuming we already know the person was siting. The model uses only sensor measurements and time-of-day information that it has knowledge of at that point. We use activity labels to select seated windows and provide the ground truth for training and evaluation.

Because Step 3 showed app state was unavailable for Android windows in this cohort, the baseline uses two features that are available on both platforms:

| Feature | What it measures |
| --- | --- |
| `raw_acc:magnitude_stats:mean` | Mean acceleration magnitude over the window |
| `discrete:time_of_day:between9and15` | Whether the window falls in the 09:00–15:00 band |

**Metric:** The primary metric that we looked at was computer-work F1, which balances precision and recall for the minority/positive class. About 33.65% of eligible windows are computer work, so plain accuracy can look alright while missing the class that we actually care about. We also report balanced accuracy to show how well the model recognizes both classes.

**Split:** The participant-grouped split that we ended up stratifying by platform were 33 training participants and 12 held-out participants (104,043 eligible windows).

## Baseline Model

The baseline is logistic regression in a single scikit-learn pipeline.

It uses one quantitative feature, mean phone acceleration, and one nominal feature, the yes-or-no indicator for the 09:00–15:00 time band. It uses zero ordinal features.

| Feature | Type | Encoding / transform |
| --- | --- | --- |
| Mean acceleration | Quantitative | Training-median imputation, then standardization |
| 09:00–15:00 indicator | Nominal binary | Training-mode imputation; already coded 0/1 |

Class weights are balanced because computer-work windows are less common. On the 12 held-out participants (24,710 windows):

| Model | F1 | Precision | Recall | Balanced accuracy |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression baseline | 0.478 | 0.475 | 0.480 | 0.561 |
| Always predict computer work | 0.574 | 0.403 | 1.000 | 0.500 |

We decided that the baseline was a useful starting point, but its F1 is still below a very important rule of being always positive. That tells us two sensor features alone are not enough for a strong detector yet.

## Final Model

### New features

We ended up deciding to keep the baseline inputs and then come up with three more signals available by the end of the window:

| New feature | Why it may help |
| --- | --- |
| Acceleration spread | 75th − 25th percentile of the acceleration magnitude. Captures typical phone movement while limiting one brief jolt. A phone on a desk during computer work may look different from a phone handled during other sittings. |
| Location spread | Euclidean combination of latitude and longitude standard deviations. Some seated activities happen while moving; computer work usually ends up being a seated activity. |
| Cyclic time of day | Sine and cosine of the midpoint of the reported six-hour band, so overnight wrap-around stays smooth. Work and leisure sitting can follow different schedules. |

### Model search

We compare regularized logistic regression with histogram gradient boosting using four cross-validation folds, keeping each training participant in one fold. We select the model with the highest mean computer-work F1 across the folds.

- Logistic regression: `C ∈ {0.1, 1, 10}`
- HistGradientBoosting: `max_leaf_nodes ∈ {7, 15}`, `min_samples_leaf ∈ {100, 500}`, `learning_rate ∈ {0.05, 0.10}`

**Selected model: **HistGradientBoostingClassifier with `{learning_rate: 0.1, max_leaf_nodes: 7, min_samples_leaf: 500}` and mean grouped validation F1 0.495.

### Held-out improvement

| Model | F1 | Precision | Recall | Balanced accuracy |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression baseline | 0.478 | 0.475 | 0.480 | 0.561 |
| Always computer work | 0.574 | 0.403 | 1.000 | 0.500 |
| Final boosted model | 0.507 | 0.463 | 0.559 | 0.561 |

Final-model confusion matrix on the holdout:

|  | Predicted other seated | Predicted computer work |
| --- | ---: | ---: |
| Actual other seated | 8,296 | 6,456 |
| Actual computer work | 4,387 | 5,571 |

On the same held-out participants, computer-work F1 increased from 0.478 to 0.507. Both models rounded to 0.561 balanced accuracy. Recall rises while precision dips slightly. The engineered movement, location, and timing features give the model more room to separate everyday seated contexts than acceleration and one time band alone.

Our final model caught more computer-work windows than our first model. What made us pause was that guessing “computer work” every time still scored higher on F1. That rule catches every work window and also labels every other seated window as work. Looking at both F1 and balanced accuracy helped us see that tradeoff.

## Fairness Analysis

**Question.** Does the final model catch computer-work windows at different rates for Android and iPhone participants?

We compare recall on the held-out set: five Android and seven iPhone participants.

- **Null hypothesis:** Android and iPhone recall are equal.
- **Alternative hypothesis:** Recall differs by platform.
- **Statistic:** Absolute difference in platform recall (percentage points).
- **Significance level:** 0.05.
- **Procedure:** Exact permutation over assignments of the 12 held-out participants into groups of 5 and 7, keeping each person’s windows together.

| Platform | Participants | Work windows | Work windows found | Recall (%) |
| --- | ---: | ---: | ---: | ---: |
| Android | 5 | 1,928 | 1,077 | 55.86 |
| iPhone | 7 | 8,030 | 4,494 | 55.97 |

Signed gap (iPhone − Android): +0.10 percentage points. Exact two-sided p = 1.0000.

<div class="figure">
<iframe frameborder="0" height="420" src="assets/plots/fairness-permutation.html" width="800"></iframe>
</div>

<p class="caption">Exact permutation distribution for the absolute recall gap. The observed gap is not unusual under platform-label shuffling.</p>

We **fail to reject** equal recall at α = 0.05. We found no statistically detectable recall difference in this 12-person holdout. Participants with more labeled computer-work windows contributed more to the estimate.

We originally started this project because we’ve both made a conscious effort to check our phones less while working. After looking at things like screen-time apps, and podcasts that educated us on the negative effects that short-form scrolling has on attention-span and dopamine, we realized how important making changes to our daily work schedule was in order to increase our productivity. After all the data analysis work that we did with the UCSD ExtraSensory dataset, we noticed that the average app-active rate barely changed between computer work and other seated activities. Now we’re curious what we’d learn from a study that records when someone actually pauses their work to check their phone. There are so many variables and factors that we can think of that would have an impact on this. Things like time of day, amount of sleep, or even physical factors like if they went to the gym or didn't have a meal that day.
