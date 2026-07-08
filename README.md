# AML / KYC Risk Assessment & Onboarding Dashboard

An interactive, end-to-end simulation of how a bank or fintech's compliance team runs customer due diligence — from intake, through identity and screening checks, to a computed risk score, a due-diligence tier, and ongoing monitoring.

Live demo:(https://rishisrivastava17.github.io/aml-kyc-dashboard/)
Built with: HTML, CSS, and vanilla JavaScript — no frameworks, no build step, no dependencies beyond Google Fonts.

---

## What this is

Most public AML/KYC demos show a single risk score with no explanation of how it was derived, or a form with no lifecycle around it. This project tries to model the whole process:

- A **case register** — all customers, filterable by risk tier, pipeline stage, and jurisdiction.
- A **dossier view** per customer — the full due-diligence file, with every input mapped to a point value.
- A **live risk score and due-diligence tier**, recalculated the moment any input changes.
- A **pipeline tracker** — Intake → Screening → Risk Assessment → Decision → Monitoring — showing where each case currently sits.
- **Portfolio insights** — a risk-tier distribution chart, a pipeline-stage funnel, and a monthly intake-volume trend.

## Features

- Customer identity verification (KYC)
- Jurisdiction & geographic risk assessment
- Occupation & industry risk
- Source of funds verification
- Expected transaction activity profiling
- PEP (Politically Exposed Person) screening
- Sanctions & watchlist screening
- Adverse media screening
- Computed risk score with due-diligence tiering (SDD / CDD / EDD)
- Automatic review-cycle scheduling based on tier
- Red-flag summary per case
- Onboarding pipeline stage tracker
- Portfolio-level charts (risk distribution, stage funnel, intake trend)

## How the scoring works

Each of the 8 factors above contributes points based on the option selected. Points are summed into a raw score, normalized to 0–100, and mapped to a tier:

| Score | Tier | Due-diligence level |
|-------|------|---------------------|
| 0–19 | Low risk | Simplified Due Diligence (SDD) |
| 20–44 | Medium risk | Standard / Customer Due Diligence (CDD) |
| 45–100 | High risk | Enhanced Due Diligence (EDD) |

The tier determines the recommended action and how often the case is scheduled for review (36 / 12 / 6 months respectively).

The full weight table for every factor and option lives in the `RISK_FACTORS` object near the top of the `<script>` block in `index.html` — it's the single place to look if you want to see or change how any input is weighted.

**Important:** these weights are illustrative and directionally based on public FATF-style risk indicators. They are not calibrated against any real institution's actual risk appetite or policy, and this project is not intended as compliance or legal advice.

## Concepts this project is built around

- **Risk-based approach (RBA)** — due diligence intensity should scale with a customer's actual risk, not be identical for everyone. This is the FATF principle the whole tool is structured around.
- **CDD (Customer Due Diligence)** — the standard baseline process of verifying identity and understanding a customer's expected activity.
- **SDD / EDD** — the reduced and enhanced versions of CDD applied to low- and high-risk customers respectively.
- **PEP vs. sanctions vs. adverse media** — three distinct, commonly confused checks: PEP is about political exposure, sanctions is a list match against government/international lists, adverse media is open-source negative-news research.
- **Source of funds vs. source of wealth** — this project models source of funds (where a specific transaction's money came from); source of wealth (how someone built their overall net worth) is a related but distinct concept used mainly at the EDD level.
- **Ongoing/transaction monitoring** — due diligence doesn't end at approval; the "Monitoring" pipeline stage represents the continuous comparison of actual activity against the profile set at onboarding.
- **Periodic review / KYC refresh** — customer files are revisited on a schedule tied to risk tier, not left static after initial approval.

## Tech notes

- Single HTML file — all CSS and JavaScript are inline, no build tools required.
- No backend. Sample case data lives in a `cases` array in the script and resets on page refresh.
- To connect this to real data, the only structural change needed is replacing the hardcoded `cases` array with a `fetch()` call to a real case-management or KYC vendor API — the scoring, filtering, and rendering logic all read from that array unchanged.

## Roadmap / what a production version would need

- A real backend and database instead of an in-memory array
- Integration with an actual sanctions-screening API (e.g. OFAC, UN, EU lists)
- Maker-checker approval flow (a second reviewer signs off on escalated cases, rather than one analyst deciding alone)
- Beneficial ownership (UBO) checks for corporate, not just individual, customers
- An audit trail / activity log per case
- Risk weights calibrated with input from actual compliance policy, not illustrative defaults

## Built with Claude AI

This project was built using Claude AI. The core value was in the prompting itself — working through the risk-weighting logic for each factor, structuring the due-diligence tiers, and designing the onboarding pipeline, then refining the implementation across several iterations until the workflow reflected how a real CDD process actually works.
