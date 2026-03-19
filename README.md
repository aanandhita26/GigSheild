# GigShield AI — Project Brief  
Guidewire DEVTrails 2026  |  Phase 1  

---

## What We're Building

GigShield AI is a parametric income protection app for gig delivery workers — specifically Q-commerce riders on Zepto and Blinkit to start.

The core idea: when a disruption (heavy rain, bad AQI, a local curfew) hits a rider's zone and their income drops as a result, the app automatically sends them a payout. No claim forms, no waiting, no manual review. Just money in their UPI when they need it.

On top of that, the app warns workers before disruptions hit so they can shift their shift window and avoid the loss entirely. The insurance is the safety net. The prediction is the main value.

---

## Who We're Building For

We picked Q-commerce (Zepto / Blinkit) as our persona category. These riders have the sharpest income volatility- narrow order windows, hyperlocal zones, and demand that drops fast when conditions get bad. Food delivery riders are a bit more resilient. Q-commerce is where the pain is most visible.

---

## Persona 1 — Rajan, Zepto rider, Bengaluru

Rajan is 28, been riding for Zepto about 14 months. He works a split shift — mornings and evenings — covering HSR Layout to Koramangala. On a good week he takes home around Rs 5,500. He's still paying off his bike. Sends money home every month.

His problem is Bengaluru's monsoon. Between June and September he can lose 30-50% of his income on bad rain days. He knows it's coming but has no way to plan for it financially — last season he took a micro-loan during a rough week and ended up paying more in interest than he'd actually lost.

### With GigShield:

1. He signs up in 3 minutes. Zone, platform, shift hours, rough weekly income.  
2. His risk profile (GigTwin) is created. The system sees: afternoon shift, high-rain zone, Q-commerce. Elevated risk.  
3. He picks the Rs 75/week Standard plan.  
4. Morning of a bad weather day: push notification - "Heavy rain expected 4-7 PM in your zone, income could drop ~38%. Consider working your morning slot instead."  
5. If he can shift, he does. If he can't and it rains hard and his income actually drops, the payout fires automatically - Rs 700 to his UPI by the time he's done for the day.  

---

## Persona 2 — Fatima, Blinkit rider, Delhi

Fatima is 24 and works a fixed 10 AM to 3 PM window because of her household schedule. She covers Lajpat Nagar to GK. Earns around Rs 3,800 a week. One of the few women riders in her area.

Her problem is two-fold. First, Delhi's AQI spikes badly in winter — on severe pollution days she might do half her usual number of deliveries. Second, South Delhi gets surprise bandhs and market shutdowns that cut off her pickup zones with no warning.

### With GigShield:

1. Her risk profile is built around South Delhi, 10 AM to 3 PM specifically — not just 'Delhi'.  
2. She's on the Rs 50/week Basic plan. Her exposure during those hours is lower than Rajan's so her premium is too.  
3. When AQI hits Severe (300+) and her inferred delivery count drops more than 30% vs her normal, Rs 400 goes to her UPI.  
4. Same thing on bandh days — if a strike is officially logged in a city feed and her zone goes quiet, both conditions are met and payout fires.  

---

## How the App Works — Step by Step

### Onboarding

Takes under 3 minutes. Worker enters their city, picks their delivery zone on a map, selects their platform, tells us their usual working hours, and gives a rough weekly income range. That's it. No KYC, no documents. We use this to set up their risk profile.

---

### Risk profile and plan selection

After onboarding, the system generates their GigTwin — basically their personal risk score (0-100) based on their zone's historical disruption patterns, which platform they're on, and what hours they work. This score determines which plan we recommend. They pick one, pay weekly via UPI, and coverage starts immediately.

| Plan | Weekly cost | Max weekly payout |
|------|------------|------------------|
| Basic | Rs 50 | Rs 500 |
| Standard | Rs 75 | Rs 900 |
| Pro | Rs 100 | Rs 1,500 |

---

### Daily risk brief

Every morning before their shift, the worker gets a push notification with their zone's risk score for the day, the expected income impact if things go bad, and a suggested action if there's one (shift your hours, try a nearby zone, etc.). This uses live weather, AQI, and traffic data for their specific zone.

---

### Background monitoring and payout logic

Throughout the day, the system watches for two things happening at the same time:

1. Condition A: A real disruption event confirmed via API (heavy rain, AQI spike, official curfew in their zone)  
2. Condition B: Their inferred delivery activity drops more than 30% below their own 4-week average for that day and time slot  

