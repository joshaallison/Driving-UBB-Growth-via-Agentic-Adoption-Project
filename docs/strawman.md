# Driving Usage-Based Copilot Growth Through Agentic Adoption
### Business Strawman — FY27 H1
**Owner:** [Your name] · **Sponsor:** [Kat / leadership] · **Status:** Draft for leadership review · **Date:** [date]

> Bracketed `[ ]` fields are placeholders to complete with regional baseline data and named owners before presenting.

---

## 1. Executive Summary

We will grow usage-based (metered) Copilot revenue across our customer base by accelerating **agentic adoption** — the highest-consumption, highest-value capabilities in Copilot (Coding Agent, Agent Mode, Code Review).

Delivered through a **repeatable, two-sided program**:
- **Workstream A — Internal Operating Model:** a measurement spine from Region → Account Manager → Company that sets benchmarks, drives monthly reviews, and surfaces leading indicators early.
- **Workstream B — Customer Offering:** a phased, outcome-led engagement (Discovery → Enable → Success) that optimises cost-per-outcome, proves value through agentic workflows, and converts intent into funded enablement.

The two connect: internal leading indicators identify which accounts get an engagement; engagement outcomes feed back as evidence and pipeline. Delivery is **distributed across cross-functional teams** (§11), each leading a defined component.

> **Prerequisite — Phase 0:** Before the field pitches anything, we build an **evidence foundation** of documented agentic use cases and customer outcomes. *No reference library, no field launch.* (See §2.)

**Headline target (FY27 H1):**
- Grow regional metered Copilot revenue by **[X]%** _(baseline: $[ ])_
- Lift % of licensed users who are active UBB consumers from **[Y]% → [Z]%**
- Run **[N]** Discovery workshops; convert **[%]** to funded enablement
- Build a reference library of **[≥ N]** documented agentic use cases _(≥ [N] from our own customers)_

**The ask of leadership:** decisions on (1) tiered packaging & pricing, (2) funding model (ECIF/co-sell), (3) Expert Services cost-to-deliver sizing, (4) cross-functional ownership & resourcing, (5) endorsement to pilot in [region] after Phase 0.

---

## 2. Phase 0 — Evidence Foundation *(prerequisite gate)*

**The problem:** We are asking customers to invest in *proving value*. We cannot credibly do that without a documented evidence base of our own — and today our agentic use cases are **not well documented**.

**The fix:** Before field launch, build a curated **reference library** of agentic use cases and quantified customer outcomes that reps use to entice other customers to increase adoption and spend.

**This is the flywheel's ignition.** Our program is a value-evidence engine (Discovery captures baselines; Success produces case studies) — but it only generates evidence *after* the first engagements. Phase 0 seeds the library so the first engagements convert, and those outcomes then grow it.

### 2.1 Two evidence sources
| Source | Status today | How we build it |
|---|---|---|
| **Our customers (internal)** ⭐ | Thin / undocumented | Use Workstream A data to find accounts already running agentic workflows; interview reps/SEs; secure named or anonymised references |
| **GitHub-published (external)** | Available now | Seed library immediately with published agentic ROI so reps aren't empty-handed |

> Every entry tagged **GitHub-published** vs **our-customer**. Reps must never blur the two.

### 2.2 Exit criteria
- ≥ [N] documented use cases in the standard template (§12.1), ≥ [N] from our own customers.
- ≥ [N] reference-able stories (named or anonymised).
- Library in the enablement kit (§14) and accessible to all reps/SEs.

---

## 3. The Optimisation Paradox

> We optimise **cost-per-outcome, not total spend**. Moving customers off low-value, high-multiplier usage onto high-ROI agentic workflows makes every dollar of consumption demonstrably valuable — which *grows* sustainable spend because customers trust the value. **Optimisation builds the trust that unlocks expansion.**

---

## 4. Why Agentic, Why Now

| Capability | Drives consumption because… | Billing note |
|---|---|---|
| **Coding Agent** (issue → PR) | Full async dev workflow: env spin-up, multi-file edits, test runs | Dedicated SKU; very high consumption |
| **Agent Mode** (IDE) | Multi-step, multi-file plan/execute with self-correction loops | Highest per-task consumption |
| **Code Review** | Deep PR analysis + fix suggestions | Multiple premium requests per review |
| **Chat / CLI / Spaces / Spark** | Surface-specific agentic interactions | Premium request × model multiplier |

**Causal chain:** drive agentic adoption → increase premium-request consumption → push power users past included allowance → (budgets/overages enabled) consumption converts to billable UBB.

**Critical enabler:** UBB only grows when users exhaust the included allowance **and** overages/budgets are enabled. Tracked in Workstream A.

