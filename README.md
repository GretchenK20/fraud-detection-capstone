# Catching More Fraud Dollars Within a Fixed Review Budget

**Capstone Project · M.S. Data Analytics, Maryville University · Gretchen Kolthoff · December 2026**

A machine learning model and smarter review queue that help a small fraud team catch far more fraud dollars with the same number of analysts, while being upfront about what that means for honest customers.

**Jump to:** [Executive Summary](#executive-summary) · [Final Report & Video](#final-report--video) · [Interactive Dashboard](#interactive-dashboard) · [Results](#results) · [Reflection](#reflection-and-feedback) · [Ethical & AI Use Statement](#ethical-and-ai-use-statement) · [Contact](#contact)

| ~54% | 6× | 74% | 6.3× → 2.2× |
|---|---|---|---|
| of fraud dollars caught by the final system (~$246K in the test month) | the baseline's fraud dollars with the chosen model alone (33.6% vs. 5.4%) | fewer false alarms in the review queue (360 vs. 1,407) | how often honest Product C customers are flagged vs. average |

---

## Executive Summary

**Stakeholder:** Scarlett Smith, Fraud Strategy Manager at a mid-size U.S. card issuer. She owns the fraud rules, manages the analysts, and reports fraud losses to the Chief Risk Officer.

Scarlett's fraud team can only review about 2% of online card transactions each day, and today that review queue fills up with legitimate purchases while high-dollar fraud slips through. This is costly, since US cards account for about 26% of global card spending but nearly 42% of fraud losses, and every dollar of fraud costs US financial firms about $5.75 once investigation and customer impact are accounted for (LexisNexis Risk Solutions, 2025; Nilson Report, 2026). The goal of this project was to fill the same 2% review queue with at least 20% more fraud dollars than a simple baseline model.

The data comes from the IEEE-CIS Fraud Detection dataset from Kaggle, provided by Vesta Corporation: 590,540 real online card transactions over about six months, where 3.5% are confirmed fraud. I created new warning signs like how often a card was used in the past day and how unusual a purchase is for its product type, then compared four models by training them on the first five months and testing them on the final month they hadn't seen, judging each by fraud dollars caught rather than accuracy.

The chosen model, LightGBM, caught 33.6% of fraud dollars in the review queue, or about $154,000 in the test month, compared to 5.4% for the baseline. However, its mistakes fell unevenly, as honest Product C customers were flagged about six times more often than the average customer. To address this, I designed a final system that saves 20% of review slots for the largest potential losses and sends purchases from cards already linked to fraud to a quick verification step instead of an automatic decline. This system caught about 54% of fraud dollars and lowered how often honest Product C customers were flagged to about twice the average, though the total number of honest customers asked for a review or verification rose from 360 to about 840.

**Recommendations for Scarlett's team:**
1. Run a one-month supervised trial alongside the current rules, with an analyst approving every decline.
2. Size the review queue by staffing, reserving about 20% of slots for high-dollar risks.
3. Send cards linked to fraud to a one-time passcode check instead of declining them.
4. Attach a plain-language reason to every alert.
5. Retrain the model and check fairness monthly, since fraud patterns drift.

Since these results come from one month of public data, the dollar figures show the model's potential rather than guaranteed savings.

---

## Final Report & Video

- 📄 **[Read the final report (PDF)](Capstone_FinalReport_Kolthoff.pdf)**: business problem, data preparation, exploratory analysis, model comparison, recommendations, ethics, and the full code appendix
- 🎥 **[Watch the video presentation](https://cdnapisec.kaltura.com/p/2056961/sp/205696100/embedIframeJs/uiconf_id/32930981/partner_id/2056961?iframeembed=true&playerId=kaltura_player&entry_id=1_ys1in0bj)**

---

## Interactive Dashboard

📊 **[Open the Tableau Public dashboard](https://public.tableau.com/app/profile/gretchen.kolthoff/viz/Dashboard_Fraud/Overview)**

To help Scarlett explore the results on her own, I built a two-page interactive dashboard:

- **Overview:** answers the question she faces every day: how much fraud her team can catch with the staff she has. A slider sets the review budget from 0.5% to 10% of transactions, and a drop-down switches between the baseline, the random forest, both LightGBM versions, and the final system. Four summary boxes show fraud dollars caught, fraud cases caught, false alarms in the review queue, and honest customers inconvenienced. At the 2% budget, the final system catches 53.9% of fraud dollars compared to 33.6% for the chosen model alone.
- **Who Gets Flagged:** shows how often honest customers in each group are sent to review or asked to verify, compared to the average customer, by product, card type, device, or email provider.

I left overall accuracy off on purpose, since approving every transaction would already be 96.5% accurate while catching no fraud. The dashboard turns the model's results into a tool Scarlett can use to plan staffing, set review limits, and explain her decisions to her team and the Chief Risk Officer.

---

## Results

### What the data shows
- **Fraud is rare (3.5%)**, so accuracy is misleading: approving everything is 96.5% accurate and catches nothing.
- **Fraud shifts over time** (weekly rate of 1.85% to 5.06%), so every model was tested on a month it never saw.
- **Risk is concentrated:** 11.7% fraud for Product C vs. 2.0% for Product W.

![Class balance](fig1_class_balance.png)
![Weekly fraud rate over time](fig4_fraud_rate_over_time.png)
![Fraud rate by segment](fig5_fraud_rate_by_segment.png)

### Model comparison (riskiest 2% of the test month sent to review)

| System | Fraud dollars caught |
|---|---|
| Logistic regression (baseline) | 5.4% |
| Random forest | 25.8% |
| LightGBM, untuned (**chosen model**) | 33.6% |
| LightGBM, weighted toward large purchases | 42.6% |
| **Final system** (chosen model + smarter queue + verification step) | **53.9%** (95% range: 49.2%–58.3%) |

I chose the untuned LightGBM over the weighted version because it caught about 100 more fraud cases with about 100 fewer false alarms and was simpler to maintain. The final system then recovered the missing high-dollar fraud by filling 80% of review slots by fraud score and 20% by expected loss (score × amount).

![Fraud dollars captured by review budget](fig11_capture_curve.png)
![Confusion matrix](fig10_confusion_matrix.png)

---

## Reflection and Feedback

This capstone taught me that how a problem is framed matters as much as the model, since reframing my goal around fraud dollars caught within a fixed review budget changed my metric, my testing approach, and my final recommendation. I also learned that testing on future months matters more than tuning, as my baseline dropped to 5.4% on the final month while nine rounds of tuning barely changed my results. Through working with hidden columns, no card ID, and shifting fraud patterns, I gained skills in time-based validation, gradient boosting, SHAP explanations, fairness testing, and Tableau dashboards.

**How feedback shaped the work:** One key suggestion from peer feedback was to think through the trade-off between my two LightGBM models: the untuned model caught more fraud cases with fewer false alarms, while the dollar-weighted model caught more fraud dollars. This helped me see that the choice wasn't just about which model scored highest on my main metric, but about what matters most to Scarlett's team. Because of this, I kept the simpler untuned model and added a hybrid review queue and verification step, which raised fraud dollars caught to about 54%.

---

## Ethical and AI Use Statement

**Fairness:** Honest Product C customers were flagged 6.3 times more often than average. My final system lowered this to 2.2 times, though the total number of honest customers asked for a review or verification rose from 360 to 841.

**Privacy:** The data was anonymized by Vesta, but my stand-in card ID partly re-links a card's purchases, so a real bank would need to treat it as personal data.

**Transparency and oversight:** Only about 22% of the model's reasoning comes from features analysts can read. Following the ACM Code of Ethics and ISO/IEC 23894, I recommend keeping a person in the loop before any decline, attaching a plain-language reason to each alert, and checking fairness monthly.

**AI use:** I used Claude as a reviewer throughout this project and tested every suggestion against my data, accepting some (testing on later months, checking for known-fraud cards), modifying others (saving amount-weighting for the gradient-boosted model), and rejecting its recommendation to use the tuned model. All modeling decisions and interpretations are my own.

---

**Tools:** Python, pandas, scikit-learn, LightGBM, SHAP, matplotlib, Tableau Public, Claude

## Contact

**Gretchen Kolthoff** 
[LinkedIn](https://www.linkedin.com/in/gretchenkolthoff) · [GitHub](https://github.com/GretchenK20) · [gretchenkolt@icloud.com](mailto:gretchenkolt@icloud.com)
