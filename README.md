# Naive Bayes Classification — NBA Player Longevity Prediction

## Project Overview
This project constructs a probabilistic Gaussian Naive Bayes classifier using historical NBA rookie dataset statistics (`extracted_nba_players_data.csv`). The objective is to evaluate initial performance indicators and predict binary career longevity—specifically, whether a prospect's career spans 5 or more years (`target_5yrs`).

## Target Class & Distribution Analysis
- **Target Variable:** `target_5yrs` (1 for career length >= 5 years, 0 for < 5 years)
- **Class Breakdown:**
  - Class 1 (Longevity): 831 players (62.01%)
  - Class 0 (Short Tenure): 509 players (37.99%)
- **Methodology Justification:** Due to the structural class imbalance favoring a 5+ year career baseline, an 80/20 train-test partition was executed using a stratified split. This guarantees that both training and testing datasets retain identical class weights, preventing structural validation bias.

---

## Model Evaluation Metrics

Evaluated on unseen test data ($N = 268$), the Gaussian Naive Bayes model produced the following performance metrics:

- **Overall Model Accuracy:** 63.81%
- **Precision (Class 1):** 80.00%
- **Recall (Class 1):** 55.42%

### Confusion Matrix Breakdown
- **True Negatives (TN):** 79 players (Correctly identified as short tenure)
- **False Positives (FP / "Busts"):** 23 players (Predicted longevity, actually fell short)
- **False Negatives (FN / "Missed Talent"):** 74 players (Predicted short tenure, actually achieved longevity)
- **True Positives (TP):** 92 players (Correctly identified as longevity assets)

---

## Front-Office & Scouting Stakeholder Analysis

### 1. Balancing Business Priorities: Precision vs. Recall
In professional scouting, classification errors have tangible financial and asset-management implications:
- **High Precision (80.00%): Preventing Draft Busts.** When the model flags a prospect as a 5+ year player, it is highly reliable—correct 4 out of 5 times. This protects a franchise from overcommitting guaranteed contracts or high draft equity on a "bust."
- **Low Recall (55.42%): Risk of Overlooking Talent.** The model is highly conservative; it fails to catch 44.58% of the players who actually survive in the league. Relying exclusively on this model means missing out on late-blooming roster additions or valuable role-players.

### 2. Primary Feature Drivers
The Gaussian Naive Bayes distribution means highlight that longevity models are heavily driven by three core player characteristics:
- **Volume Accumulation (`total_points`):** Core veteran pieces average **560.81** total points in their rookie year, compared to only **282.96** for short-tenure players.
- **Physical Output (`reb`):** Long-term assets significantly out-rebound brief assets (**3.54** to **2.21** RPG).
- **On-Court Impact (`efficiency`):** Roster-retaining players sustain an accelerated efficiency index (**0.39**) compared to displaced rookies (**0.35**).

---

## Critical Assessment of the "Independence Assumption"

### Definition & Basketball Context
The Gaussian Naive Bayes framework operates on the strict assumption of **class-conditional feature independence**. It assumes that the presence or value of a specific attribute is entirely unrelated to any other attribute, given the target outcome.

### Reality in Sports Analytics
This assumption is fundamentally violated by traditional basketball statistics. Box scores are heavily interdependent due to explicit underlying factors:
1. **Usage & Volume Constraints:** Features like `total_points` and turnovers (`tov`) are highly correlated ($r = 0.8397$). A player who controls the ball enough to accumulate high scoring totals inherently risks committing more turnovers. Naive Bayes incorrectly treats these as two separate, isolated signals.
2. **Positional Archetypes:** Defensive and interior features such as rebounds (`reb`) and blocks (`blk`) exhibit a sharp correlation ($r = 0.6997$) due to player height and court position.

### Impact on Model Reliability
Because of this correlation, the model suffers from "double-counting" evidence. When a rookie scores high, the model shifts its probability toward longevity based on `total_points`, and then shifts it *again* based on `tov` and `ast`. This causes the model's inner probability estimates to become overly confident and distorted, resulting in the conservative classification threshold reflected in the low recall score. 

### Final Rationale for Integration
**The model should be used as an asset screen, not an elimination tool.** Front offices should trust positive predictions to highlight reliable, high-floor targets. However, any negative prediction should be overridden by human scouting metrics to ensure the franchise does not drop late-blooming talent due to the model's rigid mathematical assumptions.