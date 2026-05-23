# Funnel Anomaly Investigation — Sudden Drop in Postpaid Lead Conversions

**Date of Investigation:** April 2026  
**Product:** Postpaid BNPL (Buy Now Pay Later)  
**Variants Affected:** Delite, Lite  
**Author:** Data & Business Analyst — Postpaid Team

---

## 📌 What Was Observed

During routine funnel monitoring in the first week of April 2026, a sharp decline in lead-to-conversion rate was flagged across the Delite and Lite product variants.

- Delite conversion rate dropped from **18.4% → 9.1%** (week-on-week)
- Lite conversion rate dropped from **14.2% → 7.8%** (week-on-week)
- Mini variant was unaffected — held steady at ~11%

The drop was not reflected in total lead volume (leads actually increased slightly), which ruled out a traffic or acquisition problem.

---

## 🔍 Investigation Approach

### Step 1 — Isolate the Stage

Built a stage-wise funnel query to check where leads were dropping out.

**Finding:** 68% of the drop was happening at the **Bureau Check** stage — leads were entering but not progressing to offer generation.

### Step 2 — Check Rejection Reasons

Queried the rejection reason breakdown for the Bureau Check stage in the affected week vs the previous week.

| Rejection Reason | Prev Week | Affected Week | Change |
|---|---|---|---|
| Low bureau score | 31% | 29% | ≈ stable |
| Bureau pull failure | 4% | 41% | 🚨 spike |
| Thin file / no history | 22% | 18% | ≈ stable |
| Policy rejection | 43% | 12% | ↓ drop |

**Finding:** Bureau pull failures jumped from 4% → 41%. This is a technical failure, not a credit quality issue.

### Step 3 — Confirm It's Not a User Quality Problem

Cross-checked new lead demographics (age band, city tier, income proxy) — no significant shift. The user profile entering the funnel had not changed.

### Step 4 — Timeline Correlation

Mapped the failure spike against system change logs.

**Finding:** A backend configuration change was deployed on April 3rd — one day before the conversion drop began. The change affected the bureau API timeout threshold, causing intermittent pull failures under load.

---

## 📊 Business Impact

| Metric | Value |
|---|---|
| Affected leads (Delite + Lite) | ~4,200 |
| Estimated lost conversions | ~380 accounts |
| Estimated credit limit deployed (lost) | ₹1.9 Cr (approx.) |
| Duration of impact | 6 days |

---

## ✅ Resolution & Recommendations

1. **Immediate:** Rolled back the bureau API timeout config to pre-April 3rd values — failure rate normalized within 24 hours
2. **Short-term:** Added a daily alert on bureau pull failure rate — threshold set at >8% triggers automated Slack notification to the tech team
3. **Long-term:** Recommended a retry mechanism for bureau pull failures so leads aren't permanently dropped on first failure

---

## 💡 Key Takeaway

> A conversion drop is not always a demand or credit quality problem. In this case, 100% of the drop was explained by a silent technical failure. Funnel stage monitoring with rejection reason breakdowns is essential to distinguish between business problems and system problems.

---

## 🛠️ Tools Used

- Trino SQL on Hive (stage-wise funnel query, rejection reason breakdown)
- Excel (impact sizing, timeline chart)
- Slack (stakeholder communication)