---

## 5. Strategy on a Page

```
                          OBJECTIVE
        Grow metered Copilot revenue via agentic adoption
                              |
              PHASE 0: Evidence Foundation (gate)
                              |
        +---------------------+---------------------+
  WORKSTREAM A                                  WORKSTREAM B
  Internal Operating Model                      Customer Offering
  Region -> AM -> Company                        Discovery -> Enable -> Success
  Leading indicators ---- find evidence ----->   Tiered: Basic/Medium/Advanced
  & target accounts                             reference stories entice customers
                              |
        Delivered by cross-functional teams (each leads a component)
                              |
        Outcomes feed back -> grow the library + pipeline
```

---

## 6. Workstream A — Internal Operating Model (Measure & Manage)

### 6.1 Purpose
Set the target, run monthly reviews, act on leading indicators early — **and locate existing agentic success stories for Phase 0**.

### 6.2 Hierarchy
**Region → Account Manager → Company → Team → Individual**

### 6.3 Reporting
- Bi-weekly report; monthly reviews with reps & SEs in 1:1s.
- BI dashboard (Power BI) fed by Copilot metrics + premium-request usage via API/NDJSON.
- Conditional formatting for increases/decreases.

### 6.4 Core KPIs
**Users:** Licensed (CfB/CfE), Total licensed, Active UBB users, **Users exceeding included allowance**, Users not yet leveraging UBB, Active usage rate.
**Consumption:** Total AI units; **Avg AI units/user = `Total ÷ UBB users`**; % allowance consumed *(leading indicator)*; overage volume & metered $; 7-/30-day rolling avg; WoW/MoM growth %.
**By Model** (Anthropic · OpenAI · Microsoft · Google): Billable usage · AI credits · UBB users.
**By Product/Surface** (Copilot App · Chat · Code Review · Coding Agent · CLI · Spaces · Spark · Code Quality · Other): Accounts · Users · Requests.
**Operational:** Budgets/overages enabled? (Y/N).

### 6.5 Diagnose — leading-indicator playbook
| Signal | Threshold | Owner | Action |
|---|---|---|---|
| % allowance consumed by mid-month | >60% by day 15 | Rep/SE | Confirm overages; flag expansion |
| Active usage rate drop | >10% MoM | Rep | Intervention |
| Agentic feature breadth | <2 agentic surfaces | SE | Targeted enablement |
| Engagement decay | active-days declining 3 wks | Rep | Churn-risk outreach |
| **High agentic usage** | top decile Coding Agent/Agent Mode | SE | **Flag as Phase 0 evidence candidate** |

### 6.6 V2MOM — top 3 accounts per region
Vision · Values · Methods · Obstacles · Measures.

---

## 7. Workstream B — Customer Offering

### 7.1 Phases
**Discovery *(gate)*:** reach stakeholders; align to objectives; capture baseline, target use cases, success metrics, sponsors. Reps open with library reference stories.
**Enable *(funded)*:** deliver agreed scope; funding via ECIF / partner / GitHub PS.
**Success:** track metrics; joint sponsor-to-sponsor readout; output becomes a new library entry.

### 7.2 Workshop module — "Optimise cost, prove value"
Cost optimisation (baseline by model/surface; right-size models → cost-per-outcome) + automatic value capture (the agentic workflow is the measurement instrument).

### 7.3 Tiered packaging
| Tier | Profile | Focus | Delivery |
|---|---|---|---|
| **Basic** | Single team / pilot | Adoption + cost baseline + 1–2 workflows | Webinar + light hands-on |
| **Medium** | Multi-team | + value instrumentation + champions | Hands-on + 30/60-day tracking |
| **Advanced** | Enterprise | + legacy modernisation + ROI readout + exec QBR | Bespoke, multi-sprint, partner/MSFT |

> **Decision:** Expert Services to size cost-to-deliver per tier and map to funding model.

---

## 8. Revenue-Unlock Workflows & Sales Plays
| Play | Workflow | Revenue driver | Value evidence | Lead? |
|---|---|---|---|---|
| **Legacy Modernisation** | Agent Mode refactoring | Very high | Multi-quarter roadmaps in single sprints | ⭐ Enterprise entry |
| **Issue→PR Velocity** | Coding Agent | Very high (dedicated SKU) | 30–50% cycle-time reduction | ⭐ Primary |
| **Test Coverage Uplift** | Test generation | Medium-high | Coverage +5–20% | |
| **Review Acceleration** | Code Review agent | Medium-high | Review-time savings | |

---