Both have to be true. One alone doesn't trigger a payout. This is how we keep the system honest. A worker can't fake a weather event, and a weather event alone doesn't pay out if the worker was still working fine.

When both fire, we calculate the estimated loss (capped at their plan's maximum), run fraud checks, and send the payout to UPI. The whole thing should complete in under 10 minutes from trigger to transfer.

---

## Premium Model — How Pricing Works

We use weekly premiums because gig workers think week-to-week, not month-to-month. A monthly subscription feels disconnected from how they experience money.

The weekly price is based on a Risk Score built from three inputs:

1. Zone risk (40%) — how historically volatile is income in their delivery zone? Flood-prone areas, narrow lanes, congestion hotspots score higher.  
2. Platform type (30%) — Q-commerce is more volatile than food delivery so Zepto/Blinkit riders carry a slightly higher rate.  
3. Shift hours (30%) — someone who works afternoons during monsoon season is at higher risk than a morning worker. Hours entered at onboarding drive this.  

The score updates weekly as we get more real data. Workers in zones that improve over time (better drainage, etc.) will see their premiums adjust down. Target loss ratio is 55-60% which is standard for parametric products. The alert system helps because every payout we prevent is good for the ratio.

---

## Parametric Triggers

These are the disruption events that can trigger Condition A. We verify all of them through live external APIs — the worker has no influence over this side of the equation.

| Event type | Threshold |
|-----------|----------|
| Heavy rain | Over 35mm in a 3-hour window in the worker's zone |
| AQI spike | Above 300 (Severe category) for 2+ hours |
| Extreme heat | Over 42°C during active shift hours |
| Flood / waterlogging | Zone flagged in city disaster management API |
| Curfew or bandh | Official notice registered in a government or city disruption feed |

For Condition B — we don't have access to platform earnings data, so we infer delivery activity from shift check-ins, expected delivery rates for that zone and time, and the worker's own historical pattern. It's not perfect in Phase 1 but it's directionally accurate enough to catch real drops.

---

## Platform — Native Android App

We're going native Android, not a web app. The main reasons:

1. Riders are on their phones all day for orders anyway — a native app fits their existing workflow. Web apps feel unfamiliar for a financial product.  
2. We need background services to track shift activity for the income proxy model. That's not something you can do reliably in a browser.  
3. Native push notifications are more reliable. The morning risk brief and payout alerts absolutely have to land every time.  
4. Native GPS access is more accurate and consistent, which matters for our fraud detection (verifying the worker is actually in their registered zone).  
5. Offline mode — riders often work in patchy signal areas. The app should show their risk brief and coverage status even without internet.  

Stack: React Native. Android-first. We can look at iOS in Phase 3 if there's demand. Distribution through Play Store Internal Testing for the Phase 2 demo.

---

## AI/ML — How the Intelligence Works

### Risk prediction (GigTwin)

Phase 1 is a rule-based scoring engine. We map known inputs (zone risk, platform type, shift hours) to a risk score using weights we've defined. The architecture is structured as a scikit-learn pipeline so we can drop in a proper ML model later without rewriting everything.

Phase 2: once we have 60-90 days of real user data, we train an XGBoost model on weather inputs vs actual income proxy drops. The label is the Condition B outcome - did income actually drop during this disruption event? That's a clean training signal.

---

### City Digital Twin

We split the city into micro-zones (roughly 1.5km radius each). Each zone has a disruption probability matrix for different event types and intensities, what's the expected impact on delivery activity? This is seeded from historical rainfall data, CPCB records, and documented platform disruption patterns. It updates weekly as real user data comes in.

This is what lets us say 'Koramangala on a Tuesday afternoon with 40mm rain = 35% income drop' rather than 'Bengaluru + rain = bad'. The zone-level detail is what makes the risk scores actually useful.

---

### Fraud detection

Three checks run before any payout goes out:

1. Event correlation: did a real disruption actually happen in their zone at that time? This is a hard binary check against live API data. Can't be faked.  
2. Baseline anomaly: is the drop consistent with their own pattern? Someone showing a 70% drop on a mild weather day gets flagged even if a light rain technically occurred.  
3. Claim frequency: are they claiming way more often than expected for their zone's disruption history? Outliers get queued for manual review.  

Phase 1 these are rule-based flags that go into a manual review queue. Phase 2 we replace that with an Isolation Forest model trained on confirmed cases — standard anomaly detection approach, interpretable, fast to retrain.

---

### Dynamic premium recalibration

After each week, the system updates each user's risk score based on what actually happened in their zone vs what was predicted. Over time this keeps premiums fair — if a zone floods badly one monsoon but drainage work gets done over winter, the score should reflect that.

---

## Dashboard

Worker side: their current week risk score, how much income has been protected so far, payout history, and coverage status.

Admin side: loss ratio by zone, weekly payout volumes, next-week predicted exposure from the City Digital Twin, fraud flag queue. This is what we'd show an insurer or investor.

---

## Tech Stack

### Frontend (mobile)

| What | How |
|------|-----|
| App framework | React Native (Android-first) |
| UI components | React Native Paper + our own styling |
| Maps | React Native Maps (Google Maps SDK) |
| Push notifications | Android native push via backend trigger |
| Background tracking | React Native Background Actions |

---

### Backend

| What | How |
|------|-----|
| API server | FastAPI (Python) |
| Database | PostgreSQL + PostGIS for geo queries |
| Caching/queue | Redis |
| Background jobs | Celery — runs risk scoring, trigger monitoring, payout logic |

---

### ML / data

| What | How |
|------|-----|
| Risk scoring (Phase 1) | Python rule engine, scikit-learn pipeline structure |
| Risk scoring (Phase 2) | XGBoost |
| Fraud detection (Phase 2) | Isolation Forest (scikit-learn) |
| City Digital Twin | Custom Python simulation + PostgreSQL geo tables |

---

### External APIs

| API | What it gives us |
|-----|-----------------|
| OpenWeatherMap | Rain, temperature, 24-hour forecast |
| CPCB Open API | AQI data, real-time and forecast |
| TomTom Traffic | Zone-level congestion index |
| City / government feeds | Curfew, flood, bandh alerts |
| Razorpay sandbox | Mock payouts for demo (UPI simulator) |

---

### Infra

| What | How |
|------|-----|
| Hosting | Railway or Render for Phase 1 |
| DB hosting | Supabase (gives us PostgreSQL + PostGIS) |
| CI/CD | GitHub Actions |
| Error tracking | Sentry |

---

## Development Plan

### Phase 1 — Ideation & Foundation (Weeks 1-2) — us, right now

- Personas, workflow, trigger logic defined  
- README written  
- Repo set up — FastAPI backend + React Native shell  
- Onboarding flow (zone picker, platform, hours, income range)  
- GigTwin logic — rule-based risk scoring  
- OpenWeatherMap and CPCB APIs connected  
- City Digital Twin seeded with static data (Bengaluru + Delhi)  
- 2-minute strategy video  

---

### Phase 2 — Automation & Protection (Weeks 3-4)

- Daily risk brief generation and push notification  
- Trigger monitoring loop (weather + AQI + curfew events via API)  
- Income proxy model — shift tracking + 4-week baseline comparison  
- Dual-condition payout logic  
- Mock UPI payout flow  
- Basic fraud checks (event correlation, baseline anomaly)  
- Policy management screen (enrollment, plan changes, coverage history)  
- Weekly premium recalculation  
- 2-minute demo video  

---

### Phase 3 — Scale & Optimise (Weeks 5-6)

- Isolation Forest fraud model replacing rule-based flags  
- GPS zone validation for fraud  
- Razorpay test mode for live payout simulation  
- Full dashboard (worker view + admin view)  
- City Digital Twin expanded to Mumbai  
- End-to-end disruption simulation demo  
- Final pitch deck  
- 5-minute walkthrough video  

---

## A Few Things Worth Noting

The data side is manageable. Weather and AQI APIs are free and well-documented. The City Digital Twin in Phase 1 uses public historical data and we don't need anything from the platforms to get started.

The parametric model isn't new. PMFBY (the government crop insurance scheme) already does this for farmers ; pays on weather triggers, no loss assessment needed. We're applying the same logic to city delivery workers.

Fraud is harder than it sounds but our dual-condition trigger covers the main attack vectors. A worker can't create a weather event. A weather event alone doesn't pay out. The only real weak spot is fake zone registration and we tackle that with GPS validation in Phase 2.

Unit economics hold up. At Rs 50-100/week with a 55-60% loss ratio, we need around 10,000 active weekly users to be operationally viable. Just Bengaluru's Q-commerce pool is already much larger than that.

Regulatory path exists that is IRDAI's sandbox framework is specifically for parametric experiments. We'd operate as a benefit product in Phase 1 and pursue the sandbox route as we scale.