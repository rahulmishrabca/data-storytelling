# Data Storytelling

Business insight write-ups translating data findings into clear, actionable narratives.  
Each write-up covers the observation, investigation approach, findings, and recommendations.

---

## 📁 Write-ups

### 1. `01_funnel_anomaly_investigation.md`
**Funnel Anomaly — Sudden Drop in Postpaid Lead Conversions**

A week-on-week conversion rate drop of ~50% was detected across two BNPL product variants. This write-up walks through the full investigation: isolating the funnel stage, diagnosing rejection reasons, ruling out user quality issues, and tracing the root cause to a backend config change — all quantified with business impact sizing.

**Key insight:** Not every conversion drop is a demand problem. Stage-level rejection analysis revealed a silent technical failure as the true root cause.

---

## 💡 What These Write-ups Demonstrate

- Ability to **spot anomalies** in funnel data before they are escalated
- Structured **root cause analysis** — moving from symptom to cause systematically
- **Business impact quantification** — translating data findings into financial terms
- Clear **communication to stakeholders** — tech teams, product, and finance
- Distinguishing between **business problems vs system problems**

---

## 🛠️ Tools & Methods Used

- Trino SQL — stage-wise funnel queries, rejection reason breakdowns
- Excel — impact sizing, trend charts
- Window functions — rolling averages for anomaly baselining
- Stakeholder reporting — Slack summaries, written investigation notes

---

## 📌 Context

These analyses are from the **Postpaid BNPL lending** domain. All data, table names, and figures are anonymized. The investigation approaches and findings represent real analytical workflows applied to production lending funnels.