## 9. Commercial Model *(decision slide)*
**Packaging:** A. Investment (free) · **B. Funded (ECIF/partner) ⭐** · C. Paid (PS SKU). **Lean:** B primary; A for must-win logos.
**ECIF:** Microsoft seller-initiated; applied to delivery costs, not paid to customer; needs MSFT sponsor + business case. Offering needs a co-sell hook to be ECIF-eligible.
**ROI:** time saved × loaded cost · PR cycle-time delta · before/after on agreed metrics. Captured continuously (§12).

---

## 10. GTM Engine — Marketing Hooks
1. Demand gen for Discovery workshops.
2. **Evidence engine:** Phase 0 + Success outcomes → case studies → fuel demand gen (**the flywheel**).
3. Co-branded MSFT/GitHub assets.

---

## 11. Cross-Functional Ownership & Stakeholders

**Principle:** Distributed ownership with a single spine. Each team **leads a defined component**, and each leader is **tasked to return with (a) how their team will contribute to each relevant section and (b) named stakeholders at each phase.** This is a working ask, not a fixed allocation — it distributes the *design* workload, not just delivery.

**How to read:** "Leads" = where this team owns the outcome. "Phases" = where they engage (P0=Evidence, D=Discovery, E=Enable, S=Success, Sc=Scale). "Homework" = what each leader brings back to the next review.

| # | Team | Leads | Phases | Homework — take to your team |
|---|---|---|---|---|
| 1 | **Account Managers** | Field validation & real-world fit | P0, D, S | Nominate reps to **validate this strawman**; what would you add/change to make it succeed? Which accounts are evidence candidates? |
| 2 | **Sales Management** | Implementation, tracking & value-add | A (all) | How do we **implement, track and add value**? Own the bi-weekly review cadence & rep accountability. |
| 3 | **Sales Leadership** | Sponsorship, air-cover, prioritisation | D, Sc | Where do you engage (exec door-opening, scale endorsement)? How do you unblock and prioritise? |
| 4 | **Technical Leadership** | Engagement & project sponsorship | E, S, Sc | Which **specific engagements will you sponsor**? How do you sponsor the program overall? |
| 5 | **Solutions Engineers (SEs)** | Discovery value-spotting + enablement delivery + **framework design** | D, E | Lead value-spotting in Discovery; **co-design the enablement framework**; deliver sessions. What's your model? |
| 6 | **SE Management** | Tracking + continuous improvement loop | E, Sc | Ensure SEs **vocalise improvements** throughout; track SE contribution & quality. |
| 7 | **Customer Outcomes** (CSMs + CSAs) | Throughout-engagement success + **scale via Digital Success** | D, E, S | CSMs/CSAs support across the engagement; can **Digital Success run repeatable webinars**? What else scales? |
| 8 | **Expert Services** | **Packaging, tiering & cost model** | E | Own packaging: **3 tiers + standard costs** to make it scalable. How do we deliver — direct or **partners**? |
| 9 | **Partner Team** | Delivery partners | E | Find **1–2 partners** who can co-deliver enablement. |
| 10 | **Microsoft Partner Team** | Regional awareness + **ECIF unlock** | E | How is **each region made aware**? How do we **unlock ECIF** with specific customers? |
| 11 | **Professional Services** | Pitch + packaging support | D, E | Help **pitch and package** the offering alongside Expert Services. |
| 12 | **Marketing** | Slides + external campaign | P0, S, Sc | Turn this into **great slides**; build **external marketing** around the customer offering; own the case-study engine. |
| 13 | **Copilot Specialists** | **Validate thinking + deliverable value** (key stakeholders) | All | **Validate our thinking throughout**; add value to project & customer deliverables. Key sign-off stakeholders. |

> **Action for each lead:** by [date], return your team's contribution per section + named stakeholders per phase. Consolidated into the master RACI (§13.2) and governance review.

---

## 12. Use-Case & Evidence Capture (Continuous)

### 12.1 Standard use-case template (reference library schema)
| Field | Example |
|---|---|
| Customer / segment / region | [logo or anonymised] |
| Agentic workflow used | Coding Agent — Issue→PR |
| Business problem | Ticket backlog, slow cycle time |
| What they did | Delegated bug-fix tickets to Coding Agent |
| **Quantified outcome** | 40% cycle-time reduction; X PRs/month |
| **Consumption / UBB impact** | Premium-request uplift; moved to overage |
| Quote / sentiment | [sponsor quote] |
| Reference status | Named / anonymised / internal-only |
| Evidence source | Our-customer / GitHub-published |
| Rep / SE owner | [name] |

### 12.2 Capture by stage
| Stage | Captured | Used for |
|---|---|---|
| **Phase 0** | Existing agentic wins (internal + published) | Seed reference library |
| Discovery | Baseline + intended use cases | Target-setting, qualification |
| Enable | Workflow outputs (PRs, cycle-times, coverage) | Live progress evidence |
| Success | Quantified ROI + sentiment | New case study, renewal, negotiation |

---

## 13. Governance, Timeline & RACI

### 13.1 Timeline (FY27 H1)
| Milestone | Target |
|---|---|
| Cross-functional leads confirmed + homework returned | [Month] |
| Internal measurement spine live | [Month] |
| **Phase 0: reference library built (gate)** | [Month] |
| Tiers sized (Expert Services) + enablement kit + field certified | [Month] |
| First Discovery workshops | [Month] |
| First sponsor readout / new case study | [Month] |
| Pilot review → scale decision | End H1 |

### 13.2 Master RACI (program × team)
| Component | R (Responsible) | A (Accountable) | C (Consulted) | I (Informed) |
|---|---|---|---|---|
| Internal measurement & reporting | Sales Mgmt | Sales Leadership | Copilot Specialists | All |
| Phase 0 evidence library | Marketing + AMs | [Program owner] | SEs, Copilot Specialists | All |
| Discovery workshops | SEs + AMs | Sales Mgmt | Customer Outcomes, Prof Services | Sales Leadership |
| Enablement framework design | SEs | SE Mgmt | Expert Services, Copilot Specialists | — |
| Enablement delivery | Expert Services / Partners / SEs / Customer Outcomes | Expert Services | MSFT, Prof Services | Sales Leadership |
| Packaging, tiering & cost model | Expert Services | [Program owner] | Prof Services, Partner Team | Leadership |
| Funding / ECIF | MSFT Partner Team | Sales Leadership | Partner Team | Finance |
| Scale via Digital Success (webinars) | Customer Outcomes | Customer Outcomes | Marketing | — |
| External marketing & slides | Marketing | Marketing | Copilot Specialists | All |
| Technical sponsorship | Technical Leadership | Technical Leadership | Copilot Specialists | Sales Leadership |
| Continuous improvement loop | SE Mgmt | SE Mgmt | SEs, AMs | Program owner |

### 13.3 Program KPIs
# use cases documented (our-customer / published) · # Discovery workshops · % → funded enablement · ECIF $ secured · consumption lift vs. control · # case studies produced.

---

## 14. Field Enablement
**Kit:** reference library / use-case bank · Discovery facilitation guide (SE-designed) · pitch deck · qualification criteria · success-metric & ROI templates · agentic demo assets · cost-optimisation baseline tool.
**Certification:** reps/SEs certified before going live. **Owner:** [name/team].

---

## 15. Risks, Assumptions & Decisions Needed

**Risks & assumptions**
- **Evidence gap (current):** agentic use cases not well documented. **Mitigation: Phase 0 gate.**
- **Ownership diffusion across 13 teams:** mitigate with single program owner + master RACI (§13.2); each lead returns homework by [date].
- Account/user-level metrics need API/NDJSON ingestion.
- Budgets/overages must be **enabled** to convert consumption to revenue.
- **Optimisation paradox:** frame as cost-per-outcome (§3).
- ECIF depends on MSFT sponsorship; Expert Services & partner capacity.
- Customer willingness to be referenced — secure permissions early.

**Decisions needed from leadership**
1. **Endorse Phase 0 as a gate** + resource the library.
2. **Confirm cross-functional leads** and the homework ask (§11).
3. Approve **tiered packaging** + pricing; commission Expert Services to size cost.
4. Approve **funding model** (recommend Option B) & MSFT co-sell alignment.
5. Name a **single program owner** to hold the RACI together.
6. Endorse **pilot region** + scale-after-proof.
7. Sign off **headline target** once baseline set.

---

## Appendix — Glossary
- **UBB / metered spend:** usage billed after the included allowance is exhausted.
- **Premium request:** 1 interaction × model multiplier · **Model multiplier:** per-model factor.
- **Included allowance:** monthly premium requests bundled per license before UBB.
- **SKU:** billable product line (e.g., dedicated Coding Agent SKU).
- **CfB / CfE:** Copilot for Business / Enterprise · **V2MOM:** Vision, Values, Methods, Obstacles, Measures.
- **ECIF:** Microsoft Enterprise Cloud Investment Funds — seller-initiated funding for delivery costs.
- **CSM / CSA:** Customer Success Manager / Architect · **QBR:** Quarterly Business Review.
- **Reference library / use-case bank:** curated store of agentic use cases reps use to drive adoption.
