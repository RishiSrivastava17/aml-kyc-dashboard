AML / KYC Risk Assessment & Onboarding Dashboard

An interactive, end-to-end simulation of how a bank or fintech's compliance team runs customer due diligence: from intake, through identity and screening checks, to a computed risk score, a due-diligence tier, and ongoing monitoring.

Live demo: (https://rishisrivastava17.github.io/aml-kyc-dashboard/)

Most public AML/KYC demos show a single risk score with no explanation of how it was derived, or a form with no lifecycle around it. This project tries to model the whole process:

1. A case register: all customers, filterable by risk tier, pipeline stage, and jurisdiction.
2. A dossier view per customer: the full due-diligence file, with every input mapped to a point value.
3. A live risk score and due-diligence tier, recalculated the moment any input changes.
4. A pipeline tracker: Intake → Screening → Risk Assessment → Decision → Monitoring, showing where each case currently sits.
5. Portfolio insights: a risk-tier distribution chart, a pipeline-stage funnel, and a monthly intake-volume trend.
6. A sanctions screening simulator (new): screen a name against a demo watchlist, review the hits, make a decision, and push the result into a case.

Features:
1. Customer identity verification (KYC)
2. Jurisdiction & geographic risk assessment
3. Occupation & industry risk
4. Source of funds verification
5. Expected transaction activity profiling
6. PEP (Politically Exposed Person) screening
7. Sanctions & watchlist screening, with a hands-on simulator
8. Adverse media screening
9. Computed risk score with due-diligence tiering (SDD / CDD / EDD)
10. Automatic review-cycle scheduling based on tier
11. Red-flag summary per case
12. Onboarding pipeline stage tracker
13. Portfolio-level charts (risk distribution, stage funnel, intake trend)
    
Sanctions screening simulator:

Open the Sanctions screening tab to try it. Type a name (birth year and country are optional) or tap one of the example names.

Real names are messy, so exact matching misses people. The simulator:

1. Cleans the name. Ignores capitals, accents, and filler words like Al, El, and bin.
2. Handles spelling variants. Mohammed, Muhammad, and Mohamed count as the same name, and the watchlist also carries aliases.
3. Scores similarity. Each name part is compared using Jaro-Winkler similarity, so a small typo still matches. A missing name part lowers the score.
4. Uses context. A different birth year or country lowers the score and flags the hit as a likely false positive. A matching year or country raises it.

Every hit comes with plain-language reasons, so you can see why it scored what it did. A score only tells the analyst where to look. The analyst then decides:

1. Clear as false positive: the person is not the listed one.
2. Escalate as true match: treat it as a confirmed hit.

Apply to case writes the outcome into the chosen case's sanctions factor (no match, potential match cleared after review, or confirmed match). The case score and tier update straight away, so you can see a single sanctions decision move a customer from Medium to High risk.

Demo only. Every name on the watchlist is made up. No real sanctioned person or entity is included. Real screening runs against official lists such as OFAC, the UN, and the EU, usually through a vendor API.

How the scoring works

Each of the 8 factors above contributes points based on the option selected. Points are summed into a raw score, normalized to 0-100, and mapped to a tier:

| Score | Tier | Due-diligence level |
|-------|------|---------------------|
| 0–19 | Low risk | Simplified Due Diligence (SDD) |
| 20–44 | Medium risk | Standard / Customer Due Diligence (CDD) |
| 45–100 | High risk | Enhanced Due Diligence (EDD) |

The tier determines the recommended action and how often the case is scheduled for review (36 / 12 / 6 months respectively).

The full weight table for every factor and option lives in the RISK_FACTORS object near the top of the <script> block in index.html. It is the single place to look if you want to see or change how any input is weighted.

Important: these weights are illustrative and directionally based on public FATF-style risk indicators. They are not calibrated against any real institution's actual risk appetite or policy, and this project is not intended as compliance or legal advice.

Concepts this project is built around:

1. Risk-based approach (RBA): due diligence intensity should scale with a customer's actual risk, not be identical for everyone. This is the FATF principle the whole tool is structured around.
2. CDD (Customer Due Diligence): the standard baseline process of verifying identity and understanding a customer's expected activity.
3. SDD / EDD: the reduced and enhanced versions of CDD applied to low- and high-risk customers respectively.
4. PEP vs. sanctions vs. adverse media: three distinct, commonly confused checks. PEP is about political exposure, sanctions is a list match against government/international lists, adverse media is open-source negative-news research.
5. False positives and name matching: most screening hits are not the listed person. Analysts spend much of their time clearing these, which is why the simulator shows reasons and context for each hit.
6. Source of funds vs. source of wealth: this project models source of funds (where a specific transaction's money came from). Source of wealth (how someone built their overall net worth) is a related but distinct concept used mainly at the EDD level.
7. Ongoing/transaction monitoring: due diligence doesn't end at approval. The "Monitoring" pipeline stage represents the continuous comparison of actual activity against the profile set at onboarding.
8. Periodic review / KYC refresh: customer files are revisited on a schedule tied to risk tier, not left static after initial approval.
   
Tech notes:

1. Single HTML file. All CSS and JavaScript are inline, no build tools required.
2. No backend. Sample case data lives in a cases array in the script and resets on page refresh.
3. To connect this to real data, the only structural change needed is replacing the hardcoded cases array with a fetch() call to a real case-management or KYC vendor API. The scoring, filtering, and rendering logic all read from that array unchanged.
4. The sanctions simulator reads from a WATCHLIST array. To go live, replace it with results from a real screening API. The matching, scoring, and decision logic does not depend on where the list comes from.
   
Roadmap / what a production version would need:

1. A real backend and database instead of an in-memory array
2. Integration with an actual sanctions-screening API (e.g. OFAC, UN, EU lists)
3. Transaction monitoring rules and alert triage
4. Maker-checker approval flow (a second reviewer signs off on escalated cases, rather than one analyst deciding alone)
5. Beneficial ownership (UBO) checks for corporate, not just individual, customers
6. An audit trail / activity log per case
7. Risk weights calibrated with input from actual compliance policy, not illustrative defaults

   
Built with Claude AI:

This project was built using Claude AI. The core value was in the prompting itself: working through the risk-weighting logic for each factor, structuring the due-diligence tiers, designing the onboarding pipeline, and specifying how the name matching should behave, then refining the implementation across several iterations until the workflow reflected how a real CDD process actually works.
