# TaskFlow SaaS Product Analytics — Mixpanel Implementation

&gt; **End-to-end product analytics implementation** — from raw CSV data to Mixpanel dashboards that drive business decisions.

[![Mixpanel](https://img.shields.io/badge/Mixpanel-Analytics-purple)](https://mixpanel.com)
[![SQL](https://img.shields.io/badge/SQL-MySQL-blue)](https://mysql.com)
[![Data](https://img.shields.io/badge/Data-CSV%20Import-green)](https://csv.org)

---

## Dashboard Preview & Link

<img width="931" height="419" alt="Screenshot 2026-06-20 002852" src="https://github.com/user-attachments/assets/093deef6-e362-43be-b987-ab7d1fe87100" />
<img width="932" height="332" alt="Screenshot 2026-06-20 002938" src="https://github.com/user-attachments/assets/c6e70bef-f388-4a5e-b092-98a907d2b6c0" />

LINK: https://mixpanel.com/p/PZvAphUciwc5rSh1Hi9UmX


*5-card Mixpanel dashboard covering Acquisition, Onboarding Funnel, Day-7 Retention, and Channel Quality Analysis.*

---

## Table of Contents

- [Business Problem](#-business-problem)
- [Data Pipeline](#-data-pipeline)
- [Mixpanel Setup](#-mixpanel-setup)
- [Tracking Plan](#-tracking-plan)
- [Dashboards Built](#-dashboards-built)
- [Key Insights](#-key-insights)
- [Technical Implementation](#-technical-implementation)
- [Results & Impact](#-results--impact)
- [Files](#-files)

---

## Business Problem

TaskFlow (hypothetical SaaS project management tool) was experiencing:
- **High signup volume** but low activation — users signing up but never completing onboarding
- **Unknown channel quality** — spending on ads without knowing which channels bring sticky users
- **No visibility into retention** — unable to predict which users would churn
- **No data-driven onboarding optimization** — decisions made on gut feeling

**The Question:** *Where is the biggest leak in our growth funnel, and how do we fix it with data?*

---

## Data Pipeline


### Step 1: Data Generation & Cleaning
- Generated realistic SaaS event data: 500 users, 6 event types, 45-day period
- Ensured data quality: consistent timestamps, no duplicate events, proper property types
- Structured as Mixpanel-compatible CSV with `event`, `distinct_id`, `time`, and custom properties

### Step 2: Import to Mixpanel
- Used **Mixpanel Google Sheets Import Extension** for bulk event upload
- Mapped columns: `event` → Event Name, `distinct_id` → Distinct ID, `time` → Timestamp
- Validated import: 1,964 events uploaded, 0 failures, verified in Live View within 30 seconds

### Step 3: Data Validation
- Checked event volume matches source (1,964 = 100% match)
- Verified property consistency across all events
- Confirmed user identity mapping correct (`distinct_id` = `user_id`)

---

##  Mixpanel Setup

### Project Configuration
| Setting | Value |
|---------|-------|
| **Project Name** | TaskFlow Analytics |
| **ID Merge** | Simplified API |
| **Timezone** | Asia/Kolkata (IST) |
| **Data Type** | Events (CSV Import) |

### Import Method
- **Tool:** Mixpanel Google Sheets Import Extension
- **Authentication:** Service Account (Project Token: `de23f15374fed0778a48a874a4e4e665`)
- **Region:** US
- **Sync:** One-time import (run once, sync hourly available)

---

## Tracking Plan

### Event Taxonomy

| Event | Trigger | Properties |
|-------|---------|-----------|
| `User Signed Up` | Registration submitted | `channel`, `device`, `plan` |
| `Onboarding Started` | User clicks "Start Onboarding" | `channel`, `device`, `plan` |
| `Onboarding Completed` | All onboarding steps finished | `channel`, `device`, `plan` |
| `Feature Used` | Core feature interaction | `feature_name`, `channel`, `device`, `plan` |
| `Subscription Upgraded` | Plan upgrade | `new_plan` |
| `User Churned` | 14+ days inactive | `churn_reason` |

### Data Model
- **1,964 events** across 6 event types
- **500 unique users** over 45-day period (May 1 — June 15, 2026)
- **5 acquisition channels:** Organic, Google Ads, Facebook, Referral, LinkedIn
- **3 plans:** Free (60%), Pro (30%), Enterprise (10%)

---

## Dashboards Built

### Dashboard: `TaskFlow Growth Analytics`

| Card | Report Type | Purpose |
|------|------------|---------|
| **Acquisition Signups Trend** | Insights (Line) | Daily signup volume over time |
| **Signups by Channel** | Insights (Bar) | Channel breakdown — volume vs quality |
| **Onboarding Funnel** | Funnel | Step-by-step conversion: Signup → Start → Complete |
| **Day-7 Retention** | Retention | Users returning to use features within 7 days |
| **Retention by Channel** | Retention | Compare retention curves across channels |

---

## Key Insights

### 1. Onboarding Funnel Leak 

| Step | Users | Conversion | Drop-off |
|------|-------|-----------|----------|
| Signed Up | 500 | 100% | — |
| Onboarding Started | 412 | 82.4% | -88 users |
| **Onboarding Completed** | **248** | **49.6%** | **-164 users** |

**Finding:** 50% of all signups never complete onboarding. The biggest leak is Step 2→3.

**Recommendation:** Simplify onboarding to 3 steps, add progress indicators, send email reminders to abandoners.

**Impact:** +15% activation = +48 users/month

---

### 2. Channel Quality Gap 

| Channel | Signups | Activation | Retention | Quality |
|---------|---------|-----------|-----------|---------|
| **Referral** | 81 | 3.7% | 33-36% | ⭐⭐⭐⭐⭐ |
| Facebook | 93 | 3.2% | 0% after Day 2 | ⭐⭐ |
| Google Ads | 134 | 5.2% | Moderate | ⭐⭐⭐ |
| LinkedIn | 49 | 10.2% | High variance | ⭐⭐⭐ |
| Organic | 143 | 2.1% | Steady | ⭐⭐⭐⭐ |

**Finding:** Referral users retain 2x better than Facebook users. Volume ≠ Value.

**Recommendation:** Shift 20% of Facebook/Google Ads budget to Referral incentives.

**Impact:** +30% blended retention, better LTV:CAC

---

### 3. Day-7 Retention Baseline

- **Current Day-7 retention:** ~6%
- **Target:** 12% (industry benchmark for SaaS)
- **Gap:** Onboarding friction prevents users from experiencing value

---

##  Technical Implementation

### Tools Used
| Layer | Tool | Purpose |
|-------|------|---------|
| **Data Generation** | Python (Pandas, NumPy) | Simulated realistic SaaS event data |
| **Data Storage** | CSV / Google Sheets | Raw event export, import staging |
| **Analytics Platform** | Mixpanel | Event tracking, funnel analysis, retention, dashboards |
| **Import Method** | Mixpanel Sheets Extension | Bulk CSV-to-Mixpanel upload |
| **Validation** | Mixpanel Live View | Real-time event verification |

### Mixpanel Skills Demonstrated
- ✅ Event taxonomy design (snake_case, stable names)
- ✅ Bulk data import via extension
- ✅ Column mapping (event name, distinct_id, timestamp, properties)
- ✅ Funnel creation (multi-step conversion tracking)
- ✅ Retention analysis (cohort curves, day-N retention)
- ✅ Segmentation (breakdown by channel, device, plan)
- ✅ Dashboard composition (5 cards, text annotations)
- ✅ Live View validation (data quality checks)

---

## 📈 Results & Impact

### What I Built
- ✅ **5-card Mixpanel dashboard** — Acquisition, Activation, Retention
- ✅ **1,964 events imported** — 0 failures, 100% validation match
- ✅ **3 core insights** — Onboarding leak, channel quality, retention baseline
- ✅ **Data-backed recommendations** — Specific actions with projected impact

### Business Value
| Metric | Before | After (Projected) |
|--------|--------|-------------------|
| Onboarding Completion | 49.6% | 65% (+15%) |
| Day-7 Retention | ~6% | ~12% (2x) |
| Channel Mix Efficiency | Low | High (Referral focus) |
| Activation Rate | 4.2% | 6.0% (+43%) |

---

##  Files

| File | Description |
|------|-------------|
| `taskflow_events.csv` | 1,964 raw events (500 users, 6 event types) |
| `tracking_plan.md` | Event taxonomy, properties, KPI definitions |
| `mixpanel_dashboard.png` | Screenshot of 5-card dashboard |
| `README.md` | This file |

---

## 🎓 What I Learned

1. **Data import is 50% of the work.** Getting 1,964 events into Mixpanel correctly taught me more about schema design than any tutorial.

2. **Funnels reveal leaks, not just flows.** The 40% drop-off at onboarding Step 2→3 was invisible until I built the funnel.

3. **Retention is a lagging indicator.** By the time you see low Day-7 retention, the onboarding damage is done. Fix activation first.

4. **Channel volume ≠ channel quality.** Google Ads brought 134 users but they didn't retain. Referral brought 81 users who stuck around.

5. **Dashboards without text are just charts.** Adding business context below each card turned data into decisions.

---

##  Connect With Me

- **LinkedIn:** https://www.linkedin.com/in/rahul-googikoll-121360275/
- **Portfolio:** https://rahulgoogikoll.com/

**Open to Product Analyst / Data Analyst roles.** Let's build something that matters.

---

> *"Data doesn't just show what happened. It shows what to do next."*

**Built with Mixpanel, Google Sheets, and a lot of coffee.** 
