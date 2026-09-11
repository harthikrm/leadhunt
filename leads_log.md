# Lead Log — Harthik Royal Mallichetty

This file is append-only. Each daily run adds a new `## Run:` section below 
with that day's findings. Older entries are never deleted or edited — if a 
lead goes stale or gets applied to, note that in a NEW entry rather than 
editing the old one, so the history stays intact.

Every lead row must include a working direct link. If a run reports a lead 
without a link, treat that run's output with suspicion and check it manually.

---

## Run: 2026-06-20 12:00

**First substantive run** (prior log was empty — header only, no leads). One
thorough pass completed.

**Coverage & honesty notes (read before trusting visa buckets):**
- Direct ATS job pages on `job-boards.greenhouse.io`, `*.myworkdayjobs.com`,
  and `simplify.jobs` all returned **HTTP 403** to the fetcher this run, so I
  **could not read the individual JD text** to confirm visa/sponsorship
  language, exact YoE, or clearance requirements. Visa buckets below are
  inferred from company type + role, **not** from the JD — every one marked
  "verify" must be opened manually.
- Recency is taken from the "age" field of two daily-maintained GitHub job
  trackers (`speedyapply/2026-AI-College-Jobs`,
  `jobright-ai/2026-Data-Analysis-New-Grad`), which are the most reliable
  dated, directly-linked sources I could actually load. General web/Indeed/
  Glassdoor/LinkedIn searches returned only aggregator landing pages with no
  per-posting dates or stable direct links, so nothing from those is logged.
- Community boards (Reddit/Discord/Slack): **not checked this run** — no prior
  active-board list exists yet (first run). Building that list is a TODO for
  the next run; flagged here so it isn't silently skipped forever.

### Tier 1 — Hot & strong fit
_None this run that clear the bar (recent ≤24h + low-visa-risk + strong applied-AI fit + JD-verified). The greenhouse/workday 403s prevented JD verification, which by the honesty rule keeps the otherwise-promising ones in Tier 2._

### Tier 2 — Worth a look (good fit, one caveat — almost all caveats are "visa unverified, JD unreadable this run")

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Astera Labs | Connectivity semiconductors for AI/cloud infra; public, mid-large (~1k) | Machine Learning Engineer – New College Grad 2026 | https://job-boards.greenhouse.io/asteralabs/jobs/4646633005 | ~Jun 18 ("2d" on tracker) | Silent, larger company — **verify** | New-grad ML role, explicitly 2026; semis is heavier on systems/ML-for-hardware than LLM/RAG — fit is the ML title, gap is the applied-GenAI angle | speedyapply tracker |
| Dealer Tire | Tire distribution/analytics, mid-size; remote-friendly | Associate Data Scientist (Remote) | https://jobright.ai/jobs/info/6a3576567f3fdd180d4cd9c5 | Jun 19 | Silent, larger company — **verify** | Remote, entry "Associate" DS — solid for the analytics/ML side of the profile; gap is it's DS not AI-eng | jobright tracker |
| Home Depot | Big-box retail, large enterprise (non-FAANG) | Associate Data Scientist | https://homedepot.wd5.myworkdayjobs.com/en-US/careerdepot/job/STORE-SUPPORT-CENTER-ATLANTA---9090/Associate-Data-Scientist_Req183993 | ~Jun 19 ("1d") | Silent, larger company — **verify** (large enough to have real immigration policy) | Entry DS at scale; Atlanta; analytics fit, GenAI gap | speedyapply tracker |
| Caterpillar | Heavy equipment, large enterprise | Supply Chain Data Analyst | https://jobright.ai/jobs/info/6a306016afabbe533fb8abcf | Jun 19 | Silent, larger company — **verify** | Data Analyst fit; supply-chain domain; large co immigration policy unknown | jobright tracker |

### Tier 3 — Long shots / needs verification / likely blocked

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| True Anomaly | Space/defense (orbital security) startup | Machine Learning Engineer I–III | https://job-boards.greenhouse.io/trueanomalyinc/jobs/5138856007 | ~Jun 19 ("1d") | **Likely blocked** — defense/space → ITAR almost always requires US person | Great role/recency, but ITAR US-person requirement very likely disqualifies F-1 OPT. Confirm before spending effort | speedyapply tracker |
| VHB | Engineering/planning consultancy | Data Scientist | https://jobright.ai/jobs/info/6a357484f6b55d12c791fe2b | Jun 19 | Unclear — **verify** | Consultancy DS; fit is moderate, govt-adjacent work may have citizenship constraints | jobright tracker |
| Snowflake | Data cloud platform, large | AI Research Scientist – New Grad | (Ashby listing — full direct URL not captured this run; search surfaced `jobs.ashbyhq.com` only) | ~Jun 17 ("3d", outside 24h) | Silent, larger company — verify | **Link not captured + outside 24h window + research-not-applied-eng.** Logged honestly without a fabricated URL; not safe to treat as a verified lead | speedyapply tracker |

### Recency unverified (could not confirm ≤24h)
| Company | Role | Direct link | Note |
|---|---|---|---|
| Loop | 2026 New Grad Software Engineer, AI (SF/NYC, in-person 4d) | https://job-boards.greenhouse.io/loop/jobs/5780584004 | Surfaced via search, not the dated trackers — **no confirmed post date**. AI-focused new-grad SWE at a startup; worth checking if still open and when posted |
| NVIDIA | High-Performance LLM Training Engineer – NCG 2026 | nvidia.wd5.myworkdayjobs.com (full direct URL not captured) | Tracker showed "4d" — **outside 24h window**; also systems/training-infra heavy vs applied-AI-product profile |

### Excluded (logged so future runs don't re-surface)
- **Boeing – Associate Data Analyst** (Long Beach, "3d"): defense/aerospace, US-citizenship requirement near-certain. Visa-blocked.
- **Traction Complete – Junior AI Automation Developer** (Vancouver, BC, "2d"): Canada-based; F-1 OPT is US work authorization and does not apply. Out of geography.
- **Edwards Lifesciences – Research Scientist I**, **Exact Sciences – Associate Research Scientist I**, **USC – Research Coordinator I**, **Westat – Research Assistant**: wet-lab/clinical research roles, not applied-AI/data-eng fit.

### Bonus — "consider expanding search to"
- Adjacent title seen repeatedly: **Associate Data Scientist** (entry/new-grad DS). Not on the target list but a clean fit for this profile's analytics + ML side — worth adding as a first-class search term in future runs.

### TODO for next run
- Build the community-board list (subreddits like r/dataengineering, r/MachineLearning "who's hiring", relevant Discords/Slacks) and check which are actually active — none verified yet.
- Try an authenticated/alternate fetch path for greenhouse/workday JDs so visa posture can be read directly instead of inferred.

---

## Run: 2026-06-20 05:21 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** It uses a **30-day**
recency window (Tier window ≈ posts aged ≤30d, i.e. ~May 21 – Jun 20) instead
of the normal 24h, to establish a baseline. Future daily runs should keep using
24h and treat anything below as already-seen.

**Coverage & honesty notes (read before trusting anything below):**
- **Fully covered (dated, directly-linked GitHub trackers, all loaded via
  `raw.githubusercontent.com` which is NOT blocked):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (FTE AI/ML/Data new-grad list) — read in full.
  - `jobright-ai/2026-Data-Analysis-New-Grad` (`master` branch) — read in full (Jun 13–19 rows).
  - `jobright-ai/2026-Business-Analyst-New-Grad` — data/analytics subset read.
  - `zapplyjobs/New-Grad-Data-Science-Positions` — AI/ML-Engineer FTE subset read.
- **Partially covered:** `SimplifyJobs/New-Grad-Positions` — the "Data Science,
  AI & ML" category (37 roles) sits at the bottom of a very long README and the
  fetcher repeatedly truncated before reaching it; only the SWE section loaded.
  Not usable this run. `speedyapply` **internship** README loaded but is interns,
  not FTE — excluded from tiers.
- **NOT covered / blocked this run (be explicit):**
  - **Individual JD verification — ALL blocked again (HTTP 403):** greenhouse,
    *.myworkdayjobs.com, jobs.ashbyhq.com, Oracle Cloud (Fortinet), simplify.jobs.
    **I could not read a single JD body**, so EVERY visa bucket below is inferred
    from company type + role, NOT from JD text, and every "verify" must be opened
    manually. Same blocker as the 2026-06-20 12:00 run.
  - **Community boards:** HN "Ask HN: Who is hiring? (June 2026)" thread is LIVE
    (`news.ycombinator.com/item?id=48357725`). I tried to read it 3 ways — HN
    Algolia API (`hn.algolia.com/api/v1/items/48357725`), the GitHub-pages mirror
    (`nchelluri.github.io/hnjobs/`), and `workatastartup.com` — **all 403'd**.
    Web-search summary indicates June 2026 was a cyclical low (~359 posts) and did
    include Forward-Deployed-Engineer/Python roles, but I could not extract
    individual companies/links, so **nothing from HN is logged**. For future runs:
    the HN thread ID above + its emilburzo/nchelluri mirrors are the boards to
    target; none could be machine-read today. Reddit/Discord "who's hiring" threads
    did not surface a current datable thread via search.
  - LinkedIn / Indeed / Glassdoor / Wellfound: only aggregator landing pages, no
    per-posting dates or stable direct links — nothing logged (unchanged from prior run).
- **Recency basis:** jobright rows carry explicit calendar dates (Jun 13–19 = all
  within window). speedyapply/zapplyjobs rows carry an "age" field (e.g. "4d",
  "17d"); I treated age relative to the tracker's Jun 20 refresh. zapplyjobs ages
  shown in minutes/hours (e.g. "7h", "14m") are scraper "first-seen" stamps, not
  guaranteed post dates — flagged inline where used.
- De-duped against the 2026-06-20 12:00 run: Astera Labs NCG 2026, Home Depot
  Assoc DS (Req183993), Caterpillar, Dealer Tire, VHB, True Anomaly ML Eng already
  logged → not repeated. (Home Depot has several other open Assoc DS reqs; not
  re-listed individually.)

### Tier 1 — Hot & strong fit
_Visa caveat: all JD pages 403'd, so buckets are inferred, not JD-verified._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Fortinet | Cybersecurity (firewalls/network security); large public (~14k) | Applied AI Engineer, New Grad – AI Agent | https://edel.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_2001/job/23077 | ~within 30d ("first-seen" recent; exact date unread, JD 403) | Silent, larger company — **verify** | Exact target title ("Applied AI Engineer") + explicit New Grad + agent work — bullseye on the applied-GenAI profile; gap is large-co immigration policy unknown | zapplyjobs DS tracker |
| Jerry | AI-first car-insurance/finance super-app; growth-stage (~Series-funded) | Associate Data Scientist | Dallas TX: https://jobright.ai/jobs/info/6a303fa189f8f147d3734594 · SF Bay (Ashby): https://jobs.ashbyhq.com/jerry.ai/488c142a-7f78-44be-b358-6c2a91f4df73 | Jun 15 (jobright date) / "4d" (speedyapply) | Silent, growth startup — likely OK | **Dallas, TX role = candidate-local.** Applied DS at an AI-product company; strong stack overlap; gap: DS framing vs pure AI-eng | jobright + speedyapply NEW_GRAD |
| CrowdStrike | Endpoint/cloud cybersecurity; large public | Engineer I – New Grad – Agentic AI (Hybrid) | https://crowdstrike.wd5.myworkdayjobs.com/en-US/crowdstrikecareers/job/USA---Sunnyvale-CA/Engineer-I---New-Grad--Agentic-AI--Hybrid-_R29022 | "8d" (≈Jun 12) | Silent, larger company — **verify** (not defense; generally OPT-OK) | Explicit New Grad + Agentic AI = direct fit for the LangGraph/agent work; gap: large-co policy unread | speedyapply NEW_GRAD |
| T-Mobile | Telecom carrier; large public (non-FAANG) | Associate AI Engineer | https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Overland-Park-Kansas/Associate-AI-Engineer_REQ357347 | "8d" (≈Jun 12) | Silent, larger company — **verify** | Entry "Associate AI Engineer" title fit; enterprise applied-AI; gap: policy unread | speedyapply NEW_GRAD |
| Unity | Real-time 3D / game engine; mid-large public | Machine Learning Engineer – New Grad / Entry-Level (Recommendation / User Understanding) | Bellevue: https://unity.com/careers/positions/7999717?gh_jid=7999717 · Mountain View (entry): https://unity.com/careers/positions/7947300?gh_jid=7947300 | "4d"–"28d" | Silent, larger company — **verify** | Explicit new-grad ML; gap: recommender-systems focus heavier than RAG/LLM | speedyapply NEW_GRAD |
| Excellus BCBS / Univera Healthcare | Health insurer (NY); mid-large | AI Engineer I/II | https://lthc.wd1.myworkdayjobs.com/en-US/excellusbcbscareers/job/Rochester/AI-Engineer-I-II_JR103556-2 | "10d" (≈Jun 10) | Silent, larger company — **verify** | "AI Engineer I" entry rung, enterprise applied AI; gap: healthcare domain + policy unread | speedyapply NEW_GRAD |
| Genesis Financial Solutions (Concora Credit) | Consumer-credit fintech; mid-size | Associate Data & ML Operations Engineer | https://careers-concoracredit.icims.com/jobs/2990/associate-data-%26-ml-operations-engineer/job | "17d" (≈Jun 3) | Silent, mid-size — verify | **MLOps is on the target list**; entry "Associate" data+ML-ops fit (Airflow/dbt/Docker overlap) | speedyapply NEW_GRAD |
| PTC | Industrial/PLM & IoT software; large public | Junior Data Analyst / Analytics Engineer | https://ptc.wd1.myworkdayjobs.com/en-US/ptc/job/Boston-MA-USA/Junior-Data-Analyst-Analytics-Engineer_JR112320 | "11d" (≈Jun 9) | Silent, larger company — **verify** | "Analytics Engineer" exact target title + Junior; dbt/SQL overlap; gap: policy unread | speedyapply NEW_GRAD |
| Bristol Myers Squibb | Pharma; large public | Associate Engineer – Analytical AI Engineering | https://bristolmyerssquibb.wd5.myworkdayjobs.com/en-US/bms/job/Princeton---NJ---US/Associate-Engineer--Analytical-AI-Engineering_R1603317-1 | "4d" (≈Jun 16) | Silent, larger company — **verify** | Entry "Associate Engineer, AI Engineering"; applied-AI fit; gap: pharma domain + policy unread | speedyapply NEW_GRAD |

### Tier 2 — Worth a look (good fit, one caveat — almost all caveats are "visa unverified, JD 403")

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Tanium | Endpoint management/security; large private | Corporate AI Engineer | https://job-boards.greenhouse.io/tanium/jobs/7967943 | "7h" first-seen (recent; exact post date unread) | Silent, larger company — **verify** | **Addison, TX = candidate-local.** Internal applied-AI tooling fit; caveat: seniority not stated ("Corporate AI Engineer" may be mid, not entry) | zapplyjobs DS tracker |
| PNC | Regional bank; large public | Associate Data Scientist – Corporate & Institutional Banking | https://pnc.wd5.myworkdayjobs.com/en-US/external/job/PA---Pittsburgh-15222/Associate-Data-Scientist---Corporate---Institutional-Banking_R224536-1 | "4d" / Jun 16 | Silent, larger company — **verify** | Entry "Associate DS" at scale; analytics/ML fit; gap: bank policy + GenAI angle | speedyapply + jobright |
| USAA | Insurance/banking for military members; large | Data Scientist I | https://usaa.wd1.myworkdayjobs.com/en-US/usaajobswd/job/Charlotte-NC---CENTS/Data-Scientist-I_R0118100 | "12d" (≈Jun 8) | Silent, larger company — **verify** (serves military but hiring usually not citizen-only) | Entry DS I; solid analytics fit; gap: confirm no citizenship clause | speedyapply NEW_GRAD |
| Warner Bros. Discovery | Media/streaming; large public | Machine Learning Engineer I | https://warnerbros.wd5.myworkdayjobs.com/en-US/global/job/NY-New-York-30-Hudson-Yards/Machine-Learning-Engineer-I_R000100421 | "30d" (≈May 21, edge of window) | Silent, larger company — **verify** | "ML Engineer I" entry rung at a non-FAANG large co; gap: recency at window edge + policy | speedyapply NEW_GRAD |
| TIFIN | Wealth/fintech AI studio; growth-stage | Junior Data Scientist | https://tifin.com/careers/apply/?gh_jid=6007230004 | "23d" (≈May 28) | Silent, growth startup — likely OK | AI-first fintech, junior DS; good applied fit; gap: recency mid-window | speedyapply NEW_GRAD |
| Celonis | Process-mining / execution-management; large private (unicorn) | Associate Value Engineer – AI-Driven DS & Analytics (Orbit Program) | https://job-boards.greenhouse.io/celonis/jobs/7627647003?gh_jid=7627647003 | "14d" (≈Jun 6) | Silent, larger company — **verify** | New-grad "Orbit" program, AI/analytics; adjacent to Forward-Deployed/Solutions; gap: value-eng (customer-facing) vs pure build | speedyapply NEW_GRAD |
| Upgrade | Consumer-fintech (credit/banking); growth-stage | Junior Business & Data Analyst (Remote) | https://job-boards.greenhouse.io/upgrade/jobs/4706312005 | "4d" (≈Jun 16) | Silent, growth startup — likely OK | Remote, junior data analyst; SQL/BI fit; gap: BA-leaning | speedyapply NEW_GRAD |
| Hitachi | Industrial/IT conglomerate; large | Data Scientist I or II (MAD-BS-OR) | https://hitachi.wd1.myworkdayjobs.com/en-US/hitachi/job/HTA-NCP-Hillsboro-OR/Data-Scientist-I-or-II--MAD-BS-OR-_R0128931 | "8d" (≈Jun 12) | Silent, larger company — **verify** | Entry DS I; analytics/ML fit; gap: policy unread | speedyapply NEW_GRAD |
| DISH (EchoStar) | Satellite/wireless; large | Data Scientist I – Customer Lifecycle | https://dish.jibeapply.com/jobs/99226 | "16d" (≈Jun 4) | Silent, larger company — **verify** | Entry DS, lifecycle analytics; gap: policy + churn-modeling vs GenAI | speedyapply NEW_GRAD |
| Marvell | Semiconductors; large public | AI Solutions Analyst – Early Career | https://marvell.wd1.myworkdayjobs.com/en-US/marvellcareers/job/Santa-Clara-CA/AI-Solutions-Analyst---Early-Career_2601236 | "23d" (≈May 28) | Silent, larger company — **verify** | Early-career AI-solutions (adjacent to AI Solutions Engineer); gap: semis domain | speedyapply NEW_GRAD |
| TreeHouse Foods | Private-label food mfg; large | Associate Product Data Scientist | https://treehouse.wd1.myworkdayjobs.com/en-US/treehousecareers/job/USA-WI-De-Pere/Associate-Product-Data-Scientist_R30383 | "15d" (≈Jun 5) | Silent, larger company — **verify** | Entry product DS; analytics fit; gap: CPG domain | speedyapply NEW_GRAD |
| Node | Data/AI services; small | Junior AI/ML Engineer | https://apply.workable.com/node/j/20EDF55068/ | "5d" (≈Jun 15) | Silent, small — likely OK | Junior AI/ML eng at a small shop; strong stack fit; gap: Herndon VA may be govt-adjacent — confirm no clearance | speedyapply NEW_GRAD |
| SyntheticFi | Fintech startup (synthetic/AI finance); seed/early | Founding Data Analyst | https://jobright.ai/jobs/info/6a34fdf1ce501060b5cf2f48 | Jun 19 | Silent, small startup — likely OK | Early "founding" data hire, SF; broad ownership fit; gap: title is analyst not eng | jobright DA tracker |
| Quantifind | Risk/fraud analytics (NLP on entities); mid-size | Associate Data Scientist | https://jobright.ai/jobs/info/698aa6d80f6f7e7a2ce5dc4e | Jun 19 (multiple reqs) | Silent, mid-size — verify | Entry DS, NLP/analytics fit; gap: domain-specific (sanctions/risk) | jobright DA tracker |
| FNBO (First National Bank of Omaha) | Regional bank; mid-large | Associate II – AI Adoption & Enablement (Omaha, onsite) | https://firstnational.wd12.myworkdayjobs.com/en-US/fnbocareers/job/Omaha---FN-Tower/Associate-II--AI-Adoption---Enablement--onsite-Omaha--NE-_R-20261028 | "4d" (≈Jun 16) | Silent, larger company — **verify** | Entry AI-enablement (adjacent to Solutions/FDE); gap: enablement vs build, onsite-only | speedyapply NEW_GRAD |
| Quadric | Edge-AI chip startup; small | Data Scientist – New Grad – Model Optimization | https://apply.workable.com/quadric-dot-i-o-inc/j/5A15DE8CCE/ | "30d" (≈May 21, window edge) | Silent, small startup — likely OK | Explicit New Grad DS; model-optimization fit; gap: recency at edge, HW-adjacent | speedyapply NEW_GRAD |
| Capital One | Bank/fintech; large public | Applied Researcher I – AI Foundations (LLM finetuning/agentic) | https://capitalone.wd12.myworkdayjobs.com/en-US/capital_one/job/New-York-NY/Applied-Researcher-I--AI-Foundations-_R237204 | "11d" (≈Jun 9) | **Verify (Cap One historically restrictive on sponsorship — but OPT needs none)** | LLM-finetuning/agentic = very on-profile; gaps: "Researcher" (research-leaning) + Cap One immigration nuances | speedyapply NEW_GRAD |

### Tier 3 — Long shots / needs verification / likely blocked

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| NVIDIA | AI/GPU compute; large public (non-FAANG, in scope) | High-Performance LLM Training Engineer – New College Grad 2026 | https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/High-Performance-LLM-Training-Engineer---New-College-Grad-2026_JR2019451-1 | "4d" (≈Jun 16) — now **in-window** (was recency-unverified prior run) | Silent, larger company — **verify** | In scope & recent, but training-infra/systems-heavy vs applied-AI-product profile — fit gap keeps it here | speedyapply NEW_GRAD |
| Snowflake | Data-cloud platform; large public | AI Research Scientist – New Grad – Agents & Reinforcement Learning | https://jobs.ashbyhq.com/snowflake/1bad12df-f443-426f-9d09-e96fc780d698 | "3d" (≈Jun 17) | Silent, larger company — **verify** | **Now has a real direct URL** (prior run logged it without one). Research-not-applied-eng + needs JD/visa check | speedyapply NEW_GRAD |
| Axon | Law-enforcement tech (tasers/body-cams/cloud); large public | AI Scientist I | https://job-boards.greenhouse.io/axon/jobs/7746492003 | "29d" (≈May 22, window edge) | Unclear — **verify** | LE-adjacent → possible background/citizenship constraints; recency at edge | speedyapply NEW_GRAD |
| Allen Control Systems | Counter-drone robotic weapon systems; startup | Computer Vision & Machine Learning – Junior | https://jobs.ashbyhq.com/allen-control-systems/cfb348d0-ab31-4fa5-9bd5-def1de764ca9 | "17d" (≈Jun 3) | **Likely blocked** — defense/weapons → ITAR US-person very likely | Austin, TX & junior CV/ML (appealing) but ITAR almost certainly disqualifies F-1 OPT | speedyapply NEW_GRAD |
| Sierra Nevada Corporation | Aerospace/defense systems; large | AI Agent Developer I | https://snc.wd1.myworkdayjobs.com/en-US/snc_external_career_site/job/Sparks-NV/AI-Agent-Developer-I_R0030085 | "8d" (≈Jun 12) | **Likely blocked** — defense → US-citizen/clearance likely | Great title (Agent Developer I) but defense prime usually citizen-only | speedyapply NEW_GRAD |
| A-TEK | Federal IT/AI contractor | Federal AI Solutions Engineer – Entry Level | https://job-boards.greenhouse.io/atek/jobs/5250419008 | "10d" (≈Jun 10) | **Likely blocked** — "Federal" → clearance/citizenship likely | Entry AI Solutions Engineer fit, but federal contracting usually US-person | speedyapply NEW_GRAD |
| Oklahoma State Government | State govt | Junior Data Scientist | https://okgov.wd1.myworkdayjobs.com/en-US/okgovjobs/job/Oklahoma-County/Junior-Data-Scientist_JR61363 | "4d" (≈Jun 16) | Unclear — **verify** | Public-sector roles often need state residency / work-auth specifics | speedyapply NEW_GRAD |

### Recency unverified (in-window per tracker age but no calendar date confirmable, JD 403)
| Company | Role | Direct link | Note |
|---|---|---|---|
| KeyBank | Quantitative Analytics Associate / – Capital | https://keybank.wd5.myworkdayjobs.com/en-US/external_career_site/job/Brooklyn-OH/Quantitative-Analytics-Associate_R-40079 | Clean fit for **Quantitative Data Analyst (non-trading-floor)** target; "11d"/Jun 15 per trackers but JD/visa unread. Large bank → verify |
| Hyve Solutions (TD Synnex) | Supply Chain AI & Analytics Associate | https://synnex.wd5.myworkdayjobs.com/en-US/hyvecareers/job/Fremont-CA/Supply-Chain-AI---Analytics-Associate_R51695 | "23d", AI+analytics associate; JD unread |
| Smithfield Foods | Associate AI Enablement Analyst | https://smithfieldfoods.wd1.myworkdayjobs.com/en-US/careers/job/Smithfield-VA/Associate-AI-Enablement-Analyst_R-2026-7552 | "12d", AI-enablement (adjacent to Solutions/FDE); JD unread |

### Excluded (logged so future runs don't re-surface)
- **Defense / federal / clearance (US-person almost certain):** True Anomaly (Autonomy Eng, Platform Eng AI), Inversion Space, Raytheon (Algorithm Systems Eng II, Plano TX), Leidos, GDIT, KBR, Booz Allen, Everwatch, Lentech, AITHERAS, Radiance Technologies, Steampunk, Bluehawk, Dynamis, Integral Federal, Applied Information Sciences, Carnegie Mellon **SEI** roles (FFRDC). All visa-blocked or near-certain.
- **Non-US geography (F-1 OPT is US-only):** Boeing Junior Data Scientist (Richmond, CANADA), AlgaeCal & Amexio (Canada), UniHomes (UK), Wistron NeWeb (Taiwan), Renault (Tunisia), TensorOps (EU remote), Quantiphi (Bengaluru, India).
- **Wet-lab / clinical / non-data research (not applied-AI/data-eng):** Edwards Lifesciences, Exact Sciences, Novartis, MSD, Thermo Fisher, Caris Life Sciences, Flatiron Health (Statistical Programming), Precision AQ/Medicine, Lila Sciences (science-research scientist roles), numerous "Research Assistant/Coordinator/Clinical Data Abstractor" rows on jobright.
- **Already logged 2026-06-20 12:00** (not repeated): Astera Labs NCG 2026, Home Depot Assoc DS (Req183993), Caterpillar Supply Chain DA, Dealer Tire Assoc DS, VHB DS, True Anomaly ML Eng.

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Associate Data Scientist" / "Data Scientist I"** — by far the most common entry rung touching this profile (Jerry, PNC, USAA, Hitachi, DISH, TreeHouse, TIFIN, Quantifind…). Confirm as first-class search term (already flagged last run).
- **"AI Solutions Analyst" / "AI Enablement Analyst/Strategist" / "AI Adoption & Enablement Associate"** (Marvell, Smithfield, FNBO, GlobalFoundries, Housecall Pro) — customer/internal applied-AI roles **adjacent to the Forward-Deployed / AI Solutions Engineer** targets. Many are more "enablement/ops" than build — screen the JD.
- **"Associate Value Engineer (AI)"** (Celonis Orbit) — new-grad program, FDE-adjacent.
- **"Quantitative Analytics Associate"** (KeyBank) / **"Client Quantitative Analyst I"** (BofA) — clean matches for the **Quantitative Data Analyst (non-trading-floor)** target.
- **"Applied Researcher I – AI Foundations"** (Capital One) — LLM-finetuning/agentic work that maps to the candidate's QLoRA/Mistral flagship, though research-titled.
- **"Associate Engineer – Analytical AI Engineering"** (BMS) and **"Engineer I – New Grad – Agentic AI"** (CrowdStrike) — confirm "Agentic AI" as a high-signal keyword for this profile.

### TODO for next (daily) run
- Community boards: HN "Who is hiring" thread id **48357725** is the live board to mine, but HN + Algolia API + GitHub-pages mirrors + workatastartup ALL 403'd the fetcher today — find a readable path (e.g. authenticated fetch, or the `hnrss`/`hnjobs.emilburzo.com` feeds) before relying on it.
- JD/visa verification remains the biggest gap: every ATS host (greenhouse/workday/ashby/oracle/simplify) 403s. Until a readable path exists, all visa buckets stay inferred.
- SimplifyJobs DS/AI/ML section (37 roles) went unread due to README truncation — try fetching its raw listings JSON or paginating.

---

## Run: 2026-06-20 18:30

One thorough daily pass, **24h window** (≈Jun 19–20). Read `leads_log.md` in
full first; de-duped against all prior runs.

**Coverage & honesty notes (read before trusting visa buckets):**
- **Sources read successfully (via `raw.githubusercontent.com`, not blocked):**
  `jobright-ai/2026-Data-Analysis-New-Grad`, `jobright-ai/2026-Business-Analyst-New-Grad`,
  `speedyapply/2026-AI-College-Jobs` (NEW_GRAD_USA), `zapplyjobs/New-Grad-Data-Science-Positions`.
  Filtered each to rows aged **0d/1d** or dated **Jun 19–20**.
- **Blocked again (HTTP 403, unchanged from prior runs):** every individual JD/ATS
  host I tried — `*.myworkdayjobs.com` (Morningstar), `jobs.smartrecruiters.com`
  (SBT Global), `careers.draftkings.com`, `greenhouse.io`. **I could not read a
  single JD body**, so every visa bucket below is inferred from company type +
  role, NOT JD text. Each "verify" must be opened manually.
- **Community boards: still unreadable.** HN "Who is hiring" thread `48357725`
  via Algolia API **403'd**, GitHub-pages mirror `hnjobs.emilburzo.com` **403'd**.
  `SimplifyJobs/New-Grad-Positions` README truncated before its AI/ML section
  (same as prior runs); its `listings.json` exceeded the fetcher's 10 MB content
  limit. **Nothing from community boards logged this run** — none could be machine-read.
- **Recency basis:** jobright rows carry calendar dates (Jun 19/20 used directly);
  speedyapply/zapplyjobs rows carry an "age" field (0d/1d) read against the Jun 20
  tracker refresh. DraftKings date/level/salary confirmed via web search (Built In /
  ZipRecruiter / careers page metadata), JD body itself unread.
- **De-duped out as already logged:** Dealer Tire Assoc DS, Home Depot Assoc DS
  (Req183993), True Anomaly ML Eng I–III, Tanium Corporate AI Engineer, Astera Labs —
  all appear again in trackers today but were logged in prior runs; not repeated.

### Tier 1 — Hot & strong fit
_None clear the bar this run. The freshest new rows are analyst/quant-analyst roles (good target-title fits) but JD bodies 403'd so visa/YoE unverified, and none is a strong applied-GenAI-engineering match. Kept honestly in Tier 2._

### Tier 2 — Worth a look (good fit, one caveat — caveat is "visa unverified, JD 403" unless noted)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| SBT Global | Tech/IT services & products; small-mid | Junior Data Analyst – Operations / Sales Analytics | https://jobs.smartrecruiters.com/SBTGlobalInc/3743990013715446-junior-data-analyst-operations-sales-analytics- | "0d" (≈Jun 20) | Silent, small/mid — likely OK | "Junior Data Analyst" = exact entry target title; small co lowers visa risk; gap: ops/sales analytics (BI/SQL) not AI-eng, JD 403 so YoE/visa unread | speedyapply NEW_GRAD |
| Morningstar | Independent investment research/data; large public (~10k) | Associate Quantitative Analyst | https://morningstar.wd5.myworkdayjobs.com/en-US/confidential/job/Chicago/Associate-Quantitative-Analyst_REQ-055869 | "1d" (≈Jun 19) | Silent, larger company — **verify** | Clean fit for **Quantitative Data Analyst (non-trading-floor)** target; investment-research not trading-floor; gap: large-co immigration policy + JD 403 | speedyapply NEW_GRAD |
| DraftKings | Digital sports betting / iGaming; large public | Analyst I, Casino Analytics (Hybrid, Boston) | https://careers.draftkings.com/jobs/jr14374/analyst-i-casino-analytics/ | Jun 20 (jobright date; level/salary confirmed via web) | Silent, larger company — **verify**; NOTE regulated-gaming **state gaming license** may be required (licensure, not citizenship — but adds a background-check step) | Junior analytics, $64–80k, reporting/experiment analysis = solid Data Analyst fit; gaps: iGaming domain + gaming-license step + large-co policy | jobright Data-Analysis + web |

### Tier 3 — Long shots / needs verification / likely blocked

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Defense Unicorns | DoD software/platform (mission software for defense/space); growth-stage | Forward Deployed Engineer – Data Engineer – Space (Remote) | https://job-boards.greenhouse.io/defenseunicorns/jobs/5169676007 | "1d" (≈Jun 19) | **Likely blocked** — DoD/space mission software → US-person / clearance very likely | Title is a bullseye (**Forward Deployed + Data Engineer**, both target titles) and remote, but defense/space programs almost always require US-person; confirm before effort | zapplyjobs DS tracker |

### Excluded (logged so future runs don't re-surface)
- **FAANG-tier (handled separately via referral):** Microsoft – Data Engineer II ("1d"), Amazon – Data Engineer, PV Prime Video TV ("1d").
- **Defense / federal / clearance (US-person near-certain):** Boeing – Business Intelligence Analyst Assoc/Mid (Tukwila WA, Jun 20); Booz Allen Hamilton – Cybersecurity AI/ML Engineer (McLean) and AI/ML Engineer (Arlington); General Dynamics IT – Norwegian Analyst (MacDill AFB).
- **Internship, not FTE:** State Street – BestX AI Engineer (Full-time Internship Jul–Dec 2026).
- **Wet-lab / clinical / non-data research (not applied-AI/data-eng fit):** Edwards Lifesciences – Research Scientist I; Thermo Fisher – Associate Research Scientist (Vaccines); GeneDx – Assistant Clinical Analyst I; Eli Lilly – Post-Doctoral Scientist (Human Genomics); Carta Healthcare – Clinical Data Abstractor; Samaritan Daytop Village – Research Associate.
- **Non-target BA / non-technical analyst rows** (jobright Business-Analyst tracker Jun 19–20): Public Consulting Group (IT BA, public sector), Moose Toys (BA), SFPUC / San Francisco PUC (IS BA), Insurify (BA), Optum (BA), Radiant Logistics (BA), Capital One (Business Analyst Associate – Feb 2027) — these are process/requirements BA roles, not data/analytics-engineering; skipped.
- **Already logged in prior runs** (not repeated): Dealer Tire – Associate Data Scientist; Home Depot – Associate Data Scientist (Req183993); True Anomaly – ML Engineer I–III; Tanium – Corporate AI Engineer; Astera Labs roles.

### Bonus — adjacent titles seen this run
- **"Associate Quantitative Analyst"** (Morningstar) — reinforces the **Quantitative Data Analyst (non-trading-floor)** target at a research/data shop (not a trading desk); good keyword.
- **"Forward Deployed Engineer – Data Engineer"** (Defense Unicorns) — confirms FDE+DataEng combo titles exist new-grad-ish, but the live instances this cycle skew defense; broaden the FDE search toward commercial-SaaS employers (Palantir-style FDE roles at non-defense startups).

### TODO for next (daily) run
- Same two structural blockers persist and are the top priority to solve: (1) every ATS/career host 403s the fetcher → all visa buckets remain inferred, not JD-verified; (2) all HN "who's hiring" paths (Algolia API, emilburzo mirror, GitHub-pages mirror, workatastartup) 403 → community boards still uncovered. Find an authenticated/alternate fetch path for at least one of each.
- SimplifyJobs `listings.json` is >10 MB (fetcher cap) and README truncates before the AI/ML table — try a ranged/paginated fetch or the per-category JSON if one exists.

---

## Run: 2026-06-20 18:48 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Second backfill of the
day, run with a wider budget. Uses a **30-day** recency window (~May 21 – Jun 20)
instead of the normal 24h. Future daily runs should keep using 24h and treat
everything below as already-seen. Read `leads_log.md` in full first and de-duped
against ALL prior runs (12:00, 05:21 backfill, 18:30).

**Coverage & honesty notes (read before trusting anything below):**
- **Fully covered (loaded via `raw.githubusercontent.com`, not blocked):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` — read in full.
  - `zapplyjobs/New-Grad-Data-Science-Positions` — read in full (large; AI/ML/DataEng
    subsets all pulled). This was the richest source this run (~977 listings / 178 cos).
  - `jobright-ai/2026-Data-Analysis-New-Grad` — loaded, but the tracker now states
    **"only jobs posted in the last 7 days are listed due to capacity constraints,"**
    so its 30-day depth was unavailable this run (only Jun 13–20 rows visible).
  - `jobright-ai/2026-Business-Analyst-New-Grad` — loaded; **no data/analytics-eng
    rows**, only process/requirements BA roles → nothing logged from it.
- **NOT covered / blocked this run (be explicit):**
  - **Individual JD verification — ALL blocked again (HTTP 403):** every ATS host
    (`*.myworkdayjobs.com`, greenhouse, `jobs.ashbyhq.com`, oracle cloud,
    `jobs.smartrecruiters.com`). **I could not read a single JD body**, so EVERY
    visa bucket below is inferred from company type + role, NOT JD text. Every
    "verify" must be opened manually. Same structural blocker as all prior runs.
  - **Seniority caveat:** because JDs are unreadable, roles NOT explicitly labeled
    new-grad/junior/associate-I/"I"/"Officer"/"Launch Program" have **seniority
    unverified** — flagged inline. Several applied-AI titles below could be mid-level.
  - **Community boards — still largely unreadable, but new findings:**
    - HN "Who is hiring (June 2026)" thread `48357725`: HN Algolia items API,
      Algolia search API, `hnrss.org`, and the **`hnhiring.com/june-2026` mirror all
      403'd the fetcher.** A `WebSearch` *over* `hnhiring.com` DID return partial
      text (see Community section) but **no per-post direct links** — so HN leads are
      logged only as informal/no-link items, honestly flagged.
    - **`hnhiring.com` is confirmed to exist and mirrors the thread by month/tech/
      location** (e.g. `/june-2026`, `/locations/remote`, `/technologies/python`).
      It 403s a direct fetch but is searchable. Flag for future runs: try its API or
      an authenticated path.
    - Reddit (`r/dataengineering` search JSON) — **fetch blocked entirely** ("unable
      to fetch from www.reddit.com"). No Discord/Slack boards machine-readable.
  - LinkedIn / Indeed / Glassdoor / Wellfound / startup.jobs: only aggregator landing
    pages or 403s, no per-posting dates or stable direct links — nothing logged from them.
- **Recency basis:** speedyapply/zapplyjobs carry an "age" field (e.g. "2d","5d","30d")
  read against the Jun 20 tracker refresh; zapplyjobs ages in minutes/hours ("14m","2h",
  "7h") are scraper **first-seen** stamps, NOT guaranteed post dates — flagged inline.
  jobright rows carry calendar dates.
- **De-duped out as already logged** (appear again in trackers but NOT repeated below):
  Astera Labs ML NCG (4646633005), Home Depot Assoc DS, Dealer Tire Assoc DS, Caterpillar
  Supply Chain DA, True Anomaly ML, Snowflake AI Research Sci, NVIDIA LLM Training NCG,
  Jerry Assoc DS, CrowdStrike Engineer I Agentic AI, Fortinet Applied AI New Grad (23077),
  Tanium Corporate AI Eng, Capital One Applied Researcher I, KeyBank Quant Analytics Assoc,
  Defense Unicorns FDE Data Eng, SBT Global Jr DA, Morningstar Assoc Quant, DraftKings,
  Unity ML new-grad. (Bank of America Client Quant Analyst I was previously only a *bonus*
  mention — it is logged as a proper row below.)

### Tier 1 — Hot & strong fit
_All entry/early-labeled, recent, non-defense, non-FAANG. Visa buckets inferred (JDs 403)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| AbbVie | Biopharma; large public (~50k) | Associate Data Engineer I | https://jobs.smartrecruiters.com/AbbVie/3743990013652366 | "3d" (≈Jun 17) | Silent, larger company — **verify** | **Explicitly entry ("Associate…I")** Data Engineer — clean fit for the dbt/Airflow/SQL side; gap: pharma domain + large-co policy unread | zapplyjobs DS |
| SS&C Technologies | FinTech/fund-admin software; large public (~27k) | Software & Data Engineer – Financial Technology (Launch Program) | https://ssctech.wd1.myworkdayjobs.com/ssctechnologies/job/Union-NJ/Software---Data-Engineer---Financial-Technology---Launch-Program_R42203 | "2d" (≈Jun 18) | Silent, larger company — **verify** | **"Launch Program" = new-grad track**; data+software eng at a fintech; strong stack overlap; gap: large-co policy unread | zapplyjobs DS |
| Caterpillar | Heavy equipment; large enterprise (non-FAANG) | Data Engineer, Cat Digital Data & AI | https://cat.wd5.myworkdayjobs.com/caterpillarcareers/job/Irving-Texas/Data-Engineer--Cat-Digital-Data---AI_R0000377847 | "2h" first-seen (≈Jun 20) | Silent, larger company — **verify** | **Irving, TX = DFW-local.** Data Eng on a Data & AI team — target title + commute fit; gap: **seniority unverified** (JD 403) + large-co policy | zapplyjobs DS |

### Tier 2 — Worth a look (good fit; caveat = seniority and/or visa unverified, JD 403)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| NewsBreak | Local-news/content app w/ ad-AI; growth-stage | Applied AI Engineer, Advertising Agents | https://job-boards.greenhouse.io/newsbreak/jobs/4690262006 | "2d" (≈Jun 18) | Silent, growth-stage — likely OK | **Exact target title** + agentic ad work = bullseye for LangGraph/agent flagship; gap: seniority unverified | zapplyjobs DS |
| State Street | Custody bank / asset servicing; large public | AI Engineer – GenAI & Agentic Systems (Officer) | https://statestreet.wd1.myworkdayjobs.com/Global/job/Quincy-Massachusetts/AI-Engineer---GenAI---Agentic-Systems--Officer-_R-792531 | "3d" (≈Jun 17) | Silent, larger company — **verify** | GenAI + **agentic** = direct match; "Officer" is an entry-professional rung; gap: large-bank policy + Officer≠guaranteed-junior | zapplyjobs DS |
| Citi | Global bank; large public | Generative AI Engineer (Officer) | https://citi.wd5.myworkdayjobs.com/2/job/Jacksonville-Florida-United-States/Generative-AI-Engineer--Officer_26964480-1 | "2d" (≈Jun 18) | Silent, larger company — **verify** | GenAI target title; "Officer" entry rung; gap: large-bank immigration policy unread | zapplyjobs DS |
| Docker | Dev-tools / containers; mid-size private | Machine Learning Engineer | https://jobs.ashbyhq.com/docker/29af4c7f-6c9b-4bb4-a5fa-4950fa292be4/application | "5d" (≈Jun 15) | Silent, mid-size — likely OK | Strong stack-culture fit (Python/Docker-native); mid-size lowers visa risk; gap: seniority unverified | zapplyjobs DS |
| CarGurus | Auto-marketplace; mid-large public | Machine Learning Operations Engineer | https://careers.cargurus.com/us/en/job/8009102?gh_jid=8009102 | "4d" (≈Jun 16) | Silent, larger company — **verify** | **MLOps is a target title**; Airflow/Docker/deploy overlap; gap: seniority unverified | zapplyjobs DS |
| BlackRock | Asset management; large public | Applied AI Engineer – Fundamental Equity Tech | https://blackrock.wd1.myworkdayjobs.com/blackrock_professional/job/San-Francisco-CA/Applied-AI-Engineer---Fundamental-Equity-Tech-Investing-Team_R263834 | "5d" (≈Jun 15) | Silent, larger company — **verify** | Applied-AI target title in an investing-tech team; gap: seniority unverified + large-finance policy | zapplyjobs DS |
| Bank of America | Global bank; large public | Client Quantitative Analyst I – Analytics Transformation | https://ghr.wd1.myworkdayjobs.com/en-US/us-emplsv/job/New-York/Client-Quantitative-Analyst-I---Analytics-Transformation_26019832 | "8d" (≈Jun 12) | Silent, larger company — **verify** | **"I" = entry**; clean fit for the Quantitative Data Analyst (non-trading-floor) target; gap: large-bank policy | speedyapply NEW_GRAD |
| Franklin Templeton | Asset management; large public | Junior Quant Developer | https://franklintempleton.wd5.myworkdayjobs.com/en-US/primary-external-1/job/New-York-New-York-United-States-of-America/Junior-Quant-Developer_868307-1 | "3d" (≈Jun 17) | Silent, larger company — **verify** | **"Junior"** quant dev; Python/SQL fit, quant-analyst-adjacent; gap: large-finance policy | speedyapply NEW_GRAD |
| BlackRock | Asset management; large public | Quantitative Modeler, Associate – QMR | https://blackrock.wd1.myworkdayjobs.com/en-US/blackrock_professional/job/New-York-NY/Quantitative-Modeler--Associate---QMR_R264630-1 | "4d" (≈Jun 16) | Silent, larger company — **verify** | "Associate" rung, quant-modeling; analytics/ML fit; gap: more modeling-heavy than applied-GenAI | speedyapply NEW_GRAD |
| Cape | Privacy-first mobile carrier; startup | Data Engineer | https://jobs.ashbyhq.com/cape/4b93114b-59c0-4f15-91f8-843083b28c3c/application | "2d" (≈Jun 18) | Silent, small startup — likely OK | Startup Data Eng (broad ownership); low visa risk; gap: seniority unverified, NYC onsite likely | zapplyjobs DS |
| AbbVie | Biopharma; large public | Associate Data Engineer II | https://jobs.smartrecruiters.com/AbbVie/3743990013651001 | "3d" (≈Jun 17) | Silent, larger company — **verify** | Same team as the Tier-1 "I" row, one rung up; data-eng fit; gap: "II" may want ~2 yrs | zapplyjobs DS |
| CVS Health | Health services/pharmacy; large public | Data Engineer | https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/TX---Irving/Data-Engineer_R0942270 | "1h" first-seen (≈Jun 20) | Silent, larger company — **verify** | **Irving, TX = DFW-local.** Data-eng fit + commute; gap: seniority unverified + large-co policy | zapplyjobs DS |
| Elevance Health | Health insurer (formerly Anthem); large public | Gen AI Engineer | https://elevancehealth.wd1.myworkdayjobs.com/ANT/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Gen-AI-Engineer_JR197275 | "2d" (≈Jun 18) | Silent, larger company — **verify** | GenAI target title; multiple locations; gap: seniority unverified + healthcare-payer policy | zapplyjobs DS |
| Cardinal Health | Healthcare services/distribution; large public | Data/AI Engineer | https://cardinalhealth.wd1.myworkdayjobs.com/EXT/job/US-Nationwide-FIELD/Data-AI-Engineer_20182288 | "5d" (≈Jun 15) | Silent, larger company — **verify** | Data+AI eng, **nationwide/remote-friendly**; stack fit; gap: seniority unverified | zapplyjobs DS |

### Tier 3 — Long shots / needs verification / seniority or domain risk

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Westinghouse Electric | Nuclear power tech; large | Data Scientist – New Grad Leadership Program | https://jobright.ai/jobs/info/6a111f6983d714428982aa0a | Jun 19 | Unclear — **verify** | Explicit new-grad program (appealing) BUT **nuclear → export-control/US-person restrictions plausible**; confirm before effort | jobright DA |
| Zoom | Video/collab SaaS; large public | Machine Learning Engineer | https://zoom.wd5.myworkdayjobs.com/zoom/job/Seattle-WA/Machine-Learning-Engineer_R19190 | "7h" first-seen (≈Jun 20) | Silent, larger company — **verify** | Good ML fit but **seniority unverified** (likely mid); JD 403 | zapplyjobs DS |
| KLA | Semiconductor process control; large public | AI/ML Engineer – Systems | https://kla.wd1.myworkdayjobs.com/Search/job/Ann-Arbor-MI/AI-ML-Engineer---Systems_2635516-1 | "2d" (≈Jun 18) | Silent, larger company — **verify** | Semis/systems-ML heavier than applied-GenAI; seniority unverified | zapplyjobs DS |
| DoorDash | Food delivery; large public (non-FAANG) | Software Engineer, Machine Learning Infrastructure | https://job-boards.greenhouse.io/doordashusa/jobs/8013249 | "2d" (≈Jun 18) | Silent, larger company — **verify** | ML-infra heavy vs applied-AI-product; seniority unverified | zapplyjobs DS |
| Fiserv | Payments/fintech; large public | Machine Learning Software Engineer (AI) | https://fiserv.wd5.myworkdayjobs.com/ext/job/Alpharetta-Georgia/Software-Development-Engineer--AI---ML-_R-10373747 | "6d" (≈Jun 14) | Silent, larger company — **verify** | ML/AI SWE fit; seniority unverified; large-co policy | zapplyjobs DS |
| Tradeweb / ICD | Fixed-income trading-tech / treasury; mid-large | AI Engineer | https://ecnf.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX/job/301803 | "3d" (≈Jun 17) | Silent, larger company — **verify** | AI Engineer target title at a fintech; **link resolves to a shared Oracle req (Tradeweb/ICD ambiguous)** + seniority unverified | zapplyjobs DS |
| ICF | Consulting (incl. govt clients); large public | Data Engineer (Databricks) – Remote USA | https://icf.wd5.myworkdayjobs.com/ICFExternal_Career_Site/job/Reston-VA/Data-Engineer--Databricks----Remote-USA_R2602105 | "4d" (≈Jun 16) | Unclear — **verify** | Remote + Databricks fit, BUT ICF does federal work → some roles need clearance/US-person; confirm this one is commercial | zapplyjobs DS |
| Astera Labs | Connectivity semis for AI infra; mid-large public | AI/ML Engineer · ML Infrastructure Engineer | https://job-boards.greenhouse.io/asteralabs/jobs/4706552005 · https://job-boards.greenhouse.io/asteralabs/jobs/4706340005 | "4d" (≈Jun 16) | Silent, larger company — **verify** | Additional Astera reqs beyond the logged NCG; ML-for-hardware/infra heavier than RAG/LLM; seniority unverified | zapplyjobs DS |
| Tesla | EV/energy/AI; large (non-FAANG, in scope) | AI Engineer Intern · Applied AI Engineer Intern (AI HW) · ML Platform Intern · Data Engineer Intern | https://www.tesla.com/careers/search/job/259784 · /262946 · /269812 · /269828 | "14m" first-seen — **recency UNVERIFIED** (scraper stamp) | Silent, larger company — **verify** | Target type includes "Intern", but these read as **student internships** and candidate graduates May 2026 → weak timing fit; recency unconfirmed | zapplyjobs DS |

### Community / informal leads (HN "Who is hiring (June 2026)")
_Surfaced only via a `WebSearch` over `hnhiring.com` (the page itself + HN/Algolia APIs all 403'd). **No per-post direct links were obtainable**, so these are logged honestly as unlinked and unverified — do NOT treat as confirmed without finding the original comment._
- **Emergences Labs** — "AI / Systems Engineer," **Remote (US)**, ~$120–150k + equity, building "NeoHuman" (eval-infra desktop product). Stack/role plausibly a strong applied-AI fit. **No direct link captured.**
- **Unnamed early-stage AI fintech** — "Junior Full-Stack Engineer" (web/mobile/AI features, work directly with CEO/CTO). Junior + AI + startup = on-profile, but **no company name or link captured.**
- **Unnamed company** — "Data Engineer (Remote)" building a transformation pipeline on **Snowflake + dbt + Airflow** — near-exact stack match, but **no company name or link captured.**
- **Capital Technology Group** — Senior AI/ML Engineer, Remote US, $150–200k — **EXCLUDED**: senior + explicitly "federal clients" (US-person likely).

### Excluded (logged so future runs don't re-surface)
- **FAANG-tier (referral track):** Microsoft (Data Engineer / Data Engineer II), Amazon/AWS (Data Engineer SCOT-Inbound, PV Prime Video, IAM & Abuse, WW Ops Finance, Decision Intelligence), ByteDance/TikTok interns.
- **Defense / federal / clearance (US-person near-certain):** Booz Allen Hamilton (AI/ML Eng Arlington, Cybersecurity AI/ML McLean, Special Missions DE Fort Benning, Azure DE McLean), GDIT (Agentic AI Eng Falls Church, DE-Junior Camp Smith), Leidos (Computer Vision AI/ML Huntsville, CMDB DE Tampa), KBR (TAGM DE Redstone Arsenal), Guidehouse (DE San Antonio, Palantir DE McLean), Amentum (DE Mid Pearl Harbor), Anduril (DE Quality Intelligence Costa Mesa), Defense Unicorns (FDE DE Space — already logged), Capital Technology Group (federal, from HN).
- **PhD-required / pure research:** Figma (DS Core Data PhD 2026), Citadel Securities (ML Researcher PhD), NVIDIA (Research Scientist Efficient DL NCG; Systems Perf Eng Agentic AI Workloads; Deep Learning Computer Architect — systems/HW), DoorDash (AI Research Fellowship — fellowship + 50d, out of window).
- **Senior/manager/director:** Morgan Stanley (Data AI Engineer, Dir P4), Mastercard (Manager, Data Engineering), Comcast (Data Engineer 3).
- **Wet-lab / clinical:** Carta Healthcare (Clinical Data Abstractor), Edwards Lifesciences (Research Scientist I).
- **Non-target / co-op:** TD Bank (2026 Fall Co-op DE — co-op/student), jobright Business-Analyst tracker rows (process/requirements BA, not data-eng).
- **Generic large-co Data Engineer rows not individually listed** (seniority unverified, lower priority, captured here so they aren't re-surfaced as "new"): Cisco (RTP NC ×2), The Hartford (Charlotte), RELX/LexisNexis (DE II Alpharetta), Vanguard (DE Specialist Wayne PA), Q2 (DE Cary NC), Astreya (Santa Clara), Caterpillar (DE Peoria IL — non-local), Zoom (additional ML reqs R19271/R17822).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Officer" (Citi/State Street)** — at big banks this is an entry-to-early professional rung; a high-signal keyword for entry-level GenAI/AI-engineer roles that don't say "junior."
- **"Launch Program" / "Leadership Program" (SS&C, Westinghouse)** — new-grad rotational tracks; good keywords to catch entry roles that omit "new grad" in the title.
- **"Associate Data Engineer I/II" (AbbVie)** — explicit entry data-eng rung; add alongside the already-tracked "Associate Data Scientist."
- **"Quant Developer (Junior)" / "Quantitative Modeler, Associate" / "Client Quantitative Analyst I"** (Franklin Templeton, BlackRock, BofA) — reinforce the Quantitative Data Analyst (non-trading-floor) target at asset-managers/banks.
- **"Machine Learning Operations Engineer" (CarGurus)** — confirms MLOps appears as a standalone commercial title (not just at defense/federal shops).
- **"Gen AI Engineer" / "Generative AI Engineer"** (Elevance, Citi) and **"Data/AI Engineer"** (Cardinal Health) — high-signal applied-GenAI keywords at non-tech enterprises.

### TODO for next (daily) run
- **Community boards:** `hnhiring.com` is confirmed to exist and is *searchable* (WebSearch returned text) even though direct fetch + HN/Algolia APIs all 403. Next: try `hnhiring.com`'s JSON/API endpoint or an authenticated fetch to recover per-post links for the June thread (id `48357725`). Reddit fetch is hard-blocked ("unable to fetch from www.reddit.com").
- **jobright Data-Analysis tracker** now caps visible rows at "last 7 days" — for 30-day depth, find its full Airtable/listings export.
- **JD/visa verification** remains the #1 unsolved blocker: every ATS host (workday/greenhouse/ashby/oracle/smartrecruiters) 403s. Until a readable path exists, all visa buckets stay inferred and all "seniority unverified" flags stand.
- **SimplifyJobs** AI/ML category (37 roles) still truncates before loading — try the `dev`-branch raw or a ranged fetch.

---

## Run: 2026-06-24 17:09 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-06-24 with a
wider budget. Recency window = **last 30 days (~May 25 – Jun 24)** instead of the
normal 24h, to refresh the baseline. Future daily runs should keep using 24h and
treat everything below as already-seen. Read `leads_log.md` in full first and
de-duped against ALL four prior runs (06-20 12:00, 06-20 05:21 backfill,
06-20 18:30, 06-20 18:48 backfill).

**Coverage & honesty notes (read before trusting anything below):**
- **Fully / well covered (loaded via `raw.githubusercontent.com`, not blocked):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` — loaded, but the fetcher
    **truncated after ~the first 60 rows** ("200+ additional positions" not rendered),
    so this source is **PARTIAL** this run. FAANG+/Quant/"Other" sections read; the
    long tail of Data/Analytics/ML rows was cut off. Flagged so it isn't treated as complete.
  - `jobright-ai/2026-Data-Analysis-New-Grad` (`master`) — read in full, BUT the tracker
    still **caps visible rows at "last 7 days" (Jun 17–24 only)** due to its stated capacity
    constraint. So its 30-day depth was again unavailable; only Jun 17–24 rows seen.
  - `zapplyjobs/New-Grad-Data-Science-Positions` — read; AI-Engineer / ML-Engineer /
    Data-Engineer / FDE / Analytics-Engineer / Data-Analyst sections pulled (917 listings /
    186 cos claimed). Richest source this run, same as the 06-20 18:48 backfill.
- **NOT covered / blocked this run (be explicit):**
  - **`jobright-ai/2026-AI-Machine-Learning-New-Grad`** — the `master/README.md` path
    **404'd** (repo/branch name likely changed). Did NOT recover an AI/ML-specific jobright
    tracker this run → AI/ML-engineer depth came only from speedyapply (partial) + zapplyjobs.
  - **Individual JD verification — ALL blocked again (HTTP 403):** every ATS host
    (`*.myworkdayjobs.com`, greenhouse, `jobs.ashbyhq.com`, oracle cloud, smartrecruiters).
    **I could not read a single JD body**, so EVERY visa bucket below is inferred from
    company type + role, NOT JD text. Every "verify" must be opened manually. Same
    structural blocker as all four prior runs — unchanged.
  - **Seniority caveat:** because JDs are unreadable, roles NOT explicitly labeled
    new-grad/junior/associate/"I"/"Officer"/"Entry"/"NCG"/"Launch Program" have
    **seniority unverified** — flagged inline.
  - **Community boards — still unreadable by direct fetch (same as every prior run):**
    HN "Who is hiring? (June 2026)" thread is the SAME id **`48357725`** as the 06-20 runs
    (it's still June's thread; July's isn't up yet). I tried 4 paths this run —
    `hn.algolia.com/api/v1/items/48357725` (**403**), `hnhiring.com/june-2026` (**403**),
    `hnhiring.com` remote view (**403**), `nchelluri.github.io/hnjobs/` (**403**). A
    `WebSearch` *over* `hnhiring.com` again returned partial text but **no per-post direct
    links** → HN leads logged below only as informal/unlinked (see Community section).
    Reddit/Discord/Slack: not machine-readable (hard-blocked in prior runs); not re-attempted.
  - LinkedIn / Indeed / Glassdoor / Wellfound / Built In / topstartups: only aggregator
    landing pages, no per-posting dates or stable direct links — nothing logged from them.
    No founder/recruiter LinkedIn post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows carry calendar dates (Jun 17–24 used directly).
  speedyapply rows carry an "age" field ("0d","1d","8d","15d") read against the Jun 24
  refresh. zapplyjobs ages in minutes/hours ("11m","14m","2h","17h","23h") are scraper
  **first-seen** stamps, NOT guaranteed post dates → those rows are flagged
  **recency-unverified** and kept out of the dated tiers where the stamp is sub-day.
- **De-duped out as already logged** (appear again in trackers but NOT repeated below):
  Jerry Assoc DS (now expanded to many NEW US cities incl. **Austin TX**
  `https://jobright.ai/jobs/info/6a39798e06a4fd4b1faba373` & **Remote**
  `https://jobs.ashbyhq.com/jerry.ai/839c4677-34e6-4ba2-ade2-6e4c4fba0414` — company+role
  already logged, new-location links noted here only), Astera Labs ML NCG (4646633005),
  CrowdStrike Engineer I Agentic AI, Capital One Applied Researcher I, NewsBreak Applied AI Eng,
  Elevance Gen AI Eng, Fortinet Applied AI New Grad (23077), Tanium Corporate AI Eng,
  Defense Unicorns FDE DE-Space, Caterpillar DE Cat-Digital Irving (R0000377847), CVS Data Eng
  Irving (R0942279 ≈ prior R0942270), Franklin Templeton Jr Quant Dev, BlackRock Quant Modeler,
  Bank of America Client Quant Analyst I, KeyBank Quant Analytics Assoc, Westinghouse DS NGLP,
  Quantifind Assoc DS, SyntheticFi Founding DA, Caterpillar Supply Chain DA, DraftKings Analyst I
  Casino, Fiserv ML SWE, DoorDash ML-Infra SWE, ICF DE, Cape DE, Snowflake AI Research Sci,
  NVIDIA LLM Training NCG, Quadric DS Model-Opt, Warner Bros ML Eng I.

### Tier 1 — Hot & strong fit
_Entry/new-grad-labeled or exact-target-title, recent (≤~5d), non-defense, non-FAANG. Visa buckets inferred (JDs 403); seniority noted where unverified._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| GlobalFoundries | Semiconductor foundry (chip mfg); large public (~13k) | AI/ML Systems Engineer – 2026 New College Graduate | https://globalfoundries.wd1.myworkdayjobs.com/en-US/external/job/USA---Texas---Richardson/AI-ML-Systems-Engineer---2026-New-College-Graduate-_JR-2602829 | 1d (≈Jun 23) | Silent, larger company — **verify** (commercial foundry generally OPT-OK; confirm no export-control clause) | **Richardson, TX = candidate's exact city** + explicit **NCG 2026** + AI/ML title = best authorization×recency×local combo this run; gap: systems/HW-ML heavier than RAG/LLM | speedyapply NEW_GRAD |
| Ramp | Fintech — corporate cards / spend management; growth-stage unicorn (~1k+) | Applied AI Engineer, Fullstack | https://jobs.ashbyhq.com/ramp/6a7e382f-240a-4952-b9e5-7fe2b3856bc9/application | "2h" first-seen (≈Jun 24; recency-unverified scraper stamp) | Silent, growth startup — likely OK (but Ramp is large-ish → verify) | **Exact target title "Applied AI Engineer"** + **Fullstack** = direct match to the ship-end-to-end profile; NYC; gap: seniority unverified (JD 403), recency is a first-seen stamp | zapplyjobs DS |
| Snowflake | Data-cloud platform; large public | Forward Deployed Engineer – Data Engineering | https://jobs.ashbyhq.com/snowflake/9bbafaf2-240d-4cfb-8e95-b289f0350be5/application | 1d (≈Jun 23) | Silent, larger company — **verify** | **FDE + Data Engineering = two bullseye target titles**, and **commercial** (not the defense FDEs seen before); Menlo Park; gap: FDE often expects some customer-facing exp + seniority unverified | zapplyjobs DS |

### Tier 2 — Worth a look (good fit; caveat = seniority and/or visa unverified, JD 403)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Brellium | Healthcare-AI startup (automated clinical chart audit); seed/early | Deployment Associate – AI Solutions | https://jobs.ashbyhq.com/brellium/65f55c9f-4614-4b41-a64b-0cdb6a55792e | 1d (≈Jun 23) | Silent, small startup — likely OK | **"AI Solutions" + entry "Associate" + deployment = Forward-Deployed/AI-Solutions-adjacent** target; startup lowers visa risk; gap: NYC onsite-leaning, deploy/customer-facing vs pure build | speedyapply NEW_GRAD |
| Snowflake | Data-cloud platform; large public | Forward Deployed Engineer – Finance AI | https://jobs.ashbyhq.com/snowflake/9cf335c9-f99d-4ddb-b307-0dcd3a162a09/application | 3d (≈Jun 21) | Silent, larger company — **verify** | Second commercial FDE req (Finance-AI flavor) — fintech-RAG adjacent; gap: seniority unverified | zapplyjobs DS |
| SoFi | Consumer fintech (lending/banking); large public | Associate AI Financial Planning Analyst | https://sofi.com/careers/job/7781335003?gh_jid=7781335003 | "0d" (≈Jun 24) | Silent, larger company — **verify** | Entry "Associate" + applied-AI in fintech; analytics+LLM fit; gap: analyst-leaning vs eng, large-co policy | speedyapply NEW_GRAD |
| GM Financial | Auto-finance arm of GM; large | Data Engineer – Adobe Experience Platform | https://fa-exvu-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/260399 | "17h" first-seen (≈Jun 23; recency-unverified) | Silent, larger company — **verify** | **Irving, TX = DFW-local** + Data-Eng target title; gap: AEP/martech-data niche, seniority unverified | zapplyjobs DS |
| Cox | Telecom/automotive conglomerate; large private | Data Engineer I (Entry Level) | https://cox.wd1.myworkdayjobs.com/Cox_External_Career_Site_1/job/Atlanta-GA/Data-Engineer-I---11361_R202678512 | "14m" first-seen (recency-unverified) | Silent, larger company — **verify** | **Explicitly "Entry Level / Data Engineer I"** — clean dbt/Airflow/SQL fit; gap: recency is a scraper stamp (re-confirm date), large-co policy | zapplyjobs DS |
| BlackRock | Asset management; large public | Associate – Data Engineering | https://blackrock.wd1.myworkdayjobs.com/blackrock_professional/job/Atlanta-GA/Associate---Data-Engineering_R263649-1 | 2d (≈Jun 22) | Silent, larger company — **verify** | **"Associate" entry rung** data-eng; Atlanta; stack fit; gap: large-finance policy | zapplyjobs DS |
| CVS Health | Health services/pharmacy; large public | Associate Data Engineer | https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Associate-Data-Engineer_R0942229 | 3d (≈Jun 21) | Silent, larger company — **verify** | **"Associate"** entry data-eng (distinct from the already-logged Irving DE); stack fit; gap: healthcare domain + policy | zapplyjobs DS |
| EquipmentShare | Construction-tech / equipment rental platform; growth-stage | Analytics Engineer | https://www.equipmentshare.com/careers/openings/?gh_jid=8003299 | "14m" first-seen (recency-unverified) | Silent, growth-stage — likely OK | **"Analytics Engineer" exact target title**; dbt/SQL fit; growth-co lowers visa risk; gap: recency is a scraper stamp, seniority unverified | zapplyjobs DS |
| Reach Financial | Consumer-lending fintech; growth-stage | Data Engineer (Remote) | https://job-boards.greenhouse.io/reach/jobs/8597878002 | 2d (≈Jun 22) | Silent, growth startup — likely OK | **Remote** Data-Eng at a fintech; broad-ownership fit; gap: seniority unverified | zapplyjobs DS |
| Zayo | Fiber/network infrastructure; large private | AI Engineer (Remote, US) | https://zayo.wd1.myworkdayjobs.com/Zayo_Careers/job/United-States/AI-Engineer_R0016139 | 5d (≈Jun 19) | Silent, larger company — **verify** | AI-Engineer target title + **US-remote**; gap: seniority unverified (could be mid), infra domain | zapplyjobs DS |
| Qlarant | Healthcare quality / program-integrity analytics; mid-size nonprofit | Data Scientist I | https://jobright.ai/jobs/info/6a3abc3106a4fd4b1fabe9cd | Jun 23 | Silent, mid-size — verify | **Dallas, TX = candidate-local** + entry "DS I"; analytics/anomaly-detection fit; gap: healthcare-integrity domain, GenAI angle | jobright DA |
| GumGum | Contextual-AI ad-tech; mid-size | Data Scientist I | https://jobright.ai/jobs/info/69e32f6bbe46fa3a4ef5984d | Jun 21 | Silent, mid-size — likely OK | Entry "DS I" at an AI-first ad-tech (contextual NLP/CV); good applied fit; gap: ad-tech domain | jobright DA |
| PIMCO | Fixed-income asset manager; large | Quantitative Research Analyst – Client Solutions & Analytics | https://jobright.ai/jobs/info/6a3a60fbdbedbf5680c6f785 | Jun 23 | Silent, larger company — **verify** | **Clean Quantitative Data Analyst (non-trading-floor) fit** — client-solutions analytics, not a trading desk; Python/SQL fit; gap: large-finance policy | jobright DA |
| Capital Group | Asset management (American Funds); large | Quantitative Research Associate – Systematic Portfolio Construction | https://capgroup.wd1.myworkdayjobs.com/en-US/capitalgroupcareers/job/Los-Angeles/Quantitative-Research-Associate---Systematic-Portfolio-Construction_JR6787 | 1d (≈Jun 23) | Silent, larger company — **verify** | "Associate" rung quant-research at an asset manager (non-trading-floor); analytics/ML fit; gap: modeling-heavy, large-finance policy | speedyapply NEW_GRAD |
| American Electric Power | Electric utility; large public | Data Scientist – Associate (Transmission Systems & Asset Health) | https://aep.wd1.myworkdayjobs.com/en-US/aepcareersite/job/New-Albany-OH/Data-Scientist--Associate---Mid----TRANSMISSION-Systems---Asset-Health_R16709-1 | "0d" / Jun 23–24 | Silent, larger company — **verify** | Entry "Associate" DS; anomaly-detection/asset-health = good applied-analytics fit; gap: title says "Associate–Mid" (may want some exp), utility domain | speedyapply + jobright |
| Molina Healthcare | Medicaid/Medicare managed care; large public | Analyst, Finance & Analytics (Advanced SQL / Large-Scale Data) | https://jobright.ai/jobs/info/6a34e09af6b55d12c791e4d7 | Jun 18 | Silent, larger company — **verify** | **Remote** + heavy-SQL analytics; BI/SQL fit; gap: finance-analytics not AI-eng, seniority unverified | jobright DA |
| TRC Companies | Engineering/environmental consultancy; large | Data Analyst – Entry Level | https://jobright.ai/jobs/info/6a3a9f5f06a4fd4b1fabe0bd | Jun 23 | Unclear — **verify** (consultancy may do some govt work) | **Explicit "Entry Level" Data Analyst** in **Houston, TX**; SQL/BI fit; gap: consultancy domain, confirm no govt/clearance scope | jobright DA |
| University of Notre Dame | Private university; large | Data Science Associate | https://jobs.smartrecruiters.com/UniversityOfNotreDame/3743990013754636-data-science-associate?oga=true | "0d" (≈Jun 24) | Silent, university — likely OK (universities often OPT-friendly) | Entry "DS Associate"; broad analytics/ML fit; gap: academic-support data work vs product AI | speedyapply NEW_GRAD |

### Tier 3 — Long shots / needs verification / seniority or domain risk

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Carnegie Mellon University | Private university research; large | Associate Machine Learning Engineer – Secure AI Lab | https://cmu.wd5.myworkdayjobs.com/en-US/cmu/job/Pittsburgh-PA/Associate-Machine-Learning-Engineer---Secure-AI-Lab_2024609 | 15d (≈Jun 9) | Unclear — **verify** | Good entry "Associate MLE" title, BUT **"Secure AI Lab"** + CMU's defense/SEI ties → possible clearance/US-person; confirm this is the open commercial campus role, not SEI/FFRDC | speedyapply NEW_GRAD |
| Hunt Oil Company | Private oil & gas exploration/production; mid-large | AI Engineer | https://fa-eqcd-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/839 | "14m" first-seen (recency-unverified) | Silent, larger company — **verify** | **Dallas, TX = candidate-local** + AI-Engineer title (appealing), BUT **seniority unverified** (likely not entry at a small AI team) + recency is a scraper stamp | zapplyjobs DS |
| F5 | Networking / app-security; large public | AI Engineer | https://ffive.wd5.myworkdayjobs.com/f5jobs/job/Seattle/AI-Engineer_RP1037922 | "11m" first-seen (recency-unverified) | Silent, larger company — **verify** | AI-Engineer title fit but **seniority almost certainly mid+** (no entry marker) + recency is a scraper stamp | zapplyjobs DS |
| Bank of America | Global bank; large public | Associate – Quant | https://ghr.wd1.myworkdayjobs.com/en-US/us-emplsv/job/New-York/Associate---Quant_26020172-1 | 13d (≈Jun 11) | Silent, larger company — **verify** | Quant "Associate" (distinct from the logged Client Quant Analyst I); fit for quant-analyst target; gap: could be markets/trading-floor — JD 403 so unconfirmed | speedyapply NEW_GRAD |
| Disney | Media/streaming; large public (non-FAANG) | Data Engineer II | https://disney.wd5.myworkdayjobs.com/disneycareer/job/New-York-NY-USA/Data-Engineer-II_10154071 | 2d (≈Jun 22) | Silent, larger company — **verify** | Data-Eng fit, but **"II"** likely wants ~2 yrs; seniority risk | zapplyjobs DS |
| FanDuel | Sports betting / iGaming; large | Data Scientist | https://jobright.ai/jobs/info/6a395e80f6b55d12c7927740 | Jun 22 | Silent, larger company — **verify**; regulated-gaming **state license** step possible | DS fit, but seniority unverified + gaming-license background step (licensure, not citizenship) | jobright DA |
| AQR Capital | Quant hedge fund / systematic asset mgmt; large | Quantitative Research Associate | https://careers.aqr.com/jobs?gh_jid=8023897 | "0d" (≈Jun 24) | Silent, larger company — **verify** | On-target quant title BUT AQR is a **systematic-trading shop** (borderline "trading-floor") with a very high research/PhD bar; long shot for this profile | speedyapply NEW_GRAD |

### Recency unverified (in-window per scraper "first-seen" stamp, but no calendar date confirmable; JD 403)
_zapplyjobs minute/hour "first-seen" stamps are NOT post dates — listed separately per the honesty rule. Several already appear in tiers above with the caveat; the ones below are lower-priority or seniority-unclear and parked here._
| Company | Role | Direct link | Note |
|---|---|---|---|
| Esri | Technical Consultant – Enterprise Data | https://www.esri.com/careers/5171874007?gh_jid=5171874007 (Vienna VA; also St Louis 5171873007, Redlands 5171882007) | GIS/enterprise-data consultant; dbt/SQL-adjacent; "23h" first-seen, seniority unverified |
| Uncountable | Scientific Data Engineer (Remote US) | https://jobs.ashbyhq.com/uncountable/48cbdfbc-c377-49bd-b39b-4c2d77357135/application | R&D-data SaaS startup; data-eng fit; "14m" first-seen, seniority unverified |
| Zoetis | Data Engineer | https://zoetis.wd5.myworkdayjobs.com/zoetis/job/Parsippany/Data-Engineer_JR00020850 | Animal-health; data-eng fit; "2d" but JD 403, seniority unverified |
| Procter & Gamble | Data Scientist | https://jobright.ai/jobs/info/68cc1b0b128dc347fd91f322 | Large CPG; DS fit; Jun 19 jobright date but seniority unverified |
| DraftKings | Customer Experience AI Associate | https://draftkings.wd1.myworkdayjobs.com/en-US/employee_referral_portal/job/Boston-MA/Customer-Experience-AI-Associate_JR14486 | Applied-AI "Associate"; **NOTE link is the employee_referral_portal** (may require referral) — find the external-portal URL before applying; "0d" |

### Community / informal leads (HN "Who is hiring? (June 2026)", thread id 48357725)
_Direct fetch 403 on all 4 paths (Algolia API, hnhiring.com, hnhiring remote view, nchelluri mirror) — SAME blocker as every prior run. Surfaced only via `WebSearch` over `hnhiring.com`; **no per-post direct links obtainable**, so logged honestly as unlinked/unverified — do NOT treat as confirmed without finding the original comment._
- **Cora AI** — "Founding Full Stack / **Applied AI Engineer**," Remote (US only, LA/SF pref), ~$190–250k + early equity. Stack = **voice agents, multi-agent orchestration, RAG pipelines, evals** = near-perfect match to the candidate's RAG/LangGraph flagship. **But "Founding" + comp band ⇒ senior-leaning** and "shipped LLMs in production" expected → likely above a new-grad rung. No direct link captured. Informal/long-shot.
- **EggAI** — AI Engineer / Tech Lead, remote **EU / Switzerland / Norway** — **EXCLUDED** (F-1 OPT is US-only; out of geography).
- **L2 Labs** — "Founding Senior SWE," applied-AI lab for data integration — **EXCLUDED** (senior).
- **Quin** — "Founding Engineer (CTO for the right person)," agentic personal-finance, remote US-pref — **EXCLUDED** (founding/exec seniority).
- **Deep Core Technology** — Founding Engineer, **Canada** (CAD comp) — **EXCLUDED** (geography + seniority).

### Excluded (logged so future runs don't re-surface)
- **FAANG-tier (referral track):** Amazon/AWS (Data Engineer I AFT BI, Data Engineer II IAM & Abuse, Data Engineer PV Prime Video, Data Scientist I SCOT-Inbound, Programmer/Analyst Relay, Data Analyst IAG1), Microsoft (Data Engineer II Getting-Customers, Data Engineer II ×1), TikTok/ByteDance (many ML/Applied-Scientist + Data Engineer/Scientist rows), Disney is non-FAANG (kept in Tier 3).
- **Defense / federal / clearance (US-person near-certain):** General Atomics Aeronautical (Data Scientist I, Charlottesville), CACI (Systems Data Eng Integrator + Data Scientist w/ "Clearance Sponsorship"), Booz Allen Hamilton (Data Scientist ×many Fort Meade/Annapolis Jct/Springfield/DC/Stafford/Atlanta; Data Engineer Arlington/McLean/Fayetteville; AI&ML Engineer Chantilly/McLean/Dayton), GDIT (Data Engineer Falls Church; Data Scientist-Junior Jacksonville NC; Norwegian Analyst Tampa/MacDill), KBR (Data Engineer DC-Metro), Guidehouse (Data Engineer Arlington), Command Holdings (Data Analyst "Cleared" El Paso), SAIC (TSA On-Call Data Collector), ECS (Junior Imagery Analyst Fairfax), Accenture Federal (Data Visualization Specialist Suitland), Global Engineering & Technology (Declassification Analyst Entry, College Park/Hyattsville), August Schell (Splunk Eng "Secret"), JP Morgan ML CoE (kept off — large bank, but listed as referral-adjacent), Morgan Stanley AI/ML Eng (PT-JR, senior).
- **Non-US geography (F-1 OPT is US-only):** RBC, Manulife (GRO Toronto/Montreal), Bending Spoons (UK ×3), TMX Group (Toronto), Dalhousie Univ (Halifax), University Health Network (Toronto), WorkSafeBC (Richmond BC), PepsiCo Canada IT co-op, GXO (UK), GCHQ (UK), Aspire Defence (UK), Sureserve (UK), Government of Alberta, Starcom/Kekst/Publicis "Coordinator Applied DS&ML" (Toronto), Exiger (Toronto/Vancouver), CROSSMARK (QC), Explorer Research (Ontario), St. Boniface/WRHA/CancerCare Manitoba (Statistical Programmer, Winnipeg), The Harris Poll (London).
- **Intern / co-op / part-time student (candidate grads May 2026; student programs are weak-fit):** Tesla (AI/Applied-AI/Data-Eng/ML-Platform interns), JM Family (Business Data Eng Intern), Campbell Soup (DE DA&AI / Operational-Support / Agentic-AI-MLOps Co-ops, Camden), Nokia (Data Science Co-op), John Deere (Part-Time Student DS&A ×2), Marmon (DE Intern/Co-op), Sunwater Capital (Fall DE Intern), PlusAI (SWE Intern Data-Infra), Blackstone ("2024" Data Engineer Analyst — stale year tag), Boehringer Ingelheim (Fall Co-Op Clinical DS), Morrison Foerster (Scientific Analyst Intern), Cornerstone Research (Winter Analyst, Dartmouth-only).
- **Senior / staff / lead / PhD-required / pure research:** Salesforce (Data Engineer SMTS/LMTS ×2 — senior), HNTB (Data Engineer III), Comcast (Data Engineer 2 Freewheel), Citadel & Citadel Securities (Quant Researcher / ML Researcher — PhD), NVIDIA (Research Scientist Efficient DL; GenAI-for-Physical-AI PhD; Deep-Learning Computer Architect — systems/HW), Figma (DS Core Data — PhD 2026), D.E. Shaw (AI Strategy & Ops Associate; "ViduZZZi/AgneZZZ" test posts — junk rows), AQR Quant Research Assoc (kept in Tier 3 as long-shot).
- **Wet-lab / clinical / non-data research (not applied-AI/data-eng):** Carta Healthcare (TVT/LAAO, STS, VQI Clinical Data Abstractors), Fred Hutch (Clinical Research Coord, Post-Doc Biostat, Graduate RA, Bioinformatics Analyst I/II), Mayo Clinic (Clinical Data Associate ×several), GeneDx (Assistant Clinical Analyst I), Charles River Labs (Research Analyst I), Weill Cornell / Yale / Tufts / MelroseWakefield / Beth Israel Lahey / Drexel / USC / U Rochester / Dana-Farber / Sarah Cannon / CAMH (Research Assistant/Coordinator/Data Specialist roles), numerous jobright "Research Analyst I / Research Associate / Statistical Programmer / GIS Steward / Sports Data Collector (Genius Sports ×30+) / Field Data Collector / Declassification Analyst" rows.
- **Already logged in prior runs** (appear again; not repeated): Jerry Assoc DS (new-city links noted above), Astera Labs ML NCG, CrowdStrike Engineer I Agentic AI, Capital One Applied Researcher I, NewsBreak Applied AI Eng, Elevance Gen AI Eng, Fortinet Applied AI New Grad, Tanium Corporate AI Eng, Defense Unicorns FDE DE-Space, Caterpillar (Cat-Digital Irving), CVS DE Irving, Franklin Templeton Jr Quant, BlackRock Quant Modeler, BofA Client Quant Analyst I, KeyBank Quant Analytics Assoc, Westinghouse DS NGLP, Quantifind Assoc DS, SyntheticFi Founding DA, DraftKings Analyst I Casino, Fiserv ML SWE, DoorDash ML-Infra, ICF DE, Cape DE, Snowflake AI Research Sci, NVIDIA LLM Training NCG, Quadric DS, Warner Bros ML Eng I.

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Forward Deployed Engineer – Data Engineering / Finance AI" (Snowflake, COMMERCIAL)** — confirms FDE roles exist at a major non-defense data-cloud co (prior FDE sightings were all defense). Add "Forward Deployed Engineer" as a first-class commercial search term, not just defense.
- **"Deployment Associate – AI Solutions" (Brellium)** — entry-level Forward-Deployed/AI-Solutions title at a startup; high-signal for the candidate's FDE/Solutions target.
- **"Associate AI Financial Planning Analyst" (SoFi) / "Customer Experience AI Associate" (DraftKings)** — applied-AI "Associate analyst" titles in consumer fintech/gaming; entry rungs that hide the AI work behind an "Analyst/Associate" label.
- **"Quantitative Research Analyst – Client Solutions" (PIMCO) / "Quantitative Research Associate" (Capital Group, AQR)** — reinforce the **Quantitative Data Analyst (non-trading-floor)** target at asset managers (client-solutions/portfolio-construction, not a trading desk).
- **"Data Engineer I (Entry Level)" (Cox) / "Associate – Data Engineering" (BlackRock) / "Associate Data Engineer" (CVS)** — explicit entry data-eng rungs; keep alongside the already-tracked "Associate Data Scientist."
- **"AI/ML Systems Engineer – New College Graduate" (GlobalFoundries, Richardson TX)** — local DFW new-grad AI/ML title at a semiconductor foundry; note the DFW-local cluster this run: GlobalFoundries (Richardson), GM Financial + Caterpillar Cat-Digital (Irving), Hunt Oil + Jerry Assoc DS (Dallas), Qlarant (Dallas).

### TODO for next (daily) run
- **speedyapply NEW_GRAD_USA fetch truncated** after ~60 rows this run (the long Data/Analytics/ML tail didn't render) — next time fetch in ranged chunks or target the section anchors so the full list loads.
- **jobright AI/ML-New-Grad tracker `master/README.md` 404'd** — find its current repo/branch name (it likely renamed); without it, AI/ML-engineer depth leans entirely on zapplyjobs + the partial speedyapply.
- **Community boards:** unchanged blocker — HN thread `48357725` (still June) + Algolia API + hnhiring + nchelluri mirror ALL 403 direct fetch; only `WebSearch`-over-hnhiring returns text, and **without per-post links**. Still the #1 unsolved community gap. Watch for the **July 2026** "Who is hiring" thread to open (~Jul 1).
- **JD/visa verification** remains the #1 structural blocker: every ATS host (workday/greenhouse/ashby/oracle/smartrecruiters) 403s → all visa buckets inferred, all "seniority unverified" flags stand.

---

## Run: 2026-06-25 17:30 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-06-25 with a
wider budget. Recency window = **last 30 days (~May 26 – Jun 25)** instead of the
normal 24h, to refresh the baseline. Future daily runs should keep using 24h and
treat everything below as already-seen. Read `leads_log.md` in full first and
de-duped against ALL five prior runs (06-20 12:00, 06-20 05:21 backfill,
06-20 18:30, 06-20 18:48 backfill, 06-24 17:09 backfill).

**Coverage & honesty notes (read before trusting anything below):**
- **METHOD CHANGE that worked this run:** instead of `WebFetch` (which runs a
  small model that truncated the trackers after ~60 rows on every prior run), I
  **`curl`-ed the raw markdown files directly** (raw.githubusercontent.com is NOT
  blocked) and parsed them locally with Python. This let me read sources **in
  full** for the first time, including the SimplifyJobs DS/AI/ML section that
  truncated on all 5 prior runs. **Recommend all future runs use curl+local-parse,
  not WebFetch, for the trackers.**
- **Fully covered (curl'd raw + parsed locally):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` — read in full (246
    rows; FAANG+/Quant/Other sections all parsed; 125 rows ≤30d). No truncation
    this run.
  - `zapplyjobs/New-Grad-Data-Science-Positions` → `README.md` — read in full
    (339 apply-rows across Data Scientist/AI-Eng/ML-Eng/Data-Eng/Data-Analyst/FDE).
  - `jobright-ai/2026-Engineering-New-Grad` → `README.md` — read in full (6,106
    rows; this is where AI/ML-Engineer new-grad rows live — the old
    `2026-AI-Machine-Learning-New-Grad` repo that 404'd last run **does not exist**;
    AI/ML roles are under the Engineering repo). Calendar-dated.
  - `jobright-ai/2026-Data-Analysis-New-Grad` → `README.md` — read in full, BUT
    the tracker still **caps visible rows at "last 7 days" (Jun 17–25 only)** per
    its stated capacity constraint, so 30-day depth unavailable (same as 06-24).
  - `jobright-ai/2026-Business-Analyst-New-Grad` — read; **0 data/analytics-eng
    rows** (only process/requirements BA) → nothing logged from it.
  - `SimplifyJobs/New-Grad-Positions` (`dev` branch) — **DS/AI/ML section read IN
    FULL for the first time** (lines 10224–12389). Finding: Simplify's list is
    mostly **stale** — almost all DS/AI/ML rows are aged 1mo–7mo (outside window);
    only 3 in-window net-new rows (BCBST, blend360, Murj — see Recency-unverified).
    So Simplify adds little for a 30-day window; useful mainly as a backstop.
- **NOT covered / blocked this run (be explicit) — UNCHANGED structural blockers:**
  - **Individual JD verification — ALL still blocked.** Tested this run:
    `curl` to greenhouse + jobright.ai both returned **000 (CONNECT denied by
    egress policy)**; `WebFetch` to jobright.ai returned **403**. So I **could not
    read a single JD body** — EVERY visa bucket below is inferred from company type
    + role, NOT JD text. Every "verify" must be opened manually. Seniority for any
    role NOT explicitly labeled new-grad/junior/associate/"I"/entry/NCG is
    **unverified** and flagged inline.
  - **Community boards — HN still unreadable by direct fetch.** HN "Who is hiring?
    (June 2026)" is the SAME thread id **`48357725`** (June thread still current;
    July's not up yet — watch ~Jul 1). `curl` to `hn.algolia.com/api/v1/items/48357725`
    = **000**. Only a `WebSearch` *over* HN/hnhiring returned partial text with
    **no per-post direct links** → HN leads logged below as informal/unlinked.
    Reddit/Discord/Slack not machine-readable (hard-blocked prior runs).
  - LinkedIn / Indeed / Glassdoor / Wellfound / startup.jobs: only aggregator
    landing pages, no per-posting dates or stable direct links — nothing logged.
    No founder/recruiter post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows carry calendar dates (Jun 17–25 used directly).
  speedyapply rows carry an "age" field ("0d".."30d") read against the Jun 25
  refresh — reliable to the day. zapplyjobs ages in minutes/hours ("10m","14m","1h",
  "19h") are scraper **first-seen** stamps, NOT guaranteed post dates → those rows
  are flagged **recency-unverified** inline and the sub-day ones are treated as
  "≈within window, exact date unconfirmed."
- **Useful new signal:** zapplyjobs now carries a **Visa column** — `🏛 H-1B Co.`
  (company is a known H-1B sponsor → generally OPT-friendly) / `✅ Sponsor` /
  blank (unknown). Noted per-row below where present. This is a *company-level*
  sponsorship signal, NOT a per-JD guarantee — still verify.
- **De-duped out as already logged** (appear again in trackers but NOT repeated
  below): GlobalFoundries AI/ML Systems NCG (Richardson), Ramp Applied AI Eng,
  Snowflake FDE, Brellium Deployment Assoc, SoFi, GM Financial, Cox DE I (Atlanta),
  BlackRock (Quant Modeler QMR/Securitized/Aladdin + Assoc Data Eng), CVS, Caterpillar,
  Home Depot Assoc DS, KeyBank Quant Analytics Assoc, Franklin Templeton Jr Quant,
  Bank of America (Client Quant Analyst I / Assoc-Quant), Hitachi DS I/II, USAA DS I,
  Marvell AI Solutions Analyst, TreeHouse Assoc Product DS, A-TEK Federal AI Solutions,
  Excellus/Univera AI Eng I/II, Node Jr AI/ML, PNC Assoc DS, Unity ML NewGrad,
  Upgrade Jr B&D Analyst, PTC Jr DA/Analytics Eng, Capital Group Quant Research Assoc,
  Carnegie Mellon Assoc MLE (Secure AI Lab), TRC Data Analyst Entry (Houston),
  Westinghouse DS NGLP, AQR Quant Research Assoc, Jerry Assoc DS (NY/Remote new-loc
  links only), Qlarant/GumGum/PIMCO/SyntheticFi, Esri Technical Consultant (Esri
  **Data Scientist I** is NEW and logged below).
- **Excluded as out-of-scope** (logged so future runs don't re-surface):
  - **FAANG-tier (referral track):** Amazon/AWS (Data Engineer I/II, Applied/Quantum
    Applied Scientist, Annapurna Labs), Microsoft, Adobe University-Grad ML (kept in
    Tier 3 — Adobe is non-FAANG, in scope), TikTok/ByteDance (many), Meta, Apple, Google.
  - **Defense / federal / clearance (US-person near-certain):** Booz Allen (AI/ML Eng
    Arlington/Chantilly/Hampton, DS Junior Springfield), GDIT (DS-Junior Jacksonville),
    Guidehouse (DS/DA/DE DC/Houston/McLean/Arlington), General Atomics (DS I
    Charlottesville), Radiance (DS Dahlgren, Jr DA), Everwatch (AI/ML Jr Annapolis Jct),
    Lentech (Jr DS Fort Meade), Peraton (GenAI Eng Intern), AMERICAN SYSTEMS (DE Jr
    Quantico), SMX (DE Jr TS/SCI Fort Belvoir), Columbia Technology Partners (SIGDEV
    Annapolis Jct), ITA International (Jr DA), CATHEXIS (Assoc AI/ML — govt consultancy,
    verify), LMI/MetroStar (govt). Simple Technology Solutions kept in Tier 3 (verify
    federal scope).
  - **Non-US geography (F-1 OPT is US-only):** SOCAN + RBC + WPP Media + PepsiCo +
    Open Farm (Canada), Bending Spoons + Howden + Ekimetrics + Alpha FMC + Goodnotes +
    Sonos + Unison + WPP (UK), TrendAI (Ottawa), Baker Hughes (India), HP AI Lab (Spain).
  - **Wet-lab / clinical / pure-research:** Revolution Medicines (Quant Systems
    Pharmacologist), Thermo Fisher (Scientist II/III Bioprocess), Elanco (Research
    Scientist), Carle Health (Research Data Fellow), Joslin Diabetes (DA Vascular Cell
    Bio), Brookhaven (Postdoc ML X-Ray), MatX (ML Researcher 2025-dated).
  - **Trading-floor quant / PhD-required (profile wants non-trading-floor only):**
    Citadel Securities (Quant Researcher PhD), Hudson River Trading (Jr Treasury/Latency
    Quant), AllianceBernstein/Stevens Capital/Vanguard Quant-MBS (Quant Researcher),
    Old Mission/Galaxy/Morgan Stanley (Quant Trader/Desk Strategist), MFS Quant Research
    Assoc, Trexquant.
  - **Senior / II+ / intern / co-op / part-time:** PwC AI Eng "Experienced Associate",
    Snap (Level 4/5), Adobe Applied Scientist, Qualtrics Applied Scientist II, Spotify
    DS, Arrive Logistics DS II, Travelers DE II, Rocket Companies DA II, Anthropic
    Manager Applied AI, Nelnet/Tesla/d-Matrix/Campbell Soup/IDEXX/JM Family/Nuro
    (interns/co-ops), Aptura (part-time AI residency).

### Tier 1 — Hot & strong fit
_Entry/new-grad-labeled or exact-target-title, recent (≤5d where calendar-dated),
non-defense, non-FAANG. Visa buckets inferred (JDs all 403/000); seniority noted._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| UST HealthProof | Healthcare-admin/claims platform (UST subsidiary); mid-large | Associate Data Engineer (Early Career Talent) | https://jobright.ai/jobs/info/6a3a1470214ae004c7a214f7 (Frisco TX) · https://jobright.ai/jobs/info/6a394f81649fdf1629300301 (Bellevue WA) | Jun 22 (3d, jobright cal.) | Silent, mid-large — verify | **Frisco, TX = DFW-LOCAL** + explicit "Associate / Early Career" Data Engineer = clean dbt/Airflow/SQL entry fit; gap: healthcare-claims domain | jobright ENG |
| WelbeHealth | Value-based senior care (PACE) provider; growth-stage (~1k) | AI Engineer I | https://job-boards.greenhouse.io/welbehealth/jobs/8599687002 (jobright: https://jobright.ai/jobs/info/6a3c6637122f340d29cedd06) | Jun 24 (1d jobright / 0d speedy) | Silent, growth-stage — likely OK | **Explicit "AI Engineer I" entry rung** — exact target title at the lowest level; LA; gap: healthcare-ops domain, JD/visa unread | jobright ENG + speedy |
| SentiLink | Fraud/identity-verification fintech; growth-stage startup | Data Scientist, New Grad | https://jobs.ashbyhq.com/sentilink/3cb2885e-7a58-4a14-94d5-b7b851053408/application (jobright: https://jobright.ai/jobs/info/69e8bc1f7820c036924e28f5) | Jun 24 (1d) | Silent, growth startup — likely OK | **Explicit "New Grad"** DS at a startup (low visa risk); fraud/anomaly-detection ML maps to the candidate's anomaly-detection work; Chicago/remote | jobright ENG + Simplify |
| Oscar Health | Health-insurance tech ("Hyperion" platform); large public | Analytics Engineer I | http://www.hioscar.com/careers/7872595?gh_jid=7872595 (jobright: https://jobright.ai/jobs/info/6a07085324dcb03739f1f0d0) | Jun 20 (5d) | Silent, larger company — **verify** | **"Analytics Engineer I" = exact target title + explicit "I" entry**; dbt/SQL fit; NYC; gap: large-co immigration policy unread | jobright ENG + Simplify |
| OneStream Software | Corporate-performance-management (EPM) SaaS; large private | Associate AI Engineer | https://jobright.ai/jobs/info/6a39bba0649fdf1629302ad2 | Jun 23 (2d) | Silent, larger company — **verify** | **Explicit "Associate AI Engineer"** entry rung at a finance-software co; applied-AI fit; Birmingham MI; gap: policy unread | jobright ENG |

### Tier 2 — Worth a look (good fit; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Capgemini | IT/consulting services; large public | Junior Power BI Developer | https://jobright.ai/jobs/info/6a3a47281232144fb156e44a | Jun 24 (1d) | Silent, larger company — **verify** (consultancy; some govt work) | **Dallas, TX = LOCAL** + **"BI Developer" = exact target title** + "Junior"; SQL/BI fit; gap: consultancy may staff govt accounts | jobright DA |
| SCP Health | Clinical/hospital-medicine management; mid-large | Business Data Analyst I | https://jobright.ai/jobs/info/6a3cb118d261407de97fe594 | Jun 24 (1d) | Silent, mid-large — verify | **Dallas, TX = LOCAL** + entry "Data Analyst I"; SQL/BI fit; gap: healthcare-ops analytics vs AI-eng | jobright DA |
| Paramount Global | Media/streaming; large public (non-FAANG) | Machine Learning Engineer, Entry | https://careers.paramount.com/job/New-York-Machine-Learning-Engineer,-Entry-NY-10036/1389620800/?ats=successfactors | "14m" first-seen (≈within window, exact date unconfirmed) | Silent, larger company — **verify** | **Explicit "Entry" ML Engineer** at a major media co; applied-ML fit; Burbank/NY; gap: large-co policy, recency is a scraper stamp | zapplyjobs |
| LabCorp | Clinical-lab diagnostics; large public | Associate Data Scientist | https://labcorp.wd1.myworkdayjobs.com/external/job/USA---NC---Durham---10-Moore-Drive/Associate-Data-Scientist_2612605 | "12m" first-seen (recency-unverified) | Silent, larger company — **verify** | Entry "Associate" DS (data role, not wet-lab); Durham NC; analytics/ML fit; gap: large-co policy + recency stamp | zapplyjobs |
| UL Solutions | Safety-science testing/certification; large public | Associate Data Scientist · Associate Business Data Analyst | https://jobright.ai/jobs/info/6a362e85ce501060b5cf669c (DS, Northbrook IL) · https://jobright.ai/jobs/info/6a365faa649fdf16292fb61e (BDA, Raleigh NC) | Jun 25 (0d) / Jun 19 (6d) | Silent, larger company — **verify** | Two explicit "Associate" entry rows (DS + Business DA); analytics fit; gap: large-co policy | jobright ENG + DA |
| New York Life | Life insurance; large mutual | Associate - Data Scientist | https://jobright.ai/jobs/info/6a0851f1a203b1052e443bd8 | Jun 20 (5d) | Silent, larger company — **verify** | Entry "Associate" DS at an insurer; analytics/ML fit; NYC; gap: policy unread | jobright ENG |
| CBTS | IT services/managed-tech (Cincinnati Bell sub); mid-large | Data Engineer I (W2 only, no third-party) | https://jobright.ai/jobs/info/6a2c15a3a1d15e3c552f9f43 | Jun 24 (1d) | Silent, mid-large — verify (W2-only note suggests no-C2C, OPT generally fine) | Explicit "Data Engineer I" entry; dbt/SQL fit; Cincinnati OH; gap: IT-services domain | jobright ENG |
| Innodata Inc. | Data-engineering / data-for-AI (LLM data, annotation); small-mid public | Applied AI Associate · Generative AI Associate | https://jobright.ai/jobs/info/6a291bb31dbd8437bebcefae (Applied AI, Remote-RI) · https://jobright.ai/jobs/info/6a3201265958816970017e14 (GenAI, Remote-NH) | Jun 24 (1d) | Silent, small-mid — likely OK | **Remote** + entry "Associate" applied/gen-AI at a data-for-LLM company = strong stack fit (RAG/LLM data); gap: annotation-ops vs pure build (Turkish-speaking GenAI variant excluded — language req) | jobright ENG |
| XiFin, Inc. | Healthcare revenue-cycle / lab-billing SaaS; mid-size | Associate Machine Learning Engineer | https://jobright.ai/jobs/info/6a37bfdace501060b5cf8cdf | Jun 21 (4d) | Silent, mid-size — verify | Explicit "Associate ML Engineer" entry; San Diego; applied-ML fit; gap: healthcare-billing domain | jobright ENG |
| Wonderschool | Childcare-marketplace / ops SaaS; growth-stage startup | Early Career Software Engineer – Applied AI | https://jobright.ai/jobs/info/6a369d4329c90c607e4e549a | Jun 20 (5d) | Silent, growth startup — likely OK | **"Early Career" + "Applied AI"** at a startup (low visa risk); SF; ship-end-to-end fit; gap: SWE-leaning, onsite-likely | jobright ENG |
| CyberProof (UST) | Managed cybersecurity services; mid-large | Associate Data Engineer (Early Career Talent) | https://jobright.ai/jobs/info/6a394f01f6b55d12c79272e2 | Jun 22 (3d) | Silent, mid-large — verify | Explicit "Associate / Early Career" DE; Seattle/Bellevue; dbt/SQL fit; gap: security-services domain | jobright ENG |
| Allstate | Insurance; large public | Applied Machine Learning Engineer (All Levels) | https://allstate.wd5.myworkdayjobs.com/allstate_careers/job/USA---IL-Remote/Applied-Machine-Learning-Engineer--All-Levels-_R27180-1 | "28m" first-seen (recency-unverified) | Silent, larger company — **verify** | "**All Levels**" explicitly includes entry; **IL-Remote**; applied-ML fit; gap: large-co policy + recency stamp | zapplyjobs |
| DHL Supply Chain | Logistics/supply-chain; large | Business Data Analyst I | https://jobright.ai/jobs/info/6a3ce4668bfad862bc99b682 | Jun 25 (0d) | Silent, larger company — **verify** | Entry "Data Analyst I"; supply-chain analytics; Mechanicsburg PA; SQL/BI fit | jobright DA |
| Bread Financial | Consumer-credit fintech; large public | Data Scientist | https://alliancedata.wd5.myworkdayjobs.com/breadfinancial_us/job/Columbus-OH/Data-Scientist_R1012772 | "2d" first-seen (≈within window) | Silent, larger company — **verify** | DS at a fintech; analytics/ML fit; Columbus OH; gap: **seniority unverified** (no entry marker) | zapplyjobs |
| Coca-Cola | Beverages; large public | Data Analyst (Data Solutions) | https://coke.wd1.myworkdayjobs.com/coca-cola-careers/job/US---GA---Atlanta/Data-Analyst--Data-Solutions-_R-142380 | "10m" first-seen (recency-unverified) | Silent, larger company — **verify** | Data-Analyst target title; Atlanta; SQL/BI fit; gap: seniority unverified, recency stamp | zapplyjobs |
| Brown & Brown Insurance | Insurance brokerage; large public | Data Engineer (Remote, USA) | https://bbinsurance.wd1.myworkdayjobs.com/careers/job/Remote---USA/Data-Engineer_R26_0000002275 | "1h" first-seen (recency-unverified) | Silent, larger company — **verify** | **Remote** Data Eng; dbt/SQL fit; gap: seniority unverified, recency stamp | zapplyjobs |
| RELX (LexisNexis) | Data/analytics & risk info; large public | AI Data Analyst | https://relx.wd3.myworkdayjobs.com/relx/job/Alpharetta-GA/AI-Data-Analyst_R113755-1 | "3d" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, verify | Adjacent "AI Data Analyst" title; Alpharetta GA; analytics+AI fit; gap: seniority unverified | zapplyjobs |
| TD Synnex | IT distribution/services; large public | Physical AI Engineer – Simulation & Synthetic | https://synnex.wd5.myworkdayjobs.com/tdsynnexcareers/job/Clearwater-Florida-United-States/Physical-AI-Engineer_R50658 | "25m" first-seen (recency-unverified) | 🏛 H-1B Co. (zapply) → likely OPT-OK, verify | Novel "Physical AI Engineer" title (sim/synthetic-data); applied-AI fit; Clearwater FL; gap: seniority unverified | zapplyjobs |
| Cushman & Wakefield | Commercial real-estate services; large public | Junior Data Scientist | https://cw.wd1.myworkdayjobs.com/en-US/external/job/Chicago-Illinois-USA/Junior-Data-Scientist_R325784 | "1d" (speedy age) | Silent, larger company — **verify** | Explicit "Junior" DS; Chicago; analytics/ML fit; gap: CRE domain, policy | speedy |
| Truist Bank | Regional bank; large public | Data Scientist, Level I / Level II | https://truist.wd1.myworkdayjobs.com/en-US/careers/job/Charlotte-NC/Data-Scientist--Level-I---Level-II-_R0116103-1 | "2d" (speedy age) | Silent, larger company — **verify** | Entry "Level I" rung available; Charlotte NC; analytics/ML fit; gap: bank policy | speedy |
| Careerswift | AI-recruiting/matching platform; small startup | Data Analyst (Junior/Mid) | https://jobs.ashbyhq.com/careerswift.ai/2f78c5da-f74e-4bf2-8b8d-c092c6d4a8d7 | "9d" (speedy age) | Silent, small startup — likely OK | Junior DA at a small AI startup (low visa risk); SF; SQL/BI fit; gap: tiny co, role scope unclear | speedy |

### Tier 3 — Long shots / needs verification / seniority or domain risk

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Adobe | Creative/doc software; large public (non-FAANG, in scope) | 2026 University Graduate – Machine Learning Engineer | https://jobright.ai/jobs/info/6a200346902d19201c7afec9 | Jun 22 (3d) | Silent, larger company — **verify** | In-scope new-grad ML, but very competitive + large-co immigration policy; Seattle | jobright ENG |
| Qualcomm | Semiconductors / wireless; large public | Machine Learning Engineer – College Graduate | https://jobright.ai/jobs/info/6a0fa3f580bf0430c76357ef | Jun 22 (3d) | Silent, larger company — **verify** | New-grad ML, but semis/edge-ML heavier than applied-GenAI; San Diego | jobright ENG |
| Esri | GIS/mapping software; large private | Data Scientist I | https://www.esri.com/careers/5173232007?gh_jid=5173232007 | "0d" (speedy age) | Silent, larger company — **verify** | Entry "DS I" (Esri previously logged only as Tech Consultant); St Louis MO; GIS-data domain | speedy |
| iSoftStone | IT services/consulting & staffing; large | Associate AI/ML Developer | https://jobright.ai/jobs/info/6a2f28a1d3ec94183f4c19be | Jun 24 (1d) | Unclear — **verify** | Entry AI/ML title but staffing/consultancy → confirm it's a direct FTE, not bench/C2C; NY hybrid | jobright ENG |
| EITACIES Inc. | IT consultancy / staffing; small | Junior AI Engineer (Entry-Level, Freshers Welcome) | https://jobright.ai/jobs/info/6a3ab12006a4fd4b1fabe557 | Jun 23 (2d) | Unclear — **verify** | "Freshers welcome" entry AI Eng but staffing-flavored → verify direct-hire/visa; Santa Clara/remote | jobright ENG |
| Digital United | Digital/AI solutions agency; small-mid | AI Solutions Associate | https://jobright.ai/jobs/info/6a05f921320bff2205ea6886 | Jun 22 (3d) | Unclear — **verify** | Entry "AI Solutions Associate" (FDE/Solutions-adjacent) but company opacity → verify; US (remote?) | jobright ENG |
| Ursa Space Systems | Satellite-data / geospatial-intelligence analytics; startup | Jr. AI Engineer | https://jobright.ai/jobs/info/6a3990b01232144fb156c00c | Jun 22 (3d) | Unclear — **verify** | Entry AI Eng at a commercial space-analytics co, BUT geospatial-intel may carry export-control/US-person constraints; Ithaca NY | jobright ENG |
| Brex | Corporate-card/spend fintech; growth unicorn | AI Engineer, Ecosystem · AI Engineer, Product | https://www.brex.com/careers/8606890002?gh_jid=8606890002 (Ecosystem) · https://www.brex.com/careers/8606845002?gh_jid=8606845002 (Product) | "19h" first-seen (recency-unverified) | 🏛 H-1B Co. (zapply) → likely OPT-OK | Exact "AI Engineer" title at a strong fintech, BUT **no entry marker → seniority likely mid+**; SF/Seattle | zapplyjobs |
| WorldQuant | Quant asset manager; large | Junior Quantitative Analyst | https://job-boards.greenhouse.io/worldquant/jobs/4616499006 | "16d" (speedy age) | Silent, larger company — **verify** | "Junior" quant analyst, **Austin TX (≈local)**, BUT WorldQuant is a systematic-trading shop (borderline trading-floor) with a high research bar | speedy |
| Cross River Bank | Banking-as-a-service fintech; mid-large | Associate/AVP – Quantitative Strategies Group | https://www.crossriver.com/greenhouse?gh_jid=7770430003 | "13d" (speedy age) | Silent, mid-large — verify | "Associate" rung quant at a fintech bank (non-trading-floor); Fort Lee NJ; gap: title spans up to AVP (seniority range) | speedy |
| Corgi Insurance | Insurtech startup; early/seed | Quantitative Associate | https://jobs.ashbyhq.com/corgi/2eace392-9380-4a81-837a-3e4e8e3d1f69 | "19d" (speedy age) | Silent, small startup — likely OK | Entry quant at an insurtech startup (low visa risk); Chicago; gap: small co, role scope unclear | speedy |
| RA Capital | Life-sciences investment firm; mid-size | Quantitative Research & Strategy – Healthcare AI Associate | https://job-boards.greenhouse.io/racapitalmanagementllc/jobs/5192268008 | "22d" (speedy age) | Silent, mid-size — verify | "Associate" quant/AI (non-trading-floor research); Boston; gap: heavy bio/healthcare-domain bar | speedy |
| DebtBook | Muni/government-finance fintech SaaS; growth-stage | Associate Quantitative Strategist | https://job-boards.greenhouse.io/debtbook/jobs/4698960005 | "29d" (speedy age) | Silent, growth-stage — likely OK | Entry "Associate" quant at a fintech (non-trading-floor); Charlotte; window edge | speedy |
| MiTek | Building-products / construction-tech; large private | Supply Chain Data Analyst I | https://mii.wd5.myworkdayjobs.com/en-US/mitek/job/StCharles-MO-USA/Supply-Chain-Data-Analyst-I_R06378 | "14d" (speedy age) | Silent, larger company — **verify** | Entry "Data Analyst I"; supply-chain analytics; St Charles MO; SQL/BI fit | speedy |
| Simple Technology Solutions | IT/cloud services; small-mid | AI & Data Engineering Apprentice | https://job-boards.greenhouse.io/simpletechnologysolutions/jobs/6099047004 | "2d" first-seen | Unclear — **verify** | Entry "Apprentice" AI/Data Eng, **Remote**, BUT STS does federal/govt work → confirm this role is commercial, not clearance-gated | zapplyjobs |
| Texas Dept. of Transportation | State government | Data Analyst I, II, or III – TPP Division | https://jobright.ai/jobs/info/6a3ad99edd879c60912b0bec | Jun 23 (2d) | Unclear — **verify** | Entry "DA I", **Austin TX (≈local)**, BUT public-sector roles often need state residency / specific work-auth | jobright DA |
| Yale University | Private university; large | Data Scientist – New Grad Leadership Program | https://jobright.ai/jobs/info/69fd082a5cff890b03f35650 | Jun 19 (6d) | Silent, university — likely OK | New-grad DS program (universities often OPT-friendly), BUT jobright location field shows "Cranberry Township" (Westinghouse's HQ) → **possible data error / mislisted employer**; verify it's actually Yale | jobright DA |

### Recency-unverified (in-window per tracker but no direct ATS link captured)
_Simplify DS/AI/ML section: these 3 are the only net-new in-window rows; Simplify
only exposed a `simplify.jobs/c/<company>` redirect (no direct ATS URL parsed)._
| Company | Role | Best-available link | Note |
|---|---|---|---|
| BlueCross BlueShield of TN (BCBST) | Associate Data Engineer 1 | https://simplify.jobs/c/6624eec0-5300-4435-a8f4-e88cda773305 (Simplify redirect) | Chattanooga TN; "22d" Simplify age; entry DE fit; **no direct ATS link captured — find before applying** |
| blend360 | Junior Data Scientist | https://simplify.jobs/c/ca86fdf5-6866-42d6-ab98-efbef6cf7861 (Simplify redirect) | Atlanta GA; "22d"; data/AI consultancy; **no direct ATS link captured** |
| Murj | Data Analyst (Entry Level) | https://simplify.jobs/c/Murj (Simplify redirect) | Remote USA; "29d" (window edge); cardiac-device health-tech; **no direct ATS link captured** |

### Community / informal leads (HN "Who is hiring? (June 2026)", thread id 48357725)
_Direct fetch still 403/000 on all paths (Algolia API, hnhiring, nchelluri mirror) —
SAME blocker as every prior run. Surfaced only via `WebSearch` over HN/hnhiring;
**no per-post direct links obtainable**, so logged honestly as unlinked/unverified —
do NOT treat as confirmed without finding the original comment._
- **Riot IQ** — hiring "**AI-native fresh grads**" (software / full-stack / AI roles),
  **US-based remote**, online IQ-testing platform startup. **Strong fresh-grad + AI +
  US-remote fit on paper.** No direct link captured (web search collided with "Riot
  Games" — could not isolate Riot IQ's own posting). Informal/unverified.
- **Runway** — Engineering & Research roles, **remote (global)**; generative-video AI
  company (non-FAANG, in scope). Seniority unclear (likely competitive). No per-post link.
- **EXCLUDED:** EggAI (remote EU/Switzerland/Norway), Memora (founding eng, remote EU) —
  geography/seniority. Riot Games intern roles (interns, not FTE).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Physical AI Engineer" (TD Synnex)** — sim/synthetic-data AI; new high-signal title.
- **"Applied AI Associate" / "Generative AI Associate" (Innodata)** — entry applied/gen-AI
  rungs at a data-for-LLM company; "Associate" hides the AI work behind an analyst-style label.
- **"AI Data Analyst" (RELX)** — analyst title with explicit AI scope.
- **"Early Career Software Engineer – Applied AI" (Wonderschool)** — "Early Career"+"Applied AI"
  combo catches entry applied-AI roles that omit "new grad".
- **"AI Solutions Associate" (Digital United) / "Associate AI/ML Developer" (iSoftStone)** —
  Forward-Deployed/AI-Solutions-adjacent entry titles (screen for staffing/bench).
- **"Analytics Engineer I" (Oscar Health)** — explicit entry rung of the exact target title.
- Confirmed the **"Associate / Early Career Talent" Data Engineer** pattern at UST-family cos
  (UST HealthProof, CyberProof) — good keyword for entry DE.

### TODO for next (daily) run
- **USE curl + local parse, NOT WebFetch, for the GitHub trackers** — this run read every
  tracker (incl. the long Simplify DS/AI/ML table) in full for the first time by curling
  the raw markdown and parsing with Python. WebFetch's small-model truncation (the
  recurring "~60 rows" problem) is avoided entirely this way.
- **jobright AI/ML repo:** there is NO `2026-AI-Machine-Learning-New-Grad` repo (the 404
  last run was real — it doesn't exist). AI/ML-Engineer new-grad rows live in
  `jobright-ai/2026-Engineering-New-Grad` (6,100+ rows) — use that going forward.
- **jobright Data-Analysis** still caps at "last 7 days" — fine for a daily run, but for
  30-day depth find its Airtable/full export.
- **JD/visa verification** unchanged #1 blocker: greenhouse/jobright/workday/ashby all
  403 (WebFetch) or 000 (curl CONNECT denied by egress policy). All visa buckets inferred.
- **Community:** HN thread `48357725` (still June) + Algolia + hnhiring + nchelluri mirror
  all blocked to direct fetch; only WebSearch-over-HN returns text without per-post links.
  Watch for the **July 2026** "Who is hiring" thread (~Jul 1). Riot IQ + Runway are the two
  in-scope informal leads this run — try to recover Riot IQ's direct posting next run.

---

## Run: 2026-06-29 17:10 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-06-29 with a
wider budget. Recency window = **last 30 days (~May 30 – Jun 29)** instead of the
normal 24h, to refresh the baseline. Future daily runs should keep using 24h and
treat everything below as already-seen. Read `leads_log.md` in full first and
de-duped against ALL six prior runs (06-20 12:00, 06-20 05:21 backfill,
06-20 18:30, 06-20 18:48 backfill, 06-24 17:09 backfill, 06-25 17:30 backfill).

**Coverage & honesty notes (read before trusting anything below):**
- **Method (unchanged, works):** `curl`-ed the raw markdown trackers from
  `raw.githubusercontent.com` (NOT blocked) and parsed locally with Python — avoids
  the WebFetch small-model truncation. All four trackers read **in full** this run.
- **Fully covered (curl'd raw + parsed locally):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` — 244 rows parsed
    (FAANG+/Quant/Other all read); ~95 rows ≤30d after filtering.
  - `zapplyjobs/New-Grad-Data-Science-Positions` → `README.md` — 324 apply-rows
    parsed across DS/AI-Eng/ML-Eng/Data-Eng/Data-Analyst/FDE (954 listings claimed).
  - `jobright-ai/2026-Engineering-New-Grad` → `README.md` — read in full (6,432
    data rows; AI/ML-Engineer new-grad rows live here). Calendar-dated **Jun 22–29**.
  - `jobright-ai/2026-Data-Analysis-New-Grad` → `README.md` — read in full, BUT the
    tracker still **caps visible rows at "last 7 days" (Jun 22–29 only)** per its
    capacity constraint, so 30-day depth unavailable (same cap as 06-24 / 06-25).
- **NEW community source this run — partial win:** a `WebSearch` over Y Combinator's
  Work-at-a-Startup board surfaced **real direct `ycombinator.com/companies/.../jobs/`
  URLs** for FDE / Applied-AI roles (logged in the Community section). The **JD bodies
  403** (could not read seniority/visa/post-date), so they're logged as informal/
  unverified — but the links are real, unlike the HN leads of prior runs. Worth mining
  YC WaaS via WebSearch every run.
- **NOT covered / blocked this run (be explicit) — UNCHANGED structural blockers:**
  - **Individual JD verification — ALL still blocked.** Tested this run: `curl` to
    greenhouse + jobright.ai + workday all returned **403 (CONNECT tunnel failed,
    egress policy)**; **WebFetch** to greenhouse + welbehealth + two YC pages also
    **403**. So I **could not read a single JD body** — EVERY visa bucket below is
    inferred from company type + role, NOT JD text. Every "verify" must be opened
    manually. Seniority for any role NOT explicitly labeled
    new-grad/junior/associate/"I"/entry/NCG is **unverified** and flagged inline.
  - **Community boards — HN still unreadable, and the July thread isn't up yet.**
    Today is Jun 29; the **July 2026 "Who is hiring"** thread opens ~Jul 1 (watch for
    it — daily runs should grab it). The **June** thread is still the same id
    **`48357725`**; `curl` to `hn.algolia.com/api/v1/search` = **403/000**, and the
    `nchelluri.github.io/hnjobs/` mirror **403'd via WebFetch**. No per-post HN links
    obtainable → no HN leads logged this run.
  - **SimplifyJobs** — NOT re-pulled this run (budget; prior 06-25 run read its full
    DS/AI/ML section and found it almost entirely stale — only 3 in-window rows for a
    30-day window, all already logged). Skipped knowingly, not silently.
  - Reddit / Discord / Slack — not machine-readable (hard-blocked every prior run).
  - LinkedIn / Indeed / Glassdoor / Wellfound — only aggregator landing pages, no
    per-posting dates or stable direct links — nothing logged. No founder/recruiter
    LinkedIn post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows carry calendar dates (Jun 22–29 used directly).
  speedyapply rows carry an "age" field ("4d".."20d") read against the Jun 29 refresh
  — reliable to the day. zapplyjobs ages in minutes/hours ("17h","28m","14m") are
  scraper **first-seen** stamps, NOT post dates → flagged **recency-unverified** inline.
- **De-duped out as already logged** (appear again in trackers, NOT repeated below):
  Excellus BCBS AI Engineer I/II (JR103556-2), Texas DOT Data Analyst I (06-25 Tier 3),
  General Atomics DS I, GDIT DS-Junior, Jerry / Snowflake FDE / Ramp / GlobalFoundries /
  Brellium / Oscar / WelbeHealth / SentiLink and the rest of the 06-24 & 06-25 tiers.

### Tier 1 — Hot & strong fit
_Entry-labeled or exact-target-title, recent, US-based, non-defense, non-FAANG.
Visa buckets inferred (JDs all 403); seniority noted where unverified._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| AI Fund | Andrew Ng's AI venture studio (builds + staffs AI startups); growth-stage | Applied AI Engineer · AI Engineer | https://jobs.lever.co/AIFund/01654e18-7b7f-4f0d-84b4-9e090fbc73be/apply (Applied AI) · https://jobs.lever.co/AIFund/33bd1d6c-5091-42f8-99c0-6e97292782be/apply (AI Eng) | 2–3d (≈Jun 26–27; zapply first-seen, ≈in-window) | Silent, growth startup — likely OK | **Exact target title "Applied AI Engineer"** at an AI-builder studio; Mountain View; ship-end-to-end profile match; gap: seniority unverified (JD 403) | zapplyjobs |
| Monte Carlo | Data-observability / data-reliability SaaS; growth-stage unicorn | Applied Forward Deployed Engineer (FDE) | https://jobright.ai/jobs/info/6a0b59364d9320363687003c | Jun 24 (5d) | Silent, growth startup — likely OK | **FDE = bullseye target title, COMMERCIAL + Remote-US**; data-platform domain fits the dbt/Airflow/pipeline side; gap: FDE usually wants some customer-facing exp + seniority unverified | jobright ENG |
| Frontier Medicines | Precision-medicine biotech (covalent drug discovery + ML); growth-stage | AI Engineer I | https://apply.workable.com/frontier-medicines/j/5E53E8D60C/ | 5d (≈Jun 24) | Silent, growth-stage — likely OK | **Explicit "AI Engineer I" entry rung** — exact target title at the lowest level; South SF; gap: drug-discovery domain | speedyapply |
| The Hanover Insurance Group | P&C insurance carrier; large public | Associate Data Engineer (REMOTE) | https://jobright.ai/jobs/info/6a3d74d5122f340d29cf0a72 | Jun 25 (4d) | Silent, larger company — **verify** | **Explicit "Associate" + REMOTE** Data Engineer = clean dbt/Airflow/SQL entry fit; gap: insurance domain, large-co policy | jobright ENG |
| SewerAI | Infrastructure-inspection AI (sewer/pipe CV + analytics); startup | Junior Analytics Engineer | https://jobright.ai/jobs/info/6a3f101f4d047136e0938af1 | Jun 26 (3d) | Silent, small startup — likely OK | **Explicit "Junior" + "Analytics Engineer" exact target title** at a startup (low visa risk); dbt/SQL fit; Walnut Creek CA | jobright ENG |
| Gen Digital | Consumer cyber-safety (Norton, Avast, LifeLock); large public | Machine Learning Engineer I | https://jobs.ashbyhq.com/gen-digital/04d8f8b7-135c-4b93-8dbb-f47b9ddb51ea/application | 3d (≈Jun 26; zapply first-seen) | Silent, larger company — **verify** | **Explicit "MLE I" entry rung**; Mountain View; applied-ML fit; gap: large-co policy, recency is a first-seen stamp | zapplyjobs |

### Tier 2 — Worth a look (good fit; caveat = seniority and/or visa unverified, JD 403)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Baseten | ML model-deployment / inference infra; growth-stage startup | Applied AI Inference Engineer | https://jobright.ai/jobs/info/69e7db2658811370cb11ec8f | Jun 23 (6d) | Silent, growth startup — likely OK | **"Applied AI" + inference-infra** at a hot ML-infra startup; strong stack-culture fit; gap: inference-infra heavier than RAG/product, seniority unverified | jobright ENG |
| Royal Bank of Canada (RBC) | Global bank — **US/NYC office**; large public | AI Engineer I | https://rbc.wd3.myworkdayjobs.com/en-US/rbcglobal1/job/New-York-New-York-United-States-of-America/AI-Engineer-I_R-0000178591-1 | 4d (≈Jun 25) | Silent, larger company — **verify** | **Role is New York, NY (US-based) + explicit "AI Engineer I"** entry; gap: large-bank immigration policy | speedyapply |
| Ironclad | AI contract-lifecycle / legal-tech SaaS; growth-stage unicorn | Finance Systems & AI Engineer | https://jobs.ashbyhq.com/ironcladhq/29f8753e-5ff4-4bfd-9e83-b6ee6c2e8293/application | 3d (≈Jun 26; first-seen) | Silent, growth startup — likely OK | AI-Engineer title at a strong AI-native startup; SF; gap: finance-systems niche, **seniority unverified** (no entry marker), recency stamp | zapplyjobs |
| ServiceNow | Enterprise workflow/automation SaaS; large public | Machine Learning Engineer, Agentic Apps | https://jobs.smartrecruiters.com/ServiceNow/744000134357159 | 3d (≈Jun 26; first-seen) | Silent, larger company — **verify** | **"Agentic"** = direct match to the LangGraph/agent flagship; Mountain View; gap: seniority unverified, large-co policy | zapplyjobs |
| JPMorgan Chase | Global bank; large public (non-FAANG, referral-adjacent) | AI/ML Engineering Analyst | https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/210745706 | 4d (≈Jun 25) | Silent, larger company — **verify** | **"Analyst" = entry rung** at a big bank; Jersey City; applied-ML fit; gap: large-bank policy. (NOTE: their "AI Engineer – Software Engineer III" req is **III/senior** — excluded) | zapplyjobs |
| DreamWorks Animation | Film/animation studio (NBCU/Universal); large | Analytics Engineer | https://jobright.ai/jobs/info/6a4289c26c326942b4e83369 | Jun 29 (0d) | Silent, larger company — **verify** | **"Analytics Engineer" exact target title**; NYC; dbt/SQL fit; gap: seniority unverified, media domain | jobright ENG |
| NBCUniversal | Media/streaming conglomerate; large public (non-FAANG) | Analytics Engineer | https://jobright.ai/jobs/info/6a4284f46c326942b4e8323e | Jun 29 (0d) | Silent, larger company — **verify** | Exact target title; NYC; SQL/dbt fit; gap: seniority unverified, large-co policy | jobright ENG |
| Xcel Energy | Electric & gas utility; large public | Associate Data Scientist – Distribution | https://jobright.ai/jobs/info/6a3f0dbe78237a036d5e6679 | Jun 26 (3d) | Silent, larger company — **verify** | **Explicit "Associate" DS**; grid/asset analytics = good applied-analytics/anomaly fit; Twin Cities; gap: utility domain | jobright DA |
| Reynolds Consumer Products | CPG (Reynolds Wrap, Hefty); large public | AI Solutions Analyst | https://jobright.ai/jobs/info/6a085024403fc339507ecdda | Jun 29 (0d) | Silent, larger company — **verify** | **"AI Solutions" (FDE/Solutions-adjacent)** entry-ish title; Lake Forest IL; applied-AI fit; gap: "Analyst" framing, seniority unverified | jobright ENG |
| Motorola Solutions | Public-safety comms / enterprise security; large public | AI Solutions Developer · Machine Learning Engineer | https://jobright.ai/jobs/info/6a3d59e14d047136e09331bb (AI Solutions Dev) · https://motorolasolutions.wd5.myworkdayjobs.com/Careers/job/Los-Angeles-CA/Machine-Learning-Engineer_R64440 (MLE) | Jun 24 (5d) / 4d | Silent, larger company — **verify** (some public-safety/gov-adjacent work — confirm role is commercial) | AI-Solutions / ML titles fit; gap: seniority unverified + Motorola does law-enforcement work (screen for clearance/US-person on specific teams) | jobright ENG + zapply |
| Texas Tech University | Public university; large | Business Intelligence Developer | https://jobright.ai/jobs/info/6a3fe35b3bfa967791ebf957 | Jun 27 (2d) | Silent, university — likely OK (universities often OPT-friendly) | **"BI Developer" exact target title + Texas (≈in-state)**; SQL/BI fit; gap: academic-IT BI vs product analytics | jobright DA |
| Safety National | Workers'-comp / specialty reinsurance; mid-large | BI Data Analyst | https://jobright.ai/jobs/info/69cad8baaa3c2c1995e30b15 | Jun 25 (4d) | Silent, mid-large — verify | BI/Data-Analyst target title; St Louis; SQL/BI fit; gap: insurance domain, seniority unverified | jobright DA |
| Clear Investment Group | Real-estate investment / multifamily; mid-size | AI Associate | https://jobright.ai/jobs/info/6a41f0929dd7f954cafe9790 | Jun 28 (1d) | Silent, mid-size — verify | Entry "AI Associate" (applied-AI/ops); Chicago; broad-ownership fit; gap: small AI footprint, role scope unclear | jobright ENG |
| AIG | Insurance (P&C / life); large public | Business Data Analyst | https://aig.wd1.myworkdayjobs.com/AIG/job/NJ-Jersey-City/Business-Data-Analyst_JR2601725 | 4d (≈Jun 25) | Silent, larger company — **verify** | Business/Data-Analyst target title; Jersey City; SQL/BI fit; gap: seniority unverified, insurance domain | zapplyjobs |
| bet365 | Online sports-betting / iGaming — **US (Denver) office**; large private | Junior Data Scientist | https://jobright.ai/jobs/info/6a4257bf557b3862f15e0dac | Jun 29 (0d) | Silent, larger company — **verify**; regulated-gaming **state license** step possible | **Explicit "Junior" DS**, Denver CO (US); analytics/ML fit; gap: iGaming domain + gaming-license background step (licensure, not citizenship) | jobright DA |
| Solace | Healthcare patient-advocacy marketplace; growth-stage startup | People Operations & AI Associate | https://jobs.ashbyhq.com/solace/10e59c85-4919-46b7-85bc-cb7c59657584 | 17d (≈Jun 12) | Silent, growth startup — likely OK | **Maps to the People Analytics / HR Data target** + AI scope; remote-US; gap: HR-ops-leaning vs pure data-eng | speedyapply |
| The Nature Conservancy | Environmental nonprofit; large | Junior Data Analyst / Developer | https://nature.wd108.myworkdayjobs.com/en-US/externalcareers/job/Arlington-Virginia/Junior-Data-Analyst-Developer_JR103288 | 5d (≈Jun 24) | Silent, nonprofit — likely OK | **Explicit "Junior"** DA/dev; Arlington VA; SQL/BI + light-dev fit; gap: nonprofit-IT domain | speedyapply |
| WebFX | Digital-marketing agency / martech; mid-size | Jr. Business Data Analyst | https://jobright.ai/jobs/info/68974d2373b3a600fe8967eb | Jun 28 (1d) | Silent, mid-size — likely OK | Explicit "Jr." Business Data Analyst; Harrisburg PA; SQL/BI fit; gap: marketing-analytics vs AI-eng | jobright DA |
| Illumina | Genomics sequencing hardware/software; large public | AI Engineer | https://jobright.ai/jobs/info/6a3ee7d5122f340d29cf5271 | Jun 26 (3d) | Silent, larger company — **verify** | AI-Engineer target title; San Diego; applied-AI fit; gap: **seniority unverified** (no entry marker), genomics domain | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority or domain risk

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| xAI | Frontier-LLM lab (Grok); large private (non-FAANG, in scope) | Data Engineer | https://jobright.ai/jobs/info/6a40ff5a16b1493953283c9f | Jun 28 (1d) | Silent, larger company — **verify** | In-scope Data-Eng at a frontier lab, but **very competitive + seniority unverified**; Palo Alto | jobright ENG |
| Scale AI | Data-labeling / AI-data platform; large private | Machine Learning Research Engineer, Agents – Enterprise | https://jobright.ai/jobs/info/69054219122e8474c78d7e70 | Jun 28 (1d) | Silent, larger company — **verify** | "Agents" = on-profile, but **research-eng + high bar + seniority unverified**; SF Bay | jobright ENG |
| Etsy | E-commerce marketplace; large public (non-FAANG) | Data Scientist, Product Analytics | https://etsy.wd5.myworkdayjobs.com/Etsy_Careers/job/Brooklyn-New-York/Data-Scientist--Product-Analytics_JR5568-1 | 4d (≈Jun 25) | Silent, larger company — **verify** | Product-analytics DS fit, but **seniority unverified** (likely mid); Brooklyn | zapplyjobs |
| Centific | AI-data / digital-transformation services; mid-large | Data Scientist | https://centific.wd1.myworkdayjobs.com/Centific_Global/job/Redmond-Washington/Data-Scientist_JR107660-1 | 2d (≈Jun 27; first-seen) | Silent, mid-large — verify | DS fit, but services/staffing-flavored + **seniority unverified**; Redmond WA | zapplyjobs |
| General Motors | Auto OEM; large public | Data Engineer | https://generalmotors.wd5.myworkdayjobs.com/Careers_GM/job/Warren-Michigan-United-States-of-America/Data-Engineer_JR-202612597 | 6d (≈Jun 23) | Silent, larger company — **verify** | Data-Eng fit, but **seniority unverified** + large-co policy; Warren MI | zapplyjobs |
| Johnson & Johnson | Healthcare/pharma/medtech; large public | Digital Engineering Data & AI Engineer | https://jj.wd5.myworkdayjobs.com/jj/job/New-Brunswick-New-Jersey-United-States-of-America/Digital-Engineering-Data---AI-Engineer_R-084235-1 | 3d (≈Jun 26; first-seen) | Silent, larger company — **verify** | Data+AI Eng fit, but **seniority unverified**; New Brunswick NJ | zapplyjobs |
| Quantcast | Ad-tech / audience AI; mid-large | Machine Learning Engineer | https://jobright.ai/jobs/info/6a39b13d6484fb75f2b33376 | Jun 26 (3d) | Silent, larger company — **verify** | ML-Eng fit, but **seniority unverified**; ad-tech domain; SF | jobright ENG |
| Applied Materials | Semiconductor equipment; large public | Machine Learning Engineer (Generative AI) | https://jobright.ai/jobs/info/6a3ab822797099171917b43a | Jun 23 (6d) | Silent, larger company — **verify** | **GenAI** title (appealing), but semis domain + **seniority unverified**; Santa Clara | jobright ENG |
| CoreWeave | GPU/AI cloud provider; large public | Software Engineer, Inference AI/ML | https://jobright.ai/jobs/info/692111b100c9ee50eaecb67c | Jun 25 (4d) | Silent, larger company — **verify** | Inference AI/ML fit, but infra-heavy + **seniority unverified**; Sunnyvale | jobright ENG |
| MeritFirst | AI startup (small); early | AI Engineer | https://jobright.ai/jobs/info/6a38b41a29c90c607e4e7ed7 | Jun 27 (2d) | Silent, small startup — likely OK | AI-Engineer at a small startup (low visa risk), but company opacity + **seniority/scope unclear**; SF | jobright ENG |
| Locus Robotics | Warehouse-fulfillment robotics; growth-stage | Deployment Engineer, North America | https://jobright.ai/jobs/info/6a3d89da8bfad862bc99d963 | Jun 25 (4d) | Silent, growth-stage — likely OK | **Deployment Engineer (FDE-adjacent)** target; US; gap: ops/field-deploy vs build, **seniority unverified** | jobright ENG |
| Tyler Technologies | Public-sector software (govtech) for state/local; large public | Deployment Engineer – ERP | https://jobright.ai/jobs/info/6a31cc82c477a5075f48f543 | Jun 23 (6d) | Unclear — **verify** | Deployment-Engineer (FDE-adjacent) title, but **govtech** customer base → confirm no public-sector background/clearance step; Yarmouth ME | jobright ENG |
| The Talent Co-op | Talent-network / staffing for AI roles | AI Engineering Roles — Backend / Full-Stack / ML / Applied | https://jobright.ai/jobs/info/6a4236ac1afc66714d3cc16d | Jun 29 (0d) | Unclear — **verify** | Umbrella "AI engineering roles" posting via a **talent network** (not a direct employer) → confirm it routes to a real FTE, not a bench/pipeline; SF Bay | jobright ENG |
| Point72 | Multi-strat hedge fund; large | Data Scientist, Proprietary Research | https://jobright.ai/jobs/info/67842232892d69f5bd6249b9 | Jun 25 (4d) | Silent, larger company — **verify** | DS title, but **proprietary-research = trading-floor-adjacent** + very high bar; profile wants non-trading-floor; NYC | jobright DA |
| The Voleon Group | Systematic / ML quant hedge fund; large | Data Scientist | https://jobright.ai/jobs/info/6a2703fa7d827633afff8006 | Jun 29 (0d) | Silent, larger company — **verify** | ML-quant DS (appealing on paper), but **systematic-trading shop with a PhD-heavy bar**; Berkeley | jobright DA |
| Aquatic Capital Management | Quant trading / systematic asset mgmt; growth | Quantitative Researcher, Early Career | https://jobright.ai/jobs/info/69f397c858b23a2329da62ad | Jun 25 (4d) | Silent, larger company — **verify** | "Early Career" quant (appealing rung), but **trading-floor quant + high research bar**; profile prefers non-trading-floor; Chicago | jobright DA |
| Arrowhead Pharmaceuticals | RNAi drug-discovery biotech; large | Scientist, Computational Chemist & MLOps Engineer | https://jobright.ai/jobs/info/6a3c1d54882f121f56a336c0 | Jun 24 (5d) | Silent, larger company — **verify** | **MLOps is a target title**, but bundled with computational-chemistry / wet-lab-adjacent domain bar; Madison WI | jobright ENG |

### Community / informal leads (Y Combinator Work-at-a-Startup — surfaced via WebSearch)
_NEW source this run. These are **real direct YC job-board URLs**, but the **JD bodies
403'd** (could not read seniority, exact post date, or visa language). Logged honestly
as informal/unverified — open each to confirm it's entry-level and US-eligible before
applying. All are seed/early YC startups (visa: silent, small startup → OPT needs no
sponsorship, generally OK; but tiny startups sometimes can't accommodate — verify)._
- **FurtherAI** — Forward Deployed Engineer (AI agents for insurance workflows); search snippet says **open to recent CS grads** — strong FDE fit. https://www.ycombinator.com/companies/furtherai/jobs/2uFhWmi-forward-deployed-engineer
- **Maywood** — Applied AI Engineer (LLMs, code-gen, agents embedded in CI/CD & dev tooling) — near-exact applied-AI match. https://www.ycombinator.com/companies/maywood/jobs/DV7GBKh-applied-ai-engineer
- **Contrario** — Applied AI Engineer (AI-native recruiting marketplace; ML matching/search) — applied-AI fit. https://www.ycombinator.com/companies/contrario/jobs/UXt8I3L-applied-ai-engineer
- **Soff** — AI-Native Forward Deployed Engineer (AI-agent workforce for industrial execution) — FDE fit. https://www.ycombinator.com/companies/soff/jobs/OTA9QxR-ai-native-forward-deployed-engineer
- **Clarion** — Forward Deployed Engineer. https://www.ycombinator.com/companies/clarion/jobs/mVHG3z1-forward-deployed-engineer
- **CollectWise** — Forward Deployed Engineer. https://www.ycombinator.com/companies/collectwise/jobs/tv3ufcc-forward-deployed-engineer
- **Synthio Labs** — Forward Deployed Engineer – Tech. https://www.ycombinator.com/companies/synthio-labs/jobs/L76r1Yr-forward-deployed-engineer-tech
- **EXCLUDED:** Arist & Avallon AI ("**Founding** Forward Deployed Engineer" — founding/senior); **telli** ("Forward Deployed Engineer (AI)" — company is Berlin/Germany-based per "Cherry" pre-seed → F-1 OPT is US-only, geography risk; verify US-eligibility before applying).

### Excluded (logged so future runs don't re-surface)
- **FAANG-tier / FAANG-owned (referral track):** Amazon/AWS, Microsoft, Google, Meta, Apple, **NVIDIA** (LLM Training NCG, Research Scientist Efficient-DL/Physical-AI, AI Chip Design — all NCG but FAANG+), **TikTok/ByteDance** (many ML/Applied-Scientist PhD rows), **PayPal** (MLE Austin), **Roblox** (SWE Data Eng), **Zoox** (MLE Simulation — Amazon-owned).
- **Defense / federal / clearance (US-person near-certain):** Accenture Federal Services (Jr Data Engineer Chantilly; Forward Deployed Data Engineer DC), Lockheed Martin (Systems/Data Engineer Sunnyvale; A/AI ML Engineer Early-Career), General Atomics Aeronautical (Data Scientist I Charlottesville), GDIT (Data Scientist-Junior Jacksonville NC), MANTECH (Agentic AI Developer Remote), Noblis (Data Analyst – Network Security, Atlantic City), SpaceX (Forward Deployed Engineer, Mission Systems – **Starshield** = defense/ITAR), RTX (Agentic AI Engineer Arlington), Aspire Defence (Apprentice DA — UK defense).
- **Non-US geography (F-1 OPT is US-only):** CIBC (Montreal), Connor Clark & Lunn (DS + Quantitative Data Analyst, Vancouver), Lyft (DA Toronto), mthree (Jr DS Canada), Publicis Canada / ANZ / Toronto (DA ×several), ICBC (DE North Vancouver), Zurich Canada (DE Toronto), RTX (DS/ML Researcher Manchester UK), INRIX (Data Solutions Eng, Birmingham UK), Thomson Reuters (Applied Scientist Toronto), Amphenol (Co-Op Markham ON), FluidAI Medical (Co-op Kitchener ON), SIA Innovations (Agentic AI Eng Montréal), University of Toronto (Sessional Lecturer), Dialpad (Analytics Eng Vancouver).
- **Intern / co-op for currently-enrolled students (candidate grads May 2026 — weak timing fit):** SharkNinja (SharkByte Applied AI & Analytics Co-op, Fall 2026), Hill's Pet Nutrition (CS&L DA Co-Op Aug 2026–May 2027), Volvo Group (BI Co-Op Fall 2026), Marmon Holdings (DE Intern/Co-Op), Great Question / Workato / Human Computer Lab / Integra FEC / Trane / W.R. Berkley / Schweitzer Engineering / Stevens Capital (AI/Data/Quant interns).
- **Senior / II+ / manager (seniority excludes):** Realtor.com (Mgr, Data Engineering), Becton Dickinson (Product Data Analyst III), Thermo Fisher (Data Analyst III), Applied Materials (M4 Manager IV, BI Analyst), JPMorgan (AI Engineer – Software Engineer III).
- **Wet-lab / clinical / lab-bench (not applied-AI/data-eng):** Joslin Diabetes Center (DA I – Vascular Cell Biology), Pace Analytical (Chromatography Data Analyst), Oregon Health Authority (Health Cost DA – RA3), NYC DOHMH (Chronic Disease DA), NewYork-Presbyterian (Population Health DA; BI – Epic EHR — clinical-ops, low fit). Veolia (Meter Data Analyst, Hackensack NJ — utility-meter ops, low fit) noted/skipped.
- **Already logged in prior runs** (appear again; not repeated): Excellus BCBS AI Engineer I/II, Texas DOT Data Analyst I, plus the full 06-24 & 06-25 tier rows (Jerry, Snowflake FDE, Ramp, GlobalFoundries, Brellium, Oscar, WelbeHealth, SentiLink, etc.).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Applied Forward Deployed Engineer (FDE)" (Monte Carlo)** + the **YC FDE cluster** (FurtherAI, Soff, Clarion, CollectWise, Synthio) — confirms a **wave of COMMERCIAL FDE roles at seed/early startups**, several recent-grad-friendly. Mine YC Work-at-a-Startup via WebSearch for "Forward Deployed Engineer" / "Applied AI Engineer" every run.
- **"AI Solutions Analyst / AI Solutions Developer / AI Associate" (Reynolds, Motorola, Clear Investment)** — entry applied-AI/FDE-adjacent titles that hide the AI work behind an "Analyst/Associate/Developer" label.
- **"People Operations & AI Associate" (Solace)** — a real hit on the **People Analytics / HR Data Analyst** target (rare for this profile); add "People Operations AI" / "People Analytics" as explicit terms.
- **"AI Engineer I" / "MLE I" / "Associate Data Engineer" / "Junior Analytics Engineer"** (Frontier Medicines, RBC, Gen Digital, Hanover, SewerAI) — explicit entry rungs of the exact target titles; keep prioritizing the "I" / "Junior" / "Associate" suffix.
- **"Analytics Engineer" at big media (DreamWorks, NBCUniversal)** — the exact target title is now appearing at large media employers, not just data-startups.

### TODO for next (daily) run
- **Watch for the JULY 2026 HN "Who is hiring" thread (~Jul 1)** — June thread `48357725`
  + Algolia API + nchelluri mirror still all 403/000. The July thread is the single
  biggest community-board opportunity and should be grabbed the day it opens.
- **NEW working community path: WebSearch over Y Combinator Work-at-a-Startup** returns
  real direct YC job URLs (the YC pages themselves 403, but the links are valid). Run a
  WebSearch for the target titles + "site:ycombinator.com" each pass.
- **JD/visa verification** unchanged #1 blocker: greenhouse/jobright/workday/ashby/oracle/
  smartrecruiters all 403 (WebFetch) or 403/000 (curl egress). All visa buckets inferred,
  all "seniority unverified" flags stand.
- **jobright Data-Analysis** still caps at "last 7 days"; **speedyapply + zapplyjobs +
  jobright-Engineering** remain the reliable curl+parse trio. SimplifyJobs is mostly stale
  for a 30-day window (skip unless a daily run wants the backstop).

---

## Run: 2026-07-03 17:15 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-03 with a
wider budget. Recency window = **last 30 days (~Jun 3 – Jul 3)** instead of the
normal 24h, to refresh the baseline. Future daily runs should keep using 24h and
treat everything below as already-seen. Read `leads_log.md` in full first and
de-duped against ALL seven prior runs (06-20 12:00, 06-20 05:21 backfill,
06-20 18:30, 06-20 18:48 backfill, 06-24 17:09 backfill, 06-25 17:30 backfill,
06-29 17:10 backfill).

**Coverage & honesty notes (read before trusting anything below):**
- **Method (unchanged, works):** `curl`-ed the raw markdown trackers from
  `raw.githubusercontent.com` (NOT blocked) and parsed locally with Python —
  avoids the WebFetch small-model truncation. All four trackers read **in full**.
- **Fully covered (curl'd raw + parsed locally):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` — 247 rows parsed
    (FAANG+/Quant/**Other** all read; fixed a parser bug so the 5-column "Other"
    table now parses — this is the non-FAANG section with the best net-new rows).
    ~40 title-matching US rows ≤30d after filtering.
  - `zapplyjobs/New-Grad-Data-Science-Positions` → `README.md` — parsed in full
    (962 listings claimed / 197 cos across DS/AI-Eng/ML-Eng/Data-Eng/Data-Analyst/
    FDE). **Caveat:** the overwhelming majority of zapply rows this run carry
    minute/hour "first-seen" scraper stamps (12m–1h) that are NOT post dates → most
    are logged as **recency-unverified**, and a large share are interns/defense/
    FAANG/dupes filtered out.
  - `jobright-ai/2026-Engineering-New-Grad` → `README.md` — read in full (~6,400
    data rows; AI/ML-Engineer new-grad rows live here). Calendar-dated **Jun 26 – Jul 3**.
  - `jobright-ai/2026-Data-Analysis-New-Grad` → `README.md` — read in full, BUT the
    tracker still **caps visible rows at "last 7 days" (Jun 26 – Jul 3 only)** per its
    capacity constraint, so 30-day depth unavailable (same cap as 06-24/06-25/06-29).
- **NEW this run — the JULY 2026 HN thread is LIVE but still unreadable:**
  - "Ask HN: Who is hiring? (**July 2026**)" = thread id **`48747976`** (posted
    ~Jul 2, ~13h before this run). Companion "Who wants to be hired?" = `48747975`.
  - **Every read path 403'd again**, exactly as every prior run: `curl` to
    `hn.algolia.com/api/v1/search` = **000 (CONNECT tunnel failed, egress policy)**;
    `hnrss.org` = **000**; **WebFetch** to `hnhiring.com/july-2026`,
    `hnjobs.emilburzo.com`, and `nchelluri.github.io/hnjobs/` all = **403**. Only a
    `WebSearch` *over* those mirrors returned partial snippets with **no per-post
    direct links** → the only July-thread items surfaced were EU/senior (EggAI —
    remote EU; Ojin — CET±2h; plus several "5+ years" roles), so **nothing US-based
    and entry-level from HN could be logged with a link this run.** The July thread
    remains the single biggest un-mined community opportunity; a readable path is
    still unsolved.
- **YC Work-at-a-Startup (via WebSearch) — WORKS, real direct links (JD bodies 403):**
  same partial-win as 06-29 — `WebSearch` returns real `ycombinator.com/companies/
  .../jobs/` URLs even though the pages themselves 403. Fresh FDE/Applied-AI cluster
  logged in the Community section (open each to confirm entry-level + US-eligible).
- **NOT covered / blocked (unchanged structural blockers):**
  - **Individual JD verification — ALL still blocked** (greenhouse/jobright/workday/
    ashby/oracle/smartrecruiters → 403 WebFetch or 000 curl-egress). **No JD body
    read** → EVERY visa bucket below is inferred from company type + role, NOT JD
    text; every "verify" must be opened manually. Seniority for any role NOT
    explicitly labeled new-grad/junior/associate/"I"/entry/NCG/"program" is
    **unverified** and flagged inline.
  - Reddit / Discord / Slack — not machine-readable (hard-blocked every prior run).
  - LinkedIn / Indeed / Glassdoor / Wellfound — only aggregator landing pages, no
    per-posting dates or stable direct links — nothing logged. No founder/recruiter
    LinkedIn post with a stable direct link surfaced.
  - **SimplifyJobs** — not re-pulled (06-25 read its full DS/AI/ML section and found
    it almost entirely stale for a 30-day window; skipped knowingly, not silently).
- **Recency basis:** jobright rows carry calendar dates (Jun 26 – Jul 3 used
  directly). speedyapply rows carry a reliable-to-the-day "age" ("1d".."30d").
  zapplyjobs minute/hour stamps are scraper first-seen, NOT post dates → those are
  parked in **Recency-unverified**. zapply Visa column (`🏛 H-1B Co.` / `✅ Sponsor`)
  is a *company-level* sponsorship signal (generally OPT-friendly), NOT a per-JD
  guarantee — still verify.
- **De-duped out as already logged** (appear again in trackers, NOT repeated below):
  UST HealthProof Assoc DE (Frisco), XiFin Assoc MLE, Reynolds AI Solutions Analyst,
  NBCUniversal + DreamWorks Analytics Eng, Innodata GenAI/Applied Associate, CBTS
  Jr/Data Engineer, Clear Investment AI Associate, Scale AI ML Research Eng (Agents),
  xAI DE, MeritFirst AI Eng, Motorola AI Solutions Dev, The Talent Co-op, iSoftStone
  Assoc AI Dev, Adobe Univ-Grad MLE, Qualcomm MLE College-Grad, Esri DS I, RBC AI
  Engineer I, Frontier Medicines AI Engineer I, GlobalFoundries NCG (Richardson),
  Brellium, Solace People-Ops & AI, MiTek DA I, Home Depot Assoc DS, Upgrade Jr B&D
  Analyst, PNC Assoc DS (C&IB), SBT Global Jr DA, Careerswift, Cushman & Wakefield Jr
  DS, DraftKings CX AI Associate, Truist DS I, Labcorp Assoc DS, Gen Digital MLE I,
  PTC Jr DA/Analytics Eng, AI Fund Applied AI Eng, YC: Maywood / FurtherAI / Soff /
  telli (already logged 06-29). SpaceX Starshield FDE, MANTECH, Lockheed, GDIT,
  Booz Allen, Noblis, CACI, KBR = defense/federal (excluded, see below).

### Tier 1 — Hot & strong fit
_Entry-labeled or exact-target-title, recent (≤~3d), US-based, non-defense,
non-FAANG. Visa buckets inferred (JDs all 403); seniority noted where unverified._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Northern Trust | Custody bank / wealth & asset servicing; large public | Associate AI Engineer | https://ntrs.wd1.myworkdayjobs.com/en-US/northerntrust/job/Chicago-IL/Associate-AI-Engineer_R156480 | 2d (≈Jul 1) | Silent, larger company — **verify** | **Explicit "Associate AI Engineer"** entry rung at a big bank; Chicago; applied-AI fit; gap: large-bank immigration policy | speedyapply Other |
| AssetMark | Wealth-management tech platform for advisors; large public | Associate Data Engineer | https://assetmark.wd5.myworkdayjobs.com/AssetMark_Careers/job/Charlotte-NC/Associate-Data-Engineer_Req-003889 | Jul 2 (1–2d; jobright cal + zapply 2h) | Silent, larger company — **verify** | **Explicit "Associate" Data Engineer** — clean dbt/Airflow/SQL entry fit; Charlotte NC; gap: fintech-platform policy | jobright ENG + zapply |
| FIS | FinTech / payments & banking software; large public (~55k) | Data Scientist I – FIS University Program | https://fis.wd5.myworkdayjobs.com/en-US/searchjobs/job/US-GA-ATL-201-STE-900/Data-Scientist-I--FIS-University-Program_JR0307349 | 3d (≈Jun 30) | Silent, larger company — **verify** | **"DS I" + explicit "University Program" (new-grad track)** = double entry signal; Atlanta; analytics/ML fit; gap: large-co policy | speedyapply Other |
| Together AI | Open-model AI cloud / inference & training infra; growth-stage unicorn | Analytics Engineer — Data Warehouse | https://jobright.ai/jobs/info/69d58593706f771673ba3d4c | Jul 3 (0d) | Silent, growth startup — likely OK | **"Analytics Engineer" exact target title** at a hot AI-infra startup; SF; dbt/SQL/warehouse fit; gap: **seniority unverified** (JD 403) | jobright ENG |
| Phenom | HR-tech / talent-experience AI platform; growth-stage (~1.5k) | Associate Data Engineer | https://jobright.ai/jobs/info/6a29abb2d3ec8317fe13fbdb | Jul 2 (1d) | Silent, larger company — **verify** | **Explicit "Associate" DE** at a people/talent-analytics platform (adjacent to the People-Analytics target); Ambler PA; dbt/SQL fit | jobright ENG |

### Tier 2 — Worth a look (good fit; caveat = seniority and/or visa unverified, JD 403)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Travelers | P&C insurance carrier; large public | Engineering Development Program (EDP) – Data Engineering | https://jobright.ai/jobs/info/6a4734fe0dd56c76cc2fc44b | Jul 2 (1d) | Silent, larger company — **verify** | **EDP = new-grad rotational program** + Data-Engineering track; Hartford CT; dbt/SQL fit; gap: insurance domain (NOTE: Travelers DE II was excluded prior as senior — this is the entry program) | jobright ENG |
| Travelers | P&C insurance carrier; large public | Data Science Leadership Development Program (DSLDP) – Associate Data Scientist | https://jobright.ai/jobs/info/6a4734fd0dd56c76cc2fc44a | Jul 2 (1d) | Silent, larger company — **verify** | **New-grad "Leadership Development Program" + "Associate" DS**; Hartford CT; analytics/ML fit | jobright DA |
| Billtrust | AR / order-to-cash fintech SaaS; mid-size | Associate Data Scientist | https://www.billtrust.com/careers/job-openings/?gh_jid=7790504003 (jobright: https://jobright.ai/jobs/info/6a4422ccef17a815538a3064) | 2d (≈Jul 1) | Silent, mid-size — likely OK | **Explicit "Associate" DS** at a fintech SaaS; Hamilton NJ; analytics/ML fit | speedyapply Other + jobright |
| Scopely | Mobile-games publisher (Monopoly GO); large private | Associate Data Scientist | https://job-boards.greenhouse.io/scopely/jobs/5284874008?gh_jid=5284874008 | 2d (≈Jul 1) | Silent, larger company — **verify** | Explicit "Associate" DS; Sunnyvale; games-analytics/ML fit | speedyapply Other + jobright |
| BlackRock | Asset management; large public | Associate – Modelling Data Scientist | https://blackrock.wd1.myworkdayjobs.com/en-US/blackrock_professional/job/Atlanta-GA/Associate--Modelling-Data-Scientist_R264834 | 7d (≈Jun 26) | Silent, larger company — **verify** | "Associate" rung modelling DS (distinct from prior BlackRock rows); Atlanta; analytics/ML fit; gap: large-finance policy | speedyapply Other |
| AEG | Live-entertainment / sports & venues; large private | Associate Data Scientist | https://job-boards.greenhouse.io/aegworldwide/jobs/8589068002 | 7d (≈Jun 26) | Silent, larger company — **verify** | Explicit "Associate" DS; Los Angeles; analytics/ML fit; gap: entertainment domain | speedyapply Other |
| Berkley Insurance (W.R. Berkley) | Commercial P&C insurance; large public | Junior Data Scientist | https://careers-berkley.icims.com/jobs/13854/junior-data-scientist/job | 1d (≈Jul 2) | Silent, larger company — **verify** | **Explicit "Junior" DS + Houston, TX** (in-state); analytics/ML fit; gap: insurance domain | speedyapply Other |
| PNC | Regional bank; large public | Associate Data Scientist – Anti-Money-Laundering Analytics & Modeling | https://pnc.wd5.myworkdayjobs.com/en-US/external/job/PA---Pittsburgh-15222/Associate-Data-Scientist---Anti-Money-Laundering-Analytics---Modeling_R226285-1 | 7d (≈Jun 26) | Silent, larger company — **verify** | Entry "Associate" DS (distinct from the already-logged C&IB req); Pittsburgh; AML anomaly-detection maps to candidate's anomaly work | speedyapply Other |
| NFI Industries | 3PL / supply-chain logistics; large private | Data Engineer I | https://jobright.ai/jobs/info/6a46a4950dd56c76cc2fa468 | Jul 2 (1d) | Silent, larger company — **verify** | **Explicit "Data Engineer I"** entry rung; Camden NJ; dbt/SQL fit; gap: logistics domain | jobright ENG |
| CRISP DC | Regional health-information exchange (health-data nonprofit); mid-size | Data Engineer Associate | https://jobright.ai/jobs/info/6a46b3f1c2d11a6a466702db | Jul 2 (1d) | Unclear — **verify** (DC-area health-data, possible public-sector scope) | **Explicit "Associate" DE**; Columbia MD; dbt/SQL fit; gap: confirm not gov/public-sector gated | jobright ENG |
| Portico PM | Property-management services; mid-size | Analytics Engineer, Automation & AI | https://jobright.ai/jobs/info/6a4330fde09ecb4959643026 | Jun 29 (4d) | Silent, mid-size — likely OK | **"Analytics Engineer" exact target title + Katy, TX** (in-state); dbt/SQL + automation fit; gap: seniority unverified, PM domain | jobright ENG |
| Simulmedia | TV / streaming advertising analytics; mid-size | Generative AI Analyst | https://jobright.ai/jobs/info/69d4015a54f00230c6d2d4ab | Jul 2 (1d) | Silent, mid-size — likely OK | GenAI-analyst (applied-AI + analytics); NYC; adtech domain; gap: seniority unverified | jobright ENG |
| MyAdvice | Digital-marketing SaaS for professional practices; small-mid | AI Engineer I (Generative AI) | https://jobright.ai/jobs/info/6a33b203649fdf16292f2998 | Jul 2 (1d) | Silent, small-mid — likely OK | **"AI Engineer I" entry rung + Remote + GenAI** = strong on-profile; gap: small-co role scope | jobright ENG |
| Amigo | AI-agent startup; seed/early | Applied AI Engineer | https://jobright.ai/jobs/info/6a45ab500dd56c76cc2f4108 | Jul 1 (2d) | Silent, small startup — likely OK | **"Applied AI Engineer" exact target title** at an agent startup (LangGraph/agent flagship fit); SF; gap: tiny-co scope, seniority unverified | jobright ENG |
| Taktile | Automated credit/risk decisioning fintech; growth-stage | Forward Deployed Engineer (Ops) | https://jobright.ai/jobs/info/6a443e0357ffc22029406ca1 | Jun 30 (3d) | Silent, growth startup — likely OK | **FDE target title, COMMERCIAL**; NYC; fintech-decisioning fit; gap: FDE usually wants some customer-facing exp, seniority unverified | jobright ENG |
| Sieve (via David Joseph & Co) | Video/multimodal-AI API platform; startup | Forward Deployed Engineer | https://jobright.ai/jobs/info/6a44806565e80d3c99f2cc21 | Jun 30 (3d) | Silent, small startup — likely OK | FDE at a multimodal-AI-infra startup; SF; ship-end-to-end fit; gap: seniority unverified | jobright ENG |
| Markel | Specialty insurance carrier; large public | Associate AI Business Partner | https://markelcorp.wd5.myworkdayjobs.com/en-US/globalcareers/job/Richmond-VA/Associate-AI-Business-Partner-AI-Business-Partner_R0023422 | 3d (≈Jun 30) | Silent, larger company — **verify** | Entry "Associate" AI role (FDE/Solutions-adjacent — internal AI enablement); Richmond VA; gap: "Business Partner" = enablement-leaning vs pure build | speedyapply Other |
| Providence / Pacific Medical Centers | Health system; large nonprofit | Associate Business Intelligence Analyst | https://jobright.ai/jobs/info/6a46fb538204a812e98cab18 | Jul 2 (1d) | Silent, larger company — **verify** | **Explicit "Associate" BI Analyst**; Renton WA; SQL/BI fit; gap: healthcare-ops domain | jobright DA |
| Steve Madden | Footwear/fashion retail; large public | Junior Business Intelligence Analyst – Digital | https://jobright.ai/jobs/info/6a458a9a48d2f00f2a86de8c | Jul 1 (2d) | Silent, larger company — **verify** | **Explicit "Junior" BI Analyst**; NYC; SQL/BI + e-commerce analytics fit | jobright DA |
| CharterUP | Group-charter bus marketplace; growth-stage | Data Analyst | https://jobright.ai/jobs/info/6a29a8aec07d4b6ae1c4203e (Austin) · https://jobright.ai/jobs/info/6a2999a10c4972328e7e4726 (Denver) | Jul 2 (1d) | Silent, growth startup — likely OK | Data-Analyst target title; **Austin, TX** option (≈in-state); SQL/BI fit; gap: seniority unverified | jobright DA |
| Miller Kaplan | Accounting / advisory firm; mid-size | Junior Data Analyst | https://jobright.ai/jobs/info/6a42d3ad6c326942b4e844d6 | Jun 29 (4d) | Silent, mid-size — likely OK | **Explicit "Junior" DA**; Burbank CA; SQL/BI fit; gap: accounting-advisory domain | jobright DA |
| DataVisor | Fraud-detection / anti-money-laundering AI; mid-size | Data Scientist, AI Solutions | https://jobright.ai/jobs/info/6a276c2c7d827633afffa951 | Jun 29 (4d) | Silent, mid-size — likely OK | DS + **AI-Solutions** (FDE-adjacent) at a fraud-AI co; **anomaly-detection maps to candidate's work**; Mountain View; gap: seniority unverified | jobright ENG |
| iFIT | Connected-fitness software/hardware; mid-large | Junior Salesforce AI Engineer | https://jobright.ai/jobs/info/6a2b32772cde2824469c59b1 | Jul 2 (1d) | Silent, mid-large — likely OK | **Explicit "Junior" AI Engineer + Remote**; gap: Salesforce/CRM-AI niche vs general applied-AI | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority or domain risk

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Ericsson | Telecom-network equipment; large public | Baseband Test AI Developer (Entry Level) | https://jobright.ai/jobs/info/6a47c77bf9cbb100d1ab0f00 | Jul 3 (0d) | Silent, larger company — **verify** | Explicit "Entry Level" + **Austin TX** (appealing), but **baseband/telecom-HW test** domain is far from applied-GenAI/data-eng | jobright ENG |
| The Nuclear Company | Nuclear-power development; growth-stage | AI Engineer 1 – Platform Integration & AI/Data | https://jobright.ai/jobs/info/6a42b3366c326942b4e83c2a | Jun 29–30 (3–4d) | Unclear — **verify** | Explicit "AI Engineer 1" entry + platform/data (appealing), BUT **nuclear → export-control/US-person restrictions plausible**; DC | jobright ENG |
| BMW Group | Auto OEM; large | Machine Learning Engineer | https://jobright.ai/jobs/info/6a477599971cd25b06f92104 | Jul 3 (0d) | Silent, larger company — **verify** | ML-Eng fit, but **seniority unverified** (no entry marker); Mountain View | jobright ENG |
| Chime | Consumer-fintech (neobank); large private | AI/ML Engineer | https://jobright.ai/jobs/info/6a26e9e212f02023422612f6 | Jun 30 (3d) | Silent, larger company — **verify** | AI/ML fit at a strong fintech, but **seniority unverified**; SF | jobright ENG |
| Target | Big-box retail; large public | Data Analyst – Digital & E-commerce (ML / Math-Stats) | https://jobright.ai/jobs/info/6a461bae971cd25b06f8b5a1 | Jun 30 (3d) | Silent, larger company — **verify** | Data-Analyst + experimentation/ML fit, but **seniority unverified**; Minneapolis | jobright ENG |
| Tiki AI | AI-data startup; seed/early | AI Data Software Engineer | https://jobright.ai/jobs/info/6a47016c3dbab558e29a97b0 | Jul 2 (1d) | Silent, small startup — likely OK | AI-data eng at a startup (low visa risk), but company opacity + **scope/seniority unclear**; SF | jobright ENG |
| Together AI | AI cloud / inference infra; growth unicorn | Backend Software Engineer — Data Platform & AI Data Products | https://jobright.ai/jobs/info/69b21a3565de58104c718af6 | Jun 27 (6d) | Silent, growth startup — likely OK | Data-platform fit, but **backend-SWE-leaning** + seniority unverified; SF | jobright ENG |
| RWS Group | Localization / language & content services; large | AI Data Specialist – Texas | https://jobright.ai/jobs/info/6a34af7c1232144fb1560f6d | Jul 2 (1d) | Silent, larger company — **verify** | Texas + AI-data title (appealing), but likely **annotation/localization-ops** vs build; seniority unverified | jobright ENG |
| Tata Consultancy Services | IT services / consulting & staffing; large public | Junior AI/ML Engineer | https://jobright.ai/jobs/info/6a4796a14f64ba41dcb57179 | Jul 3 (0d) | Unclear — **verify** | Explicit "Junior" AI/ML, but **staffing/consultancy → confirm direct FTE, not bench/C2C**; Atlanta | jobright ENG |
| CapTech | IT/management consultancy; large private | Data Engineer (AWS, Azure, GCP) | https://jobright.ai/jobs/info/69b9cedb56973837413f5e12 | Jul 3 (0d) | Unclear — **verify** | DE stack fit, but consultancy (may staff client/gov accounts) + **seniority unverified**; Chicago | jobright ENG |

### Recency-unverified (real links, but zapply "first-seen" minute/hour stamp — NOT a confirmed post date; JD 403)
_Parked separately per the honesty rule. zapply Visa column noted where present (company-level H-1B/sponsor signal, not a per-JD guarantee)._
| Company | Role | Direct link | Note |
|---|---|---|---|
| SWBC | AI Engineer | https://swbc.wd1.myworkdayjobs.com/swbccareers/job/San-Antonio-TX/AI-Engineer_R0015130-1 | Financial-services co; **San Antonio TX** (in-state); AI-Engineer title; "12m" first-seen, seniority unverified |
| VSP Vision | Data Engineer (Snowflake/DataStage) | https://vsp.wd1.myworkdayjobs.com/vspvisioncareers/job/Remote-US/Data-Engineer--Snowflake-DataStage-_R-9701 | **Remote-US**; Snowflake/ETL DE fit; "42m" first-seen, seniority unverified |
| Contoro Robotics | Data Engineer, Cloud Platform | https://jobs.ashbyhq.com/contoro/82ee31ed-0418-4fc9-a07b-ebc5998bf5a1/application | Warehouse-robotics startup; **Austin TX** (in-state); ✅ Sponsor (zapply); "21h" first-seen |
| Affirm | AI Solutions Engineer | https://job-boards.greenhouse.io/affirm/jobs/7778204003 | BNPL fintech; **Remote-US**; **"AI Solutions Engineer" target title**; ✅ Sponsor; "1d" first-seen, seniority unverified |
| Stripe | AI Engineer | https://stripe.com/jobs/search?gh_jid=8044460 | Payments; Chicago; AI-Engineer title; ✅ Sponsor; "4h" first-seen, **seniority unverified** (Stripe AI Eng usually mid+) |
| Centerfield | Data Engineer | https://jobs.ashbyhq.com/centerfield/63b6469a-64cb-4c8f-bf80-80c6dbe0f1bc/application | Digital-marketing/ad-tech; Los Angeles; ✅ Sponsor; "1d" first-seen, seniority unverified |

### Community / informal leads (YC Work-at-a-Startup — surfaced via WebSearch; HN July thread unreadable)
_**HN July 2026 thread `48747976` is LIVE but every read path 403'd** (Algolia/hnrss = 000; hnhiring/emilburzo/nchelluri mirrors = 403). WebSearch-over-mirrors returned only EU/senior snippets (EggAI remote-EU, Ojin CET±2h, plus "5+ years" roles) with no per-post links → **no US entry-level HN lead could be logged with a link this run.**_
_The YC links below are **real direct URLs** (the pages themselves 403, so JD bodies — seniority, exact post date, visa language — are UNVERIFIED). All are YC seed/early startups (visa: silent, small startup → OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying._
- **StackAI** — Forward Deployed AI Engineer (enterprise RAG pipelines + LLM workflows) — **strong RAG/LLM fit**. https://www.ycombinator.com/companies/stackai/jobs/uRDrhI2-forward-deployed-ai-engineer
- **Luminai** — Forward Deployed Engineer (embed with customers to deploy AI solutions; San Mateo hybrid). https://www.ycombinator.com/companies/luminai/jobs/9s487sF-forward-deployed-engineer
- **Automat** — Forward Deployed Engineer (customer-facing automation/efficiency). https://www.ycombinator.com/companies/automat/jobs/QfHWU1w-forward-deployed-engineer
- **Amigo** — (also in Tier 2 via jobright) Applied AI Engineer. https://jobright.ai/jobs/info/6a45ab500dd56c76cc2f4108
- **Model ML** — Applied AI Engineer (AI-native workspace for IB/PE/asset-mgmt) — **verify seniority** (serial-founder team, production deployments → may skew mid). https://www.ycombinator.com/companies/model-ml/jobs/XKYq3QI-applied-ai-engineer
- **Firstbase.io** — Applied AI Engineer (remote-work infra SaaS). https://www.ycombinator.com/companies/firstbase-io/jobs/AqftNFh-applied-ai-engineer
- **DeepAware AI** — AI/ML Engineer (RL for data-center infra optimization + anomaly detection — **anomaly-detection fit**). https://www.ycombinator.com/companies/deepaware-ai/jobs/2x0wzJp-ai-ml-engineer
- **Karumi** — AI/ML Applied Engineer (voice AI + browser automation + LLM agents). https://www.ycombinator.com/companies/karumi/jobs/Ht5Bs00-ai-ml-applied-engineer
- **AfterQuery** — Software Engineer – Applied AI / Platform. https://www.ycombinator.com/companies/afterquery/jobs/7tsT0ks-software-engineer-applied-ai-platform
- **Confido** — **New Grad Software Engineer** (ML/AI highly preferred; ≥1 SWE internship; NYC; ~$150k + bonus + equity) — **explicit new-grad**. https://www.ycombinator.com/companies/confido/jobs/qA04RvS-new-grad-software-engineer
- **Artisan** — Data Engineer (Remote-US, $150–220k; "first Data Engineer" on team) — **verify seniority** ("first DE" can skew senior despite no label). https://www.ycombinator.com/companies/artisan/jobs/cWH5YZe-data-engineer
- **SpruceID** — Full-Stack Software Engineer (**New Grad**) – Remote — SWE-leaning but explicit new-grad + remote. https://www.ycombinator.com/companies/spruceid/jobs/xscY5WF-full-stack-software-engineer-new-grad-remote
- **EXCLUDED:** Arist & Dataland ("**Founding** FDE"), Misprint ("**Lead**/Founding ML & Data Eng"), Retell AI ("**Senior** FDE"), Acely/Handle/Instrumentl (**Sr** Data Eng) — seniority; **telli** (FDE-AI, **Germany**) & **Prembly** (DA+ML, **Nigeria**-based identity co) — geography (F-1 OPT is US-only); Paragon (FDE **Intern**), Surface Labs (AI GTM **Intern**) — interns.

### Excluded (logged so future runs don't re-surface)
- **FAANG-tier / FAANG-owned (referral track):** Amazon/AWS (Data Engineer WWGS, DE Ads-Science ASAT), Meta (Data Engineer University Grad), PayPal (MLE Chicago/Austin), Roblox (SWE Data Eng), NVIDIA (Applied MLE Circuit-Design NCG — but NCG/FAANG+), TikTok/ByteDance (many ML/Applied-Scientist/DE — mostly PhD/2027), Intel/Adobe/Zoom/Visa/Etsy (Machine Learning/Data Scientist rows in zapply — non-FAANG but either logged, minute-stamp recency-unverified, or seniority-unverified; kept out of tiers).
- **Defense / federal / clearance (US-person near-certain):** Booz Allen Hamilton (Training-Equipment DS Pensacola, DS Arlington/Chantilly, AI/ML Eng Arlington, AI Engineer Arlington, AWS Streaming DE Springfield, DS-Junior Springfield), GDIT (DS Fort-Bragg-Mid, DS-Junior Jacksonville), CACI (Data-Access-Layer DE ×2, DE/Software-Integrator Denver, AI/ML Eng Co-op, DS-for-Analytics Norco), KBR (TAGM DE Redstone), Leidos (DS McLean), Noblis (DA Network-Security Atlantic City), Systems Planning & Analysis (Jr DS Alexandria), A-TEK (Health-IT DA I; Federal AI Solutions Eng — federal), SpaceX (FDE Mission-Systems **Starshield**), MANTECH (Agentic AI Dev), Lockheed Martin (A/AI MLE Early-Career), Boeing (Experienced/Full-Stack DS), Peraton (GenAI Eng Intern), DeVine Consulting (Atmospheric-Science ML — gov-adjacent), National Laboratory of the Rockies (Postdoc ML — FFRDC).
- **Non-US geography (F-1 OPT is US-only):** telli (Germany), Prembly (Nigeria), EggAI (remote EU/Switzerland/Norway — from HN), Ojin (CET±2h — from HN), Canadian Chamber of Commerce (Ottawa), plus intl tracker rows.
- **Intern / co-op / part-time / residency (candidate grads May 2026 — weak timing fit):** Tesla (Software-ML / Applied-AI-HW / ML-Platform / Data-Engineer / Data-Analyst / People-Analytics interns), TikTok/ByteDance/Integra FEC (DS/DA/DE interns), Nokia (Compliance DS Co-op), John Deere (Part-Time Student DE), Trane / W.R. Berkley / Bosch / Intel (BI/DTCO interns), SharkNinja (Applied-AI & Analytics Co-op Fall-2026), Paragon (FDE Intern), Surface Labs (AI GTM Intern), Aptura (AI Residency — **part-time**, ×5 IB/finance-flavored), IMC Trading (ML Research Intern).
- **Senior / II+ / lead / founding / PhD / trading-floor-quant:** Socratix (**Founding** Full-Stack AI Eng), Arist/Dataland/Misprint (Founding/Lead FDE-ML), Retell (Senior FDE), Acely/Handle/Instrumentl/Artisan? (Sr Data Eng — Artisan kept in Community with a verify flag), PwC (CTIO AI Eng — **Experienced** Associate), Toyota Research Institute (ML Research Scientist), Scale AI (ML **Research** Eng — high bar), The Voleon Group / Point72 (systematic/prop-research DS — trading-floor-adjacent), Hudson River Trading / Optiver / Akuna / D.E. Shaw (Quant Researcher — PhD/trading-floor), Kroenke Sports (DS **Contract**, Colorado Avalanche).
- **Wet-lab / clinical / non-data research (not applied-AI/data-eng):** Emory (Assoc Academic Research Scientist – Pathology), Mass General Brigham (Research DA), University of Rochester Advancement (DS — fundraising-ops), Corning (QA DA), Aptiv (QLIK/Quality DA), Symbotic (DA-Quality), RELX (DA Drug-Product-Content), plus jobright "Research/Clinical Data" rows.
- **Public-sector / residency-gated:** CalPERS, California Correctional Health Care Services, Sacramento Steps Forward, Turning Point Community Programs, WaFd Bank BI (kept out — commercial but seniority-unverified), Civic Nation / Consumer Reports (limited-duration).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Associate AI Engineer" (Northern Trust) / "AI Engineer I" (MyAdvice) / "AI Engineer 1" (Nuclear Co)** — explicit entry rungs of the exact target title at banks/SaaS; keep prioritizing the "Associate/I/1" suffix.
- **"Data Scientist I – University Program" (FIS) / "Engineering Development Program – Data Engineering" (Travelers) / "Data Science Leadership Development Program" (Travelers)** — **named new-grad rotational programs** are a high-signal way to catch entry roles whose titles omit "new grad"; add "University Program" / "Development Program" / "Leadership Program" as explicit search terms (reinforces SS&C "Launch Program", Westinghouse "NGLP" from prior runs).
- **"Associate AI Business Partner" (Markel) / "Generative AI Analyst" (Simulmedia) / "Data Scientist, AI Solutions" (DataVisor)** — applied-AI/FDE-adjacent titles that hide the AI work behind an "Analyst/Business-Partner/Solutions" label.
- **"Associate Data Engineer" at HR-tech (Phenom)** — a people/talent-analytics platform hiring entry DE = a back-door onto the **People-Analytics / HR-Data** target.
- **YC "Forward Deployed (AI) Engineer" cluster keeps growing** (StackAI, Luminai, Automat this run; FurtherAI/Soff/Maywood prior) — WebSearch over `site:ycombinator.com/companies … jobs` for "Forward Deployed Engineer" / "Applied AI Engineer" remains the most productive community channel; run it every pass.

### TODO for next (daily) run
- **JULY 2026 HN thread `48747976` is LIVE** but still 403 on every read path (Algolia
  API / hnrss = 000 egress; hnhiring / emilburzo / nchelluri mirrors = 403 WebFetch).
  It's the #1 un-mined community opportunity — a readable path (authenticated fetch, or
  a mirror that serves per-post links) is the single highest-value unsolved item. The
  companion "Who wants to be hired?" is `48747975`.
- **WebSearch over YC Work-at-a-Startup** remains the one working community channel
  (real direct links, JD bodies 403). Run it every pass for the target titles.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/jobright/workday/
  ashby/oracle/smartrecruiters all 403 (WebFetch) or 000 (curl egress) → all visa buckets
  inferred, all "seniority unverified" flags stand.
- **speedy parser bug fixed this run** (the 5-column "Other" table now parses — it had
  been under-read on prior runs because the parser assumed the 6-column FAANG/Quant
  layout). Keep the width-detecting parser.
- **jobright Data-Analysis** still caps at "last 7 days"; **speedyapply + zapplyjobs +
  jobright-Engineering** remain the reliable curl+parse trio.

---

## Run: 2026-07-04 17:12 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-04, 30-day
window (~Jun 4 – Jul 4). Future daily runs should keep using 24h and treat everything
below as already-seen.

**⚠️ CONCURRENCY / DE-DUP NOTE (read first — this shapes the whole entry):** When this
run started, the local checkout was stale at the **06-25** commit, so I initially
de-duped against runs through 06-25. While I was working, **two more backfills landed
on `main`: 06-29 17:10 and 07-03 17:15** — and the 07-03 run (just one day before this
one) used the same 30-day window and the same sources, so it already logged the large
majority of what this run's sources surfaced. Before committing, I fetched, re-based on
the updated `main`, and **re-de-duped every candidate against the 06-29 and 07-03 runs.**
Result: most of my raw findings were exact repeats (same company+role, often same link)
and have been dropped per the append-only skip-exact-repeats rule. **Only the genuinely
net-new leads (not in any prior run, including 06-29/07-03) are logged below** — a short,
honest list rather than a padded one that re-surfaces yesterday's rows.

Examples of raw hits DROPPED as already logged in 06-29/07-03: Affirm (AI Solutions Eng,
same greenhouse link), MyAdvice (AI Engineer I GenAI), Together AI (Analytics Eng — Data
Warehouse), Scopely, DataVisor, AssetMark, NBCUniversal, Target, Simulmedia, NFI, CRISP DC,
Phenom, Amigo, Taktile, Reynolds, Chime, iFIT, Billtrust, Providence/Pacific Medical,
Steve Madden, Sieve, MeritFirst, Stripe, SWBC, BMW, xAI, Scale AI, Contoro, Motorola,
The Nuclear Company, Tata Consultancy, Clear Investment, Centerfield, VSP Vision, Ericsson.

**Coverage & honesty notes:**
- **METHOD (worked again):** `curl`-ed the raw markdown trackers from
  `raw.githubusercontent.com` (NOT egress-blocked; all four returned HTTP 200) and parsed
  locally with Python. Keep using curl+local-parse, not WebFetch, for the trackers.
- **Fully covered (curl'd raw + parsed locally):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (233 rows) — read in full;
    **mostly STALE this run** (age distribution dominated by 50–110d rows; only a few
    in-window, nearly all already logged). Low net-new yield.
  - `zapplyjobs/New-Grad-Data-Science-Positions` (913 jobs / 186 cos) — read in full;
    richest source. Carries a Visa column (`🏛 H-1B Co.` / `✅ Sponsor` / blank), noted
    per row (company-level signal, NOT a per-JD guarantee).
  - `jobright-ai/2026-Engineering-New-Grad` (1.58 MB) — read in full; calendar-dated.
    In-window target rows span **Jun 27 – Jul 4** only (older target rows aged off).
  - `jobright-ai/2026-Data-Analysis-New-Grad` — read in full, still **caps at "last ~7
    days" (Jun 28 – Jul 4)**; 30-day depth unavailable (same as prior runs).
- **NOT covered / blocked — UNCHANGED structural blockers:**
  - **Individual JD verification — ALL still blocked.** `curl` to greenhouse/ashby/workday
    = **HTTP 000 (CONNECT denied by egress policy)**; `WebFetch` to greenhouse = **403**.
    Could not read a single JD body → EVERY visa bucket is inferred from company type +
    role (+ zapply's H-1B column where present), NOT JD text. Every "verify" must be opened
    manually. Seniority for any role not explicitly labeled entry/junior/associate/"I"/"1"
    is **unverified** and flagged.
  - **Community boards — HN STILL unreadable.** The **July 2026 "Ask HN: Who is hiring?"
    thread is LIVE: id `48747976`** (June was `48357725`). All four machine-read paths
    403'd: `hn.algolia.com/api/v1/search`, `hn.algolia.com/api/v1/items/48747976`,
    `news.ycombinator.com/item?id=48747976`, `hnrss.org/item?id=48747976`. WebSearch
    confirmed the thread exists but returned only aggregator landing pages
    (Glassdoor/Indeed/Wellfound/BuiltIn/ZipRecruiter) with **no per-post direct links**.
    → Nothing from HN logged. Reddit still hard-blocked.
  - LinkedIn / Indeed / Glassdoor / Wellfound / Built In: only aggregator landing pages,
    no per-posting dates or stable direct links — nothing logged. No founder/recruiter
    post with a stable direct link surfaced.
- **Recency basis:** jobright rows = calendar dates (Jun 27 – Jul 4). speedyapply = "age"
  field vs Jul 4 refresh. zapplyjobs minute/hour stamps ("13m","2h") are scraper
  **first-seen** stamps, NOT post dates → flagged recency-unverified.

### Tier 1 — Hot & strong fit (net-new only)
_Entry-labeled + exact-target-title, recent, non-defense, non-FAANG. Visa inferred (JDs 403/000)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Giga | AI startup (voice/agent infra); early/growth | Forward Deployed Engineer I/II | https://jobright.ai/jobs/info/6a2c669ed3ec94183f4bcafa | Jul 4 (0d) | Silent, small startup — likely OK | **"Forward Deployed Engineer I/II" = exact target title with an explicit entry rung**, commercial (not defense); SF; gap: FDE expects some customer-facing polish | jobright ENG |
| Penumbra | Medical-device (neuro/vascular) w/ software; large public | Associate Forward Deployed Engineer | https://jobright.ai/jobs/info/6a484dfc971cd25b06f940b3 | Jul 3 (1d) | Silent, larger company — **verify** | **Explicit "Associate" FDE** = entry rung of a bullseye target title; Alameda CA; gap: med-device domain + large-co policy | jobright ENG |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Snowflake | Data-cloud platform; large public | Analytics Engineer | https://jobs.ashbyhq.com/snowflake/41d8e346-2919-40bf-b5f3-22e3b34ed34c/application | "3d" first-seen (≈Jul 1) | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | **Analytics Engineer exact target title** (distinct from the already-logged Snowflake FDE roles); Menlo Park; dbt/SQL fit; gap: seniority unverified | zapplyjobs |
| CoreWeave | AI/GPU cloud infrastructure; large public (non-FAANG) | Data Scientist | https://coreweave.com/careers/job?4694223006&board=coreweave&gh_jid=4694223006 | "1d" first-seen (≈Jul 3) | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | DS at a fast-growing AI-infra co (distinct from the "SWE Inference AI/ML" role logged 07-03); NYC; analytics/ML fit; gap: seniority unverified | zapplyjobs |
| Torc Robotics | Autonomous-trucking (Daimler Truck); growth-stage | Software Engineer, I – Data Engineering | https://jobright.ai/jobs/info/6a3e6a5178237a036d5e3e86 | Jul 4 (0d) | Silent, larger company — **verify** | **Explicit "I" entry** Data-Engineering SWE; Ann Arbor MI; dbt/SQL/Airflow fit; commercial (not defense); gap: AV domain | jobright ENG |
| CNN (Warner Bros. Discovery) | Media/news; large public (non-FAANG) | Machine Learning Engineer I | https://jobright.ai/jobs/info/6a0e3cf483d71442898176dc | Jul 3 (1d) | Silent, larger company — **verify** | **Explicit "I" entry** ML Engineer; NYC; applied-ML fit; gap: media domain + large-co policy | jobright ENG |
| Becton Dickinson (BD) | Medical-device / diagnostics; large public (~70k) | Commercial Analytics Engineer (Go-To-Market / Business Decision Intelligence) | https://jobright.ai/jobs/info/6a48d667971cd25b06f94b37 (ATS: https://bdx.wd1.myworkdayjobs.com/EXTERNAL_CAREER_SITE_USA/job/USA-NJ---Franklin-Lakes/Commercial-Analytics-Engineer---Go-To-Market-Analytics_R-548948-1) | Jul 3–4 (0–1d) | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | **Analytics Engineer target title**; Franklin Lakes NJ; SQL/BI fit; gap: seniority unverified, med-device domain | jobright DA + zapplyjobs |
| Commonfund | Nonprofit-focused asset manager; mid-large | AI/ML Development Analyst | https://jobright.ai/jobs/info/6a2484edd46c0f799608720c | Jul 3 (1d) | Silent, mid-large — verify | Entry-flavored "AI/ML Development Analyst"; Norwalk CT; applied-ML+analytics fit; gap: analyst-leaning, finance domain | jobright ENG |
| Nanonets | Document-AI / IDP startup; growth-stage | Forward Deployed Engineer | https://jobright.ai/jobs/info/6a4885fa971cd25b06f944f6 | Jul 3 (1d) | Silent, growth startup — likely OK | **FDE target title** at a doc-AI/LLM startup (strong stack fit); Palo Alto; gap: seniority unverified | jobright ENG |
| Upstart | AI-lending fintech; large public | Data Analyst, Home Lending (HMDA), Remote US | https://careers.upstart.com/jobs?gh_jid=8038452 | "4d" first-seen (≈Jun 30) | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | **Remote** Data-Analyst at an AI-first fintech; SQL/BI fit; gap: HMDA/lending-compliance niche, seniority unverified | zapplyjobs |
| Eversource Energy | Electric/gas utility; large public | IT Associate Data Analyst | https://eversource.wd1.myworkdayjobs.com/ExternalSite/job/Westwood-MA/IT-Associate-Data-Analyst_R-030512 | "2h" first-seen (recency-unverified) | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | **Explicit "Associate" entry** DA; Westwood MA; SQL/BI fit; gap: utility-IT domain, recency is a scraper stamp | zapplyjobs |

### Tier 3 — Long shots / needs verification / seniority or domain risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| PayPal | Payments fintech; large public (non-FAANG) | Machine Learning Engineer | https://jobright.ai/jobs/info/6a079994403fc339507e6589 | Jul 2 (2d) | Silent, larger company — **verify** | ML-Engineer fit but **no entry marker → likely mid+**; Chicago | jobright ENG |
| Bot Auto | Autonomous-trucking startup; growth | Machine Learning / Deep Learning Engineer | https://job-boards.greenhouse.io/botauto/jobs/5290395008 | "1d" first-seen (≈Jul 3, Spon) | Silent, growth startup — likely OK | ML/DL Engineer, **Houston TX or SF**; applied-ML fit; gap: seniority unverified, AV domain | zapplyjobs |
| Ludo Robotics | Robotics/AI startup; early | ML/AI Engineer | https://jobright.ai/jobs/info/69ba0cac06c1ba00c54c2c35 | Jul 1 (3d) | Silent, small startup — likely OK | ML/AI-Engineer title at a robotics startup; SF; gap: seniority unverified, tiny co | jobright ENG |
| Rolls-Royce | Aerospace/defense propulsion; large | Junior Machine Learning Engineer | https://jobright.ai/jobs/info/6a46d7908204a812e98ca303 | Jul 2 (2d) | **Likely restricted** — aerospace/defense → export-control/US-person plausible | Explicit "Junior" MLE (appealing), Indianapolis, but defense-adjacent export-control risk | jobright ENG |
| iSpot | TV-ad measurement analytics; mid-size | Research Data Scientist 1 | https://jobright.ai/jobs/info/6a16550b1935fa61b3c70d1f | Jul 3 (1d) | Silent, mid-size — verify | Entry "1" DS (research-titled), Bellevue WA; measurement-analytics fit; gap: research-leaning | jobright DA |
| Xometry | On-demand manufacturing marketplace; mid-large public | Analytics Engineer II | https://job-boards.greenhouse.io/xometry/jobs/5179344007 | "1d" first-seen (≈Jul 3, Spon) | Silent, larger company — **verify** | Analytics-Engineer target title, Waltham MA, BUT **"II" likely wants ~2 yrs** | zapplyjobs |
| MassMutual | Life insurance; large mutual | Quantitative Developer | https://jobright.ai/jobs/info/6a46166f3dbab558e29a38c5 | Jul 3 (1d) | Silent, larger company — **verify** | Quant-developer (non-trading-floor, insurance) — Quant-Analyst-adjacent target; NYC; gap: seniority unverified | jobright DA |
| Netrolynx AI | Small AI services co (opaque); small | Data Analyst | https://jobright.ai/jobs/info/6a4917065d7b097d2df3ac21 | Jul 4 (0d) | Unclear — **verify** | Data-Analyst title at an opaque small AI co, US-remote; verify legitimacy/scope before effort | jobright DA |

### Recency-unverified (net-new; in-window per zapply scraper first-seen stamp; JD 403)
| Company | Role | Direct link | Note |
|---|---|---|---|
| ResMed | Data Engineer | https://resmed.wd3.myworkdayjobs.com/ResMed_External_Careers/job/San-Diego-CA-United-States/Data-Engineer_JR_052285 | "4d" first-seen; San Diego med-device; seniority unverified |
| Nissan | Data Engineer | https://alliance.wd3.myworkdayjobs.com/nissanjobs/job/Franklin-Tennessee---United-States-of-America/Data-Engineer_R00205289-1 | "5d" first-seen; Franklin TN; seniority unverified |

### Community / informal leads
_**Nothing logged.** July 2026 HN "Who is hiring?" thread (id `48747976`) is LIVE but 403'd
on all four machine-read paths; WebSearch returned only aggregator landing pages with no
per-post links. No founder/recruiter post with a stable direct link surfaced. Same blocker
as all prior runs._

### Excluded (net-new sightings this run, logged so future runs don't re-surface)
- **FAANG-tier (referral track):** Amazon/AWS (Applied Scientist II, Data Engineer ASAT/Ads, Data Scientist II MOI), Meta (Data Engineer Product Analytics Univ Grad), Google (AI Research Scientist Applied AI), TikTok/ByteDance (many ML/Applied-Scientist graduate rows), Roblox (SWE Data Engineering — non-FAANG but seniority unverified).
- **Defense / federal / clearance / export-control (US-person near-certain):** SpaceX (AI Engineer Special Programs "Top Secret", Platform Infra Special Programs, FDE Mission Systems Starshield, ML Surrogate Modeling), Innovative Defense Technologies (Associate AI Engineer), Booz Allen (Data Scientist ×many, AI Engineer, AI/ML Engineer, AWS Streaming DE, DE Fort Meade/Honolulu), CACI (Data Scientist/SWE ×several, DE Denver/Kafka, Data Analyst Chantilly), KBR (Data Scientist I/II, TAGM DE Redstone), Leidos (Data Scientist McLean), GDIT (Data Scientist Mid Fort Bragg), RTX (Data Scientist "Top Secret" Plano), Guidehouse (Data Scientist Arlington), Anduril (Security/Product DE), Accenture Federal (Data Analyst "Secret"), Radiance/Noblis (Data Analyst), Blue Origin (BI Analyst II).
- **Non-US geography (F-1 OPT is US-only):** Connor Clark & Lunn / NumerixS / Canadian Chamber / mthree / Flight Centre (Canada), Caterpillar (Peterborough UK), Islington Council / Xantium (UK), Thumbtack (Remote Ontario).
- **Trading-floor quant / PhD-required (profile wants non-trading-floor):** The Voleon Group (DS — systematic hedge fund), Two Sigma / Susquehanna (SIG) / IMC Trading / Edgehog / Virtu Financial (Quant Researcher/Trader).
- **Senior / II+ / intern / co-op / research-lab:** NVIDIA (Applied ML Circuit Design NCG, Research Scientist Gen-AI NCG, Document-AI DE), Nokia (Compliance DS Co-op), John Deere (Part-Time Student DE), Kaiser Permanente (R/Python Programmer — clinical), HPE (DS / DS-Agentic-AI), Intel/Cisco/Comcast/Honeywell/J&J (ML/DS — seniority unverified mid+), Federal Reserve (ML Research Assistant), D.E. Shaw (Applied AI Engineer / ML Researcher — quant firm high bar).
- **Already logged in 06-29/07-03 (dropped as exact repeats):** see the ⚠️ concurrency note above for the full list (Affirm, MyAdvice, Together AI, Scopely, DataVisor, AssetMark, NBCUniversal, Target, Simulmedia, NFI, CRISP DC, Phenom, Amigo, Taktile, Reynolds, Chime, iFIT, Billtrust, Providence, Steve Madden, Sieve, MeritFirst, Stripe, SWBC, BMW, xAI, Scale AI, Contoro, Motorola, The Nuclear Company, Tata Consultancy, Clear Investment, Centerfield, VSP Vision, Ericsson).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Forward Deployed Engineer I/II" (Giga) / "Associate Forward Deployed Engineer" (Penumbra)** — the FDE target has **explicit entry rungs at commercial (non-defense) employers**; add "Associate/I/II FDE" as first-class entry keywords (reinforces the same finding from the 07-03 run's Monte Carlo/Sieve/Taktile FDE sightings).
- **"AI/ML Development Analyst" (Commonfund)** — applied-ML work behind an "Analyst" label at an asset manager.
- **"Commercial Analytics Engineer" (BD)** — Analytics-Engineer target title with a go-to-market/BI flavor.
- **TX geo net still worth keeping:** Bot Auto (Houston/SF); prior-run TX rows (MeritFirst/Contoro Austin, Hunt Oil Dallas) already logged.

### TODO for next (daily) run
- **CONCURRENCY:** multiple backfills are now landing on `main` within days of each other
  (06-25, 06-29, 07-03, 07-04). Always `git fetch origin main` and read the LATEST log
  before de-duping — a stale local checkout caused most of this run's raw hits to be repeats.
- **Keep curl + local Python parse, NOT WebFetch, for the trackers** (worked again).
- **Community:** July HN thread id `48747976`; all machine-read paths still 403/000. #1
  unsolved community gap. Reddit still hard-blocked.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/ashby/workday 403
  (WebFetch) / 000 (curl egress-denied). All visa buckets inferred; zapply's H-1B column
  is the only per-company signal.
- **speedyapply NEW_GRAD_USA is going stale** (50–110d-dominated) — lean on zapply + jobright ENG.

---

## Run: 2026-07-05 17:14 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-05, 30-day
window (~Jun 5 – Jul 5). Future daily runs should keep using 24h and treat everything
below as already-seen. Read `leads_log.md` in full first and de-duped against ALL nine
prior runs — **including yesterday's 07-04 backfill and the 07-03 backfill, which used
this same 30-day window and the same sources one day apart.** As a result the large
majority of what this run's trackers surfaced was already logged; **only genuinely
net-new leads (not in any prior run) appear below** — a deliberately short, honest list
rather than a padded one re-surfacing yesterday's rows.

**Coverage summary (what was covered fully / partially / not at all):**
- **FULLY COVERED (curl'd raw markdown from `raw.githubusercontent.com`, HTTP 200, parsed
  locally with Python — the proven method; NOT WebFetch):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (78 KB, 246 positions) — read in
    full. **Continuing to go stale** (age distribution dominated by 20–70d rows); low net-new
    yield, ~2 net-new after de-dup.
  - `zapplyjobs/New-Grad-Data-Science-Positions` (85 KB, 902 jobs / 183 cos) — read in full;
    richest source. Carries a Visa column (`🏛 H-1B Co.` / `✅ Sponsor` / blank) = **company-level**
    sponsorship signal (generally OPT-friendly), NOT a per-JD guarantee. ~79 target-title rows
    after filtering, most already-logged / FAANG / defense / senior / research / intern.
  - `jobright-ai/2026-Engineering-New-Grad` (1.59 MB) — read in full; calendar-dated. In-window
    target rows span **Jun 29 – Jul 05** (older target rows have aged off the visible list).
  - `jobright-ai/2026-Data-Analysis-New-Grad` (60 KB) — read in full, still **caps at "last ~7
    days" (Jun 29 – Jul 05)** per its capacity constraint; 30-day depth unavailable (same cap
    every prior run).
- **PARTIALLY COVERED (WebSearch works, but underlying pages 403 so bodies unverified):**
  - **YC Work-at-a-Startup** — `WebSearch` over `site:ycombinator.com/companies … jobs` returns
    real direct `ycombinator.com/companies/.../jobs/` URLs (the one reliable community channel).
    JD pages themselves 403, so seniority / exact post date / visa language are UNVERIFIED. Fresh
    net-new FDE cluster logged in the Community section.
  - **HN July 2026 mirrors** — `WebSearch` over the mirrors surfaced *named* companies this run
    (Prior Labs, Puntt AI, August Health, Tenera, Prolific) but **no per-post direct links**; see
    the HN note below.
- **NOT COVERED / BLOCKED (unchanged structural blockers, re-confirmed this run):**
  - **Individual JD verification — ALL still blocked.** `WebFetch` to greenhouse (NewsBreak JD)
    = **403**; every prior run's greenhouse/ashby/workday/oracle/smartrecruiters = 403/000. **No
    JD body read** → EVERY visa bucket below is inferred from company type + role (+ zapply's
    H-1B column where present), NOT JD text. Every "verify" must be opened manually. Seniority
    for any role not explicitly labeled entry/junior/associate/"I"/"1"/new-grad/program is
    **unverified** and flagged inline.
  - **HN "Ask HN: Who is hiring? (July 2026)" thread `48747976` — LIVE but every machine-read
    path 403'd AGAIN:** `hn.algolia.com/api/v1/items/48747976` = **403**; `hnhiring.com/search`
    = **403**; `nchelluri.github.io/hnjobs/` = **403**. Companion "Who wants to be hired?" =
    `48747975`. `WebSearch`-over-mirrors named a few cos (Prior Labs FDE-ML — likely EU/Freiburg;
    Puntt AI — see Community; August Health — Applied-AI, but its only open AI role is *Senior*;
    Tenera — new-grads-welcome but likely EU construction-tech; Prolific — AI Solutions Eng, UK)
    with **no stable per-post direct links** → no *additional* US entry-level HN lead could be
    logged with a real link. This remains the #1 un-mined community gap.
  - **Reddit / Discord / Slack** — not machine-readable (hard-blocked every prior run). No active
    datable "who's hiring" thread surfaced with per-post links.
  - **LinkedIn / Indeed / Glassdoor / Wellfound / Built In** — only aggregator landing pages, no
    per-posting dates or stable direct links → nothing logged. No founder/recruiter post with a
    stable direct link surfaced this run.
- **Recency basis:** jobright rows = calendar dates (Jun 29 – Jul 05, used directly). speedyapply
  = "age" field vs the Jul-5 refresh (reliable to the day). **zapplyjobs minute/hour/day stamps
  ("14m", "1h", "3d"–"6d") are scraper FIRST-SEEN stamps, NOT confirmed post dates** — but for a
  30-DAY window even a "6d first-seen" comfortably falls inside the window, so zapply day-stamped
  net-new rows are tiered here (with the first-seen caveat noted), and only minute/hour-stamped
  ones are parked in Recency-unverified.
- **De-duped OUT as already logged** (surfaced again this run, NOT repeated below): NewsBreak
  Applied AI Eng, Quantifind Assoc DS, Bank of America Client-Quant-Analyst-I / Associate-Quant,
  Jerry Assoc DS (new NY/Remote ashby links noted but company+role logged 06-20+), Scopely Assoc
  DS, Esri DS I, PTC Jr DA/Analytics Eng, iSpot Research DS 1, BD Commercial Analytics Eng,
  UST + UST HealthProof Assoc DE, Tata Consultancy Jr AI/ML + Jr DE, CNN MLE I, AssetMark Assoc DE,
  Phenom Assoc DE, XiFin Assoc MLE, The Nuclear Company AI Eng 1, Innodata GenAI Associate, CBTS
  Jr DE, MeritFirst AI Eng, Simulmedia GenAI Analyst, Motorola AI Solutions Dev, Amigo Applied AI
  Eng, Reynolds AI Solutions Analyst, PayPal MLE, Together AI Analytics Eng, iFIT Jr Salesforce AI
  Eng, Unity MLE, CVS Health DE, Voleon DS, WaFd BI, Symbotic DA, HPE DS, Home Depot Assoc DS
  (new req), Labcorp Assoc DS, Truist DS I, SBT Global Jr DA, Gen Digital MLE I.

### Tier 1 — Hot & strong fit (net-new)
_Entry-labeled + low-visa-risk + on-target-title + in-window. Visa inferred (JDs all 403/000)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Hays Electrical Services | Electrical contracting / field-services firm; mid-size private | Data Analyst I | http://hayselectricalservices.applytojob.com/apply/gCUJCjoH7Z/Data-Analyst-I | ≈Jun 26 (speedy "9d") | Silent, small/mid — likely OK | **Explicit "I" entry + Houston, TX (in-state)**; clean Data-Analyst target with a small employer (low formal-immigration-policy risk); gap: ops/field-services analytics domain, not applied-AI | speedyapply Other |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Bank of America | Global bank; large public | Data Scientist I – Fraud Model Governance | https://ghr.wd1.myworkdayjobs.com/en-US/us-emplsv/job/Charlotte/Data-Scientist-I----Fraud-Model-Governance_26019387 | ≈Jun 10 (speedy "25d") | Silent, larger company — **verify** | **Explicit "I" entry** (distinct from prior BofA Client-Quant-Analyst-I / Associate-Quant rows); **fraud/anomaly modeling maps to candidate's anomaly-detection work**; Charlotte; gap: large-bank immigration policy | speedyapply Other |
| Traba | Labor-marketplace startup (light-industrial staffing); growth-stage | Software Engineer (Applied AI) | https://jobright.ai/jobs/info/6a427c0a6c326942b4e82ff3 | Jun 29 (jobright) | Silent, growth startup — likely OK | Applied-AI SWE at a fast-growing startup; NYC; ship-end-to-end fit; gap: SWE-leaning + seniority unverified | jobright ENG |
| Gravie | Health-benefits / insurance tech; growth-stage | Data Analyst | https://jobright.ai/jobs/info/6a2c1505fc06447490548170 | Jul 4 (jobright) | Silent, growth — likely OK | Data-Analyst target at a benefits-tech startup; Minneapolis; SQL/BI fit; gap: seniority unverified, benefits domain | jobright DA |
| University of Texas at Austin | Public R1 university; very large | Data Engineer I | https://utaustin.wd1.myworkdayjobs.com/UTstaff/job/AUSTIN-TX/Data-Engineer-I_R_00045134 | zapply "14m" first-seen (in 30-d window; recency = scraper stamp) | Likely OPT-friendly (universities are cap-exempt and routinely hire OPT) | **Explicit "I" entry + Austin, TX (in-state)**; dbt/SQL/ETL fit; gap: public-university IT domain; recency is a first-seen scraper stamp not a post date | zapplyjobs |
| GM Financial | Auto-finance arm of GM; large | Data Analyst 1 – Model Management | https://fa-exvu-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/2194 | zapply "14m" first-seen | Silent, larger company — **verify** | **Explicit "1" entry DA + "Model Management" (MLOps/model-governance-adjacent)**; Detroit; SQL/BI fit; gap: auto-finance domain, recency scraper stamp | zapplyjobs |
| Plaid | Fintech data-network / API platform; large private | Machine Learning Engineer (Payments Risk) | https://jobs.ashbyhq.com/plaid/50d40e3b-ed34-470d-b094-71e1555c6f1e/application | zapply "3d" first-seen | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | MLE at a strong fintech; SF; applied-ML fit; gap: seniority unverified, payments-risk niche | zapplyjobs |
| Mercor | AI data-labeling / talent-matching startup; growth-stage | Machine Learning Engineer, Marketplace | https://jobs.ashbyhq.com/mercor/7cee578f-799c-46ad-8951-cb0b724d619a/application | zapply "4d" first-seen | Silent, growth startup — likely OK | MLE at a hot AI-data startup; SF; applied-ML fit; gap: seniority unverified | zapplyjobs |

### Tier 3 — Long shots / needs verification / seniority or domain risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Rocket Companies (Quicken Loans) | Mortgage / fintech; large public | Machine Learning Engineer | https://quickenloans.wd5.myworkdayjobs.com/rocket_careers/job/Detroit-MI/Machine-Learning-Engineer_R-081566 | Jun 30 (jobright) / zapply "5d" | Silent, larger company — **verify** | ML-Engineer fit but **no entry marker → likely mid+**; Detroit (distinct from prior "Rocket Companies DA II") | jobright ENG + zapplyjobs |
| Lincoln Financial | Life insurance / annuities; large public | Specialist, Actuarial Data Engineer | https://jobright.ai/jobs/info/6a0cd5f04d9320363687c925 | Jul 2 (jobright) | Silent, larger company — **verify** | DE stack fit; Charlotte; gap: **"Specialist" seniority unclear** + actuarial domain | jobright ENG |
| TSMC | Semiconductor foundry; large public | Data Engineer | https://jobright.ai/jobs/info/6a4628104f64ba41dcb50dc4 | Jul 2 (jobright) | Silent, larger company — **verify** | DE fit; San Jose; gap: seniority unverified, semiconductor domain | jobright ENG |
| UnitedHealth Group | Health insurer / Optum; large public (non-FAANG) | Data Engineer | https://jobright.ai/jobs/info/6a46c7cf0dd56c76cc2fadb9 | Jun 29 (jobright) | Silent, larger company — **verify** | DE fit; Eden Prairie MN; gap: seniority unverified, healthcare domain | jobright ENG |
| ETAP Software | Electrical power-systems simulation software; mid-size | Power Systems AI/ML Engineer | https://jobright.ai/jobs/info/6a2376c3dedf78312c7ac4d7 | Jun 29 (jobright) | Silent, mid-size — verify | AI/ML title; Irvine CA; gap: **power-grid-simulation niche far from LLM/RAG**, seniority unverified | jobright ENG |
| Costco Wholesale | Big-box retail; large public (non-FAANG) | Data Analyst – Asset Reporting | https://jobright.ai/jobs/info/6a0ba07f4d93203636872ec5 | Jul 1 (jobright) | Silent, larger company — **verify** | DA target title; Issaquah/Seattle WA; gap: asset-reporting niche + seniority unverified | jobright DA |
| Core Specialty Insurance | Specialty P&C insurer; mid-large | Actuarial Data Analyst | https://jobright.ai/jobs/info/69f3d8ec461b9b613a624616 | Jul 4 (jobright) | Silent, larger company — **verify** | DA fit; Cincinnati; gap: actuarial-insurance niche, seniority unverified | jobright DA |
| Blue River Technology (John Deere) | Ag-robotics / computer vision; mid-size | CVML Engineer, See & Spray | https://jobright.ai/jobs/info/6a3b202306a4fd4b1fac072c | Jul 4 (jobright) | Silent, larger-parent — **verify** | Applied-CV/ML at ag-robotics; Remote-US; gap: **computer-vision focus vs LLM/RAG**, seniority unverified | jobright ENG |
| Rivian | EV maker; large public | Durability Data Analytics Engineer | https://jobright.ai/jobs/info/6a1ac3f2c2a87d6cd3e012aa | Jul 4 (jobright) | Silent, larger company — **verify** | Analytics-Engineer-adjacent; Irvine CA; gap: vehicle-durability-testing niche, seniority unverified | jobright DA |
| XPENG | EV / robotics (China-HQ, US R&D); large | Machine Learning Engineer, Robotics | https://jobright.ai/jobs/info/66ce760fcd91241dd6020b99 | Jun 30 (jobright) | Unclear — **verify** | ML title; Santa Clara; gap: robotics focus, **China-HQ export/policy uncertainty**, seniority unverified | jobright ENG |
| JPMorgan Chase | Global bank; large public | Data Engineer (Multiple Positions) | https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/210762627 | zapply "5d" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | DE at scale + **Plano, TX (in-state)**; dbt/SQL fit; gap: seniority unverified, big-bank policy, recency scraper stamp | zapplyjobs |
| Blueprint Technologies | Data / AI consultancy; mid-size | AI Engineer – Automation/Robotics | https://job-boards.greenhouse.io/bpcs/jobs/8037005 | zapply "5d" first-seen | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | AI-Engineer title; Redmond WA; gap: consultancy (may staff client accounts) + automation/robotics focus, seniority unverified | zapplyjobs |

### Recency-unverified (net-new; zapply first-seen minute/hour stamp — NOT a confirmed post date; JD 403)
| Company | Role | Direct link | Note |
|---|---|---|---|
| Micron Technology | Product Yield & Analytics (PYAi) Engineer | https://micron.wd1.myworkdayjobs.com/external/job/Boise-ID---Main-Site/Product-Yield---Analytics-PYAi-Engineer_JR99163-1 | Boise ID; 🏛 H-1B Co.; "5d" first-seen; semiconductor-yield analytics; seniority unverified |
| Vanguard | Data Analyst, Specialist | https://vanguard.wd5.myworkdayjobs.com/vanguard_external/job/Charlotte-NC/Data-Analyst--Specialist_176118-1 | Charlotte NC; 🏛 H-1B Co.; "4d"; "Specialist" seniority unclear |
| Crane Co. | Salesforce Data Analyst | https://cranecompany.wd5.myworkdayjobs.com/Careers/job/The-Woodlands-Texas/Salesforce-Data-Analyst_JR102045 | The Woodlands, TX (in-state); "4d"; Salesforce-CRM niche; Crane is industrial (some defense components → verify) |
| Schweitzer Engineering Laboratories | Data Engineer | https://selinc.wd1.myworkdayjobs.com/SEL/job/Washington---Pullman/Data-Engineer_2026-20940-1 | Pullman WA; 🏛 H-1B Co.; "1h"; power-grid-protection (critical-infra); seniority unverified |
| Coca-Cola | Data Scientist | https://coke.wd1.myworkdayjobs.com/coca-cola-careers/job/US---GA---Atlanta/Data-Scientist_R-139580 | Atlanta GA; "4d"; large CPG; seniority unverified |
| Dell Technologies | Consultant, Machine Learning & Knowledge | https://iawmqy.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/293104 | Round Rock, TX (in-state); 🏛 H-1B Co.; "3d"; "Consultant" seniority unclear |

### Community / informal leads (YC Work-at-a-Startup — real direct links; JD pages 403 → bodies unverified)
_All are YC seed/early startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying. Net-new only (StackAI, Luminai, Automat, Amigo, Model ML, Firstbase, DeepAware, Karumi, AfterQuery, Confido, Artisan, SpruceID, FurtherAI, Soff already logged in prior runs)._
- **Zymbly** — Forward Deployed Engineer (AI-native OS for airline operations / maintenance). https://www.ycombinator.com/companies/zymbly/jobs/ueWPYCh-forward-deployed-engineer
- **Bretton AI** — Forward Deployed Engineer (deploy & integrate the platform directly with customers). https://www.ycombinator.com/companies/bretton-ai/jobs/E8Bd0s3-forward-deployed-engineer
- **Cekura** — Forward Deployed Engineer (**US**) (voice-AI testing/observability; customer-facing). https://www.ycombinator.com/companies/cekura-ai/jobs/AiWwUxI-forward-deployed-engineer-us
- **Puntt AI** — Forward Deployed Engineer ($190k + equity; enterprise marketing-compliance AI agents; Danone/Nestlé/Kenvue live; SF hybrid) — **seniority-unverified**; its companion Applied-AI role is *Senior/Founding* → excluded. Careers via Wellfound: https://wellfound.com/company/punttai/jobs (surfaced from HN thread submission `48398390`).
- **EXCLUDED (seniority/geo):** August Health (only open AI role = *Senior* SWE-AI, Ashby), Avallon AI (*Founding* FDE Solutions Eng), Arist (*Founding* FDE), telli (FDE-AI — **Germany**), Prior Labs (FDE-ML from HN — likely **EU/Freiburg**), Prolific (AI Solutions Eng — **UK**), Anthropic / Palantir (FDE Applied AI — senior/clearance high bar; Anthropic not FAANG-tier but role skews senior).

### Excluded (net-new sightings this run, logged so future runs don't re-surface)
- **FAANG-tier / near-FAANG (referral track):** Tesla (Software ML Engineer), Snap (MLE Causal Inference L5), Reddit (MLE), Adobe (MLE), Intel (MLE), Cisco (MLE), NVIDIA (Data Engineer Document-AI Finance; Applied ML Circuit-Design NCG), TikTok/ByteDance (many ML/DE/DS graduate + intern rows), Zoom (MLE / AI-Engineer-Agent / Video-AI — non-FAANG but seniority-unverified mid+).
- **Defense / federal / clearance / export-control / space:** Boeing (Full-Stack DS Seattle, Experienced DS Herndon), Axiom Space (Enterprise DE Houston), Nasdaq (Investigative DS/AI Eng DC — regulatory/investigative), Radiance Technologies (DA Huntsville), Eagle Harbor LLC (Jr DA — Alaska-Native gov contractor), AST (BI Analyst Tacoma — near JBLM, gov-adjacent), CapTech Consulting (ML/DS Eng + DE, VA — consultancy may staff gov/client accounts).
- **Trading-floor quant / PhD-research (profile wants non-trading-floor, applied not research):** D.E. Shaw (ML Researcher; Applied AI Engineer — quant high bar), IMC Trading (Graduate ML Researcher), State Street (ML Quantitative Research Analyst), ASML (Physics-Informed ML Scientist), Hitachi (ML/CV Research Scientist), InterDigital (Research Engineer/Scientist Wireless+AI/ML).
- **Senior / II+ / intern / co-op / clinical / public-sector / niche-QA:** PwC (CTIO AI Eng — Experienced Associate), Novaflow / Swif.ai / 14.ai / Fresco (Summer-2026 interns — weak timing for a May-2026 grad), John Deere (Part-Time Student DE), Kaiser Permanente (R/Python Programmer — clinical), Johnson & Johnson (DS + App Developer), Caterpillar (Python Dev/AI & Analytics Eng ×2, BI Analyst — seniority unverified), Symbotic (DA-Quality), Aptiv / RELX / Veolia / LG (QLIK/Meter/Material/Drug-content DA niches), Goldman Sachs (Compliance Assoc DE), Barclays (Compliance DS), JPMorgan (ML Center-of-Excellence — seniority unverified), Fiserv (10x Java/AI Eng), HPE (DS / Agentic-AI DS), plus Data-Analysis research/public-sector rows (Mass General Brigham, U-Rochester Advancement, Civic Nation, Sacramento Steps Forward, CA Correctional Health Care, Consumer Reports, Turning Point, Kroenke Sports contract).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Data Scientist I – Fraud Model Governance" (BofA) / "Data Analyst 1 – Model Management" (GM Financial)** — fraud/model-governance & model-management are **MLOps / anomaly-detection-adjacent** work hidden behind entry DS-I / DA-1 labels; add "model governance" / "model management" as search terms.
- **"Power Systems AI/ML Engineer" (ETAP) / "Durability Data Analytics Engineer" (Rivian) / "Product Yield & Analytics (PYAi) Engineer" (Micron)** — domain-specific "AI/Analytics Engineer" variants that a plain title search misses.
- **"CVML Engineer" (Blue River)** — computer-vision-ML variant of the ML-Engineer target.
- **YC "Forward Deployed Engineer" cluster keeps refilling** (Zymbly / Bretton AI / Cekura / Puntt this run) — `WebSearch` over `site:ycombinator.com/companies … jobs "Forward Deployed Engineer"` remains the single most productive community channel; run it every pass. The YC intern search (`"Machine Learning Engineer Intern Summer 2026"`) is NOT useful for a May-2026 grad.
- **TX geo net (in-state, worth prioritizing):** Hays Electrical (Houston), UT Austin (Austin), JPMorgan (Plano), Crane Co. (The Woodlands), Dell (Round Rock) surfaced this run.

### TODO for next (daily) run
- **CONCURRENCY:** backfills are landing on `main` within a day of each other (07-03, 07-04, 07-05).
  Always `git fetch origin main` and read the LATEST log before de-duping — one-day-apart 30-day
  backfills over the same sources are ~90% overlap, so expect a short net-new list and don't pad it.
- **Sources going stale:** speedyapply NEW_GRAD_USA is now 20–70d-dominated (low net-new). Lean on
  **zapply + jobright ENG** (jobright DA still caps at ~7 days). Keep curl + local Python parse.
- **HN July thread `48747976`** still 403 on every machine-read path (Algolia items / hnhiring /
  nchelluri). WebSearch-over-mirrors now surfaces company *names* but no per-post links — a readable
  path (or converting HN mentions to careers-page links via targeted WebSearch, as done this run for
  August Health / Puntt) is the highest-value unsolved community item. Reddit still hard-blocked.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/ashby/workday/oracle 403
  (WebFetch) / 000 (curl egress-denied). All visa buckets inferred; zapply's H-1B/Sponsor column is
  the only per-company signal.

---

---

## Run: 2026-07-06 17:20 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-06, 30-day
window (~Jun 6 – Jul 6). Future daily runs should keep using 24h and treat everything
below as already-seen. Read `leads_log.md` in full first and de-duped against ALL ten
prior runs — **including the 07-03, 07-04 and 07-05 backfills, which used this same
30-day window and the same sources within days of this one.** As expected for
same-window one-day-apart passes, the large majority of what the trackers surfaced was
already logged; **only genuinely net-new leads (not in any prior run) appear below** — a
deliberately short, honest list rather than a padded one re-surfacing prior rows.

**Coverage summary (what was covered fully / partially / not at all):**
- **FULLY COVERED (curl'd raw markdown from `raw.githubusercontent.com`, all HTTP 200,
  parsed locally with Python — the proven method; NOT WebFetch):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (78 KB, 232 target-parseable
    rows) — read in full. **Continuing to go stale** (age distribution dominated by
    10–110d rows; most in-window rows already logged). ~1 net-new after de-dup.
  - `zapplyjobs/New-Grad-Data-Science-Positions` (81 KB, 301 rows / 154 cos) — read in
    full; richest source. Carries a Visa column (`🏛 H-1B Co.` / `✅ Sponsor` / blank) =
    **company-level** sponsorship signal (generally OPT-friendly), NOT a per-JD guarantee.
    After target-title + entry + non-defense + non-FAANG + dedup filtering, nearly all
    remaining rows were defense/federal, senior, co-op, or already logged.
  - `jobright-ai/2026-Engineering-New-Grad` (1.55 MB, 6283 rows) — read in full;
    calendar-dated. In-window target rows span **Jun 30 – Jul 06**.
  - `jobright-ai/2026-Data-Analysis-New-Grad` (60 KB, 254 rows) — read in full, still
    **caps at "last ~7 days" (Jun 29 – Jul 06)** per its capacity constraint; 30-day depth
    unavailable (same cap every prior run).
  - `jobright-ai/2026-Business-Analyst-New-Grad` (15 KB, 53 rows) — read in full; no
    net-new in-window target rows after dedup.
- **PARTIALLY COVERED (WebSearch works; underlying JD pages 403 so bodies/seniority
  UNVERIFIED):**
  - **YC Work-at-a-Startup** — `WebSearch` over `site:ycombinator.com/companies … jobs`
    returned real direct `ycombinator.com/companies/.../jobs/` URLs (the one reliable
    community channel). Net-new FDE + Applied-AI cluster logged in the Community section.
    JD pages themselves 403, so seniority / exact post date / visa language are UNVERIFIED.
- **NOT COVERED / BLOCKED (unchanged structural blockers, re-confirmed this run):**
  - **Individual JD verification — ALL still blocked.** `curl` to greenhouse/ashby/
    workday/oracle/rippling/smartrecruiters = **HTTP 000 (CONNECT tunnel 403, egress
    policy)**; prior runs' `WebFetch` to the same = 403. **No JD body read** → EVERY visa
    bucket below is inferred from company type + role (+ zapply's H-1B column where
    present), NOT JD text. Every "verify" must be opened manually. Seniority for any role
    not explicitly labeled entry/junior/associate/"I"/"1"/new-grad is **unverified** and
    flagged inline.
  - **HN "Ask HN: Who is hiring? (July 2026)" thread `48747976` — LIVE but every
    machine-read path 403'd AGAIN** (re-tested this run): `hn.algolia.com/api/v1/items/
    48747976` = **000/403**, `hn.algolia.com/api/v1/search` = **000/403**,
    `nchelluri.github.io/hnjobs/` = **000/403**. Same blocker as every prior run. Nothing
    from HN logged. Remains the #1 un-mined community gap.
  - **Reddit / Discord / Slack** — not machine-readable (hard-blocked every prior run). No
    active datable "who's hiring" thread surfaced with per-post links.
  - **LinkedIn / Indeed / Glassdoor / Wellfound / Built In** — only aggregator landing
    pages, no per-posting dates or stable direct links → nothing logged. No founder/
    recruiter post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows = calendar dates (Jun 30 – Jul 06, used directly).
  speedyapply = "age" field vs the Jul-6 refresh. **zapplyjobs day-stamps ("3d"–"6d") are
  scraper FIRST-SEEN stamps, NOT confirmed post dates** — but for a 30-DAY window even a
  "6d first-seen" comfortably falls inside the window, so zapply day-stamped net-new rows
  are tiered here with the first-seen caveat noted.
- **De-duped OUT as already logged** (surfaced again this run, NOT repeated below): Gen
  Digital (MLE I), CNN (MLE I — Atlanta variant of the NYC role logged 07-04), Rocket
  Companies (MLE Detroit — logged 07-05), BD (Commercial Analytics Eng — new jobright id,
  same role logged 07-04), Core Specialty (Actuarial DA — Chicago variant of Cincinnati
  role logged 07-05), Pacific Medical Centers / Providence (Assoc BI Analyst), WaFd Bank
  (BI Analyst — logged 07-05), JPMorgan (DE Plano — same oracle link logged 07-05), HPE
  (DS — sighted/excluded 07-04 & 07-05; see note in Tier 3), AST (BI Analyst Tacoma —
  excluded 07-05).

### Tier 1 — Hot & strong fit (net-new)
_Entry-labeled + on-target-title + in-window + commercial (non-defense, non-FAANG). Visa inferred (JDs all 403/000)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Navistar (International Motors) | Commercial trucks / engines / buses manufacturer; large (~13k, TRATON/VW group), non-FAANG | Junior AI/ML Engineer | https://jobright.ai/jobs/info/6a4bb193c2d11a6a4667848d | Jul 06 (0d) | Silent, larger company — **verify** | **Explicit "Junior" + AI/ML-Engineer target title**, Lisle IL, commercial (non-defense); applied-ML at an industrial manufacturer maps to candidate's ship-real-systems profile; gap: automotive/manufacturing domain + large-co immigration policy unread | jobright ENG |
| Adelaide (Adelaide Metrics) | Attention-measurement ad-tech ("AU" metric; ~40% of Fortune-50 brands); growth-stage startup | Associate Data Scientist (Attention Metrics & Ad Tech, Remote US) | jobright: https://jobright.ai/jobs/info/6a4bbc804f64ba41dcb5cec5 · **direct ATS**: https://ats.rippling.com/adelaide/jobs/92517973-affd-4dfb-9536-3d1d200e898c | Jul 06 (0d) | Silent, growth startup — likely OK | **Remote-US + "Associate" DS** at an AI/measurement startup; JD = "train/iterate models, improve codebase & pipelines over hundreds of millions of data points/day" = squarely applied-DS/ML fit; gap: ATS title reads plain "Data Scientist" (seniority slightly ambiguous), ad-tech domain | jobright DA + company ATS |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| iHeartMedia | Broadcast radio / digital audio media; large public (non-FAANG) | Digital Data Analyst | San Antonio TX: https://jobright.ai/jobs/info/6a0b739c963f7a67d95cfe23 · NYC: https://jobright.ai/jobs/info/6a0b739b963f7a67d95cfe20 | Jul 02 (4d) | Silent, larger company — **verify** | **San Antonio, TX = in-state option**; DA target title; media/digital-analytics fit (SQL/BI); gap: no explicit entry marker → seniority unverified, media domain | jobright DA |
| A.P. Moller – Maersk | Global shipping / logistics; very large (non-FAANG) | Data Analyst | https://jobright.ai/jobs/info/6a470671971cd25b06f910b7 | Jul 02 (4d) | Silent, larger company — **verify** | DA target at a global logistics leader; Hopedale MA; SQL/BI + supply-chain-analytics fit; gap: seniority unverified, large-co policy | jobright DA |
| Fanatics | Sports-merchandise / licensed-goods e-commerce; large growth-stage (private, ~$30B val) | Data Scientist | https://jobright.ai/jobs/info/6a4b2d715d7b097d2df3cd5a | Jun 30 (6d) | Silent, larger/growth — **verify** | DS target at a fast-scaling commerce co; NYC; analytics/ML fit; gap: seniority unverified (no entry marker) | jobright DA |
| Gallup | Analytics / polling / workplace-consulting firm; mid-large private | Data Analyst | https://jobright.ai/jobs/info/6a4ab8cb3dbab558e29af3f0 | Jul 05 (1d) | Silent, mid-large — **verify** | DA target at a data-first research firm (people-analytics-adjacent — on the profile's target list); Omaha NE; SQL/BI/statistics fit; gap: seniority unverified | jobright DA |
| UST | IT services / digital-transformation firm; large | Associate Data Engineer | https://jobright.ai/jobs/info/6a444ca065e80d3c99f2c553 | Jul 04 (2d) | Silent, larger company — **verify** | **Explicit "Associate" DE + Frisco, TX (in-state)**; dbt/SQL/Airflow fit; **CAVEAT: UST DE variants (UST HealthProof / CyberProof Assoc DE) were logged in prior runs — this Frisco role has a distinct jobright id but may be the same req; verify it isn't a repeat before spending effort** | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority or domain risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| BMO (Bank of Montreal) | Commercial/retail bank (Canadian parent, US role); large | Data Engineer | https://bmo.wd3.myworkdayjobs.com/External/job/Chicago-IL-USA/Data-Engineer_R260019331 | zapply "3d" first-seen (≈Jul 3) | Silent, larger company — **verify** | DE stack fit; Chicago IL; gap: **no entry marker → seniority unverified**, big-bank immigration policy, recency is a scraper stamp | zapplyjobs |
| HPE (Hewlett Packard Enterprise) | Enterprise IT / hybrid-cloud / servers; large public (non-FAANG) | Data Scientist | https://hpe.wd5.myworkdayjobs.com/Jobsathpe/job/Spring-Texas-United-States-of-America/Data-Scientist_1207756-1 | zapply "4d" first-seen (≈Jul 2) | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | DS at scale + **Spring, TX (in-state)**; **CAVEAT: HPE DS was already sighted/excluded in the 07-04 & 07-05 runs — logged here only because it's an in-state TX option with a concrete link; likely not truly net-new**, seniority unverified | zapplyjobs |
| Thumbtack | Home-services marketplace; large growth-stage | Software Engineer, AI/ML Infrastructure (US-Based) | https://jobright.ai/jobs/info/6a0612556c07461fe171bec8 | Jul 05 (1d) | Silent, larger company — **verify** | AI/ML-infra SWE, Remote-US (distinct from the Remote-**Ontario** Thumbtack role excluded 07-04); gap: **no entry marker → likely mid+**, SWE/infra-leaning vs applied-GenAI | jobright ENG |
| Langan Engineering & Environmental Services | Civil/environmental engineering consultancy; mid-large | Environmental Data Analyst | https://jobright.ai/jobs/info/6a0d99e483d714428981101d | Jul 02 (4d) | Silent, larger company — **verify** | DA target title; NYC; SQL/BI fit; gap: environmental-data niche far from AI/RAG, seniority unverified | jobright ENG |
| Capstone Energy+ | Energy / power services; mid-size | Data Analyst | https://jobright.ai/jobs/info/6a35e4e8ce501060b5cf5fea | Jul 03 (3d) | Silent, mid-size — verify | DA target; Van Nuys CA; SQL/BI fit; gap: energy-ops niche, seniority unverified | jobright DA |
| Gotion Inc. | EV-battery manufacturer (China-linked parent, US plant); mid-large | Data Analyst | https://jobright.ai/jobs/info/6a273dc3ca77fd3096d2648d | Jul 03 (3d) | Unclear — **verify** | DA target; Manteno IL; gap: **China-parent → export/policy uncertainty**, manufacturing domain, seniority unverified | jobright DA |
| MRM (McCann/IPG) | Marketing / CRM agency; large (holding-co subsidiary) | Data Analyst | https://jobright.ai/jobs/info/6a297791d3ec8317fe13e24a | Jul 02 (4d) | Silent, larger company — **verify** | DA target; NYC; marketing-analytics fit; gap: agency (may staff client accounts), seniority unverified | jobright DA |
| Ascend Schools | K-12 charter-school network; mid-size nonprofit-adjacent | Data Analyst | https://jobright.ai/jobs/info/6a4b9814971cd25b06f97b81 | Jul 06 (0d) | Silent, mid-size — verify | DA target; Brooklyn NY; SQL/BI fit; gap: education domain, seniority unverified | jobright DA |
| AgileGrid Solutions | Small/opaque IT-services co; small | Data Scientist | https://jobright.ai/jobs/info/6a4baebf5d7b097d2df3dc0a | Jul 06 (0d) | Unclear — **verify** | DS title at an opaque small vendor, US-remote; **verify legitimacy/scope before effort** (staffing-shop risk) | jobright ENG |

### Community / informal leads (YC Work-at-a-Startup — real direct links; JD pages 403 → seniority/visa UNVERIFIED)
_All are YC seed/early startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying. Net-new only (StackAI, Luminai, Automat, Amigo, Model ML, Firstbase, DeepAware, Karumi, AfterQuery, Confido, Artisan, SpruceID, FurtherAI, Soff, Zymbly, Bretton AI, Cekura, Puntt already logged in prior runs)._
- **Maywood** — Applied AI Engineer (LLMs + intelligent agents for **code delivery / testing / deployment**). https://www.ycombinator.com/companies/maywood/jobs/DV7GBKh-applied-ai-engineer — **strongest community fit this run: directly maps to the candidate's fine-tuned code-review LLM flagship.** Seniority unverified.
- **HackerRank** — Forward Deployed Engineer (onsite customer-facing technical lead on engagements). https://www.ycombinator.com/companies/hackerrank/jobs/PUBbnNs-forward-deployed-engineer — established co; FDE target title; seniority unverified.
- **Nixo** — Forward Deployed Engineer (early AI startup). https://www.ycombinator.com/companies/nixo/jobs/nI0YNNA-forward-deployed-engineer — seniority unverified.
- **Aravolta** — Forward Deployed Engineer (customer-facing in complex **data-center** environments). https://www.ycombinator.com/companies/aravolta/jobs/F5owCzV-forward-deployed-engineer — seniority unverified.
- **Terrakotta** — Forward Deployed Engineer. https://www.ycombinator.com/companies/terrakotta/jobs/Wh899KZ-forward-deployed-engineer — seniority unverified.
- **EXCLUDED (seniority/geo/intern):** Retell AI (*Senior* FDE), Operon (*Founding* FDE), Saphira AI (*Founding* Applied-AI Eng), Weave (*Founding* AI Eng), Peakflo (FDE — **India/Remote**), Crustdata / Paragon / Dex / Great Question (Summer-2026 **interns** — weak timing for a May-2026 grad).

### Recency note
All tiered jobright rows carry calendar post dates (Jun 30 – Jul 06), comfortably inside the 30-day window. BMO/HPE carry zapply first-seen day-stamps (3–4d), also inside window but the stamp is scraper-first-seen, not a confirmed post date (flagged inline). No separate "Recency unverified" section needed this run — every net-new tiered lead is datable within the window.

### Excluded (net-new sightings this run, logged so future runs don't re-surface)
- **Defense / federal / clearance / space (US-person near-certain):** Clarity Innovations (DS Fort Bragg, DA MacDill AFB), Guidehouse (DS Arlington + DS Huntsville), Boeing (Full-Stack DS Seattle, Experienced DS Herndon), Noblis (DA Network Security, Atlantic City), Systems Planning & Analysis (Jr DS Alexandria), Eagle Harbor LLC (Jr DA — gov contractor), PLATEAU GRP (BI Analyst Assoc, Virginia Beach), Axiom Space (Enterprise DE, Houston — space).
- **FAANG-adjacent / large already-seen / senior:** Intel (MLE Santa Clara — seen prior runs), Cisco (MLE Seattle — seen prior runs), PwC (CTIO AI Eng — *Experienced Associate* = senior), Royal Bank of Canada (AI Engineer I NYC — RBC logged prior), Milwaukee Tool (MLE I — but 112d, outside window).
- **Trading-floor quant / high-bar research (profile wants non-trading-floor, applied not research):** D. E. Shaw (Applied AI Engineer — quant high bar), Brookhaven National Laboratory (Postdoc AI/ML), Senseye/Siemens (Research Data Analyst).
- **Non-US geography (F-1 OPT is US-only):** Baker Hughes (AI Engineer — Haryana, India), Canadian Chamber of Commerce (DS — Ottawa), Peakflo (FDE — India), TensorOps (Jr AI/ML — EU greenhouse).
- **Co-op / intern / clinical / public-sector / niche-QA:** Campbell Soup (DE Co-op + DE Agentic-AI/ML-Ops Co-op — both explicitly co-op), Volvo Group (BI — "Fall 2026" program), Beth Israel Lahey (Healthcare DA — clinical/OBGYN), Penn State (DS Hawaii — student-jobs board), Corning (QA DA), Aptiv (QLIK/Quality DA), RELX (Drug-Product-Content DA), Symbotic (DA-Quality), LG Electronics (Material DA), Veolia (Meter DA + DE), CapTech (DE AWS/Azure/GCP — consultancy may staff client accounts), plus DA public-sector/nonprofit rows (California Correctional Health Care, Sacramento Steps Forward, Civic Nation, Consumer Reports [limited-duration], Turning Point Community Programs, University of Rochester Advancement, Kroenke Sports [DS contract], Joslin Diabetes [DA — clinical], OneRail, Blackstone [DA-Associate PE/RE Tech — large PE, seniority unverified]).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"Junior AI/ML Engineer" at heavy-industry manufacturers (Navistar/International)** — applied-ML behind an explicit entry title at a commercial (non-defense) industrial employer; a plain "AI Engineer" search misses the "AI/ML Engineer" hyphenated variant.
- **"Digital Data Analyst" (iHeartMedia)** — media-analytics DA variant, often entry-level, that a bare "Data Analyst" search still catches but the "Digital" qualifier signals ad/audience-analytics.
- **Maywood's "Applied AI Engineer" for code-delivery/testing agents** — the single best community match to the candidate's fine-tuned **code-review LLM** flagship; worth prioritizing.
- **TX in-state net this run:** Navistar (Lisle IL — not TX, Midwest), iHeartMedia (San Antonio), UST (Frisco), HPE (Spring). San Antonio + Frisco + Spring are all Texas-metro options.

### TODO for next (daily) run
- **CONCURRENCY:** backfills continue landing on `main` within a day of each other (07-03 → 07-06). Always `git fetch origin main` and read the LATEST log before de-duping — same-window one-day-apart passes over the same sources are ~90% overlap; expect a short net-new list and don't pad it.
- **Sources going stale:** speedyapply NEW_GRAD_USA is now 10–110d-dominated (near-zero net-new). Lean on **zapply + jobright ENG** (jobright DA still caps at ~7 days; jobright BA thin). Keep curl + local Python parse, NOT WebFetch, for the trackers (worked again, all HTTP 200).
- **HN July thread `48747976`** still 403/000 on every machine-read path (Algolia items/search, nchelluri mirror) — re-confirmed this run. Highest-value unsolved community item; converting HN company *names* to careers-page links via targeted WebSearch remains the only workaround. Reddit/Discord still hard-blocked.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/ashby/workday/oracle/rippling/smartrecruiters = 403 (WebFetch) / 000 (curl egress-denied). All visa buckets inferred; zapply's H-1B/Sponsor column is the only per-company signal.
- **YC `site:ycombinator.com/companies … "Forward Deployed Engineer" / "Applied AI Engineer"`** remains the single most productive community channel — run both queries every pass. The FDE cluster keeps refilling (Maywood/HackerRank/Nixo/Aravolta/Terrakotta net-new this run).

---

## Run: 2026-07-07 17:06 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-07, 30-day
window (~Jun 7 – Jul 7). Future daily runs should keep using 24h and treat
everything below as already-seen. Read `leads_log.md` in full first and de-duped
against ALL eleven prior runs — **including the 07-03 → 07-06 backfills, which
used this same 30-day window and the same sources within days of this one.** As
expected for same-window one-day-apart passes, the large majority of what the
trackers surfaced was already logged; **only genuinely net-new leads (not in any
prior run) appear below** — a deliberately short, honest list, not a padded one.

**Coverage summary (fully / partially / not at all):**
- **FULLY COVERED (curl'd raw markdown from `raw.githubusercontent.com`, all HTTP
  200, parsed locally with Python — the proven method; NOT WebFetch):**
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (78 KB) — read in full.
    **Now effectively dead for net-new:** only **5** in-window (≤30d) target-title
    rows survived parsing and **all 5 were already logged/excluded → 0 net-new.**
    Age distribution is 20–110d-dominated. Recommend demoting to a spot-check.
  - `zapplyjobs/New-Grad-Data-Science-Positions` (80 KB, 296 parseable rows) —
    read in full; richest source again. Carries a Visa column (`🏛 H-1B Co.` /
    `✅ Sponsor` / blank) = **company-level** sponsorship signal (generally
    OPT-friendly), NOT a per-JD guarantee. 21 net-new-by-company after target +
    non-senior + non-defense + non-FAANG filtering; 6 tiered + 2 intern/co-op
    after manual review (rest were senior-II/trading-floor/gov/co-op/already-logged).
  - `jobright-ai/2026-Engineering-New-Grad` (1.50 MB, 6371 rows across ENG+DA+BA
    parsed) — read in full; calendar-dated. In-window target rows span **Jul 01
    – Jul 07**.
  - `jobright-ai/2026-Data-Analysis-New-Grad` (60 KB) — read in full, still
    **caps at "last ~7 days" (Jun 30 – Jul 07)** per its capacity constraint;
    30-day depth unavailable (same cap every prior run).
  - `jobright-ai/2026-Business-Analyst-New-Grad` (16 KB) — read in full; no
    net-new in-window target rows after dedup.
- **PARTIALLY COVERED (WebSearch works; underlying JD pages 403 → bodies /
  seniority / exact post date / visa language UNVERIFIED):**
  - **YC Work-at-a-Startup** — `WebSearch` over `site:ycombinator.com/companies …
    "Forward Deployed Engineer"` and `… "Applied AI Engineer"` returned real
    direct `ycombinator.com/companies/.../jobs/` URLs (the one reliable community
    channel). Net-new FDE + Applied-AI cluster logged in the Community section.
- **NOT COVERED / BLOCKED (unchanged structural blockers, re-confirmed this run):**
  - **Individual JD verification — ALL still blocked.** `curl` to greenhouse /
    ashby / workday / oracle / smartrecruiters / jobright = **HTTP 000 (egress
    tunnel denied)**; `WebFetch` to the same = **403**. **No JD body read** →
    EVERY visa bucket below is inferred from company type + role (+ zapply's H-1B
    column where present), NOT JD text. Every "verify" must be opened manually.
    Seniority for any role not explicitly labeled entry/junior/associate/"I"/"1"/
    new-grad is **unverified** and flagged inline.
  - **HN "Ask HN: Who is hiring? (July 2026)" thread `48747976` — LIVE but every
    machine-read path blocked AGAIN** (re-tested this run): `hn.algolia.com/api/v1/
    items/48747976` = **000 (curl) / 403 (WebFetch)**; `hn.algolia.com/api/v1/
    search` = **000**; `hnhiring.com/search` = **403**; `nchelluri.github.io/hnjobs`
    surfaced via WebSearch but not machine-readable. WebSearch-over-mirrors returned
    only **anonymous email-application FDE posts** (e.g. `mercedes@kinxshn.com`,
    `k@lunt.co`) with **no stable per-post direct links and no clear entry-level
    signal** → nothing loggable from HN. Remains the #1 un-mined community gap.
  - **Reddit / Discord / Slack** — not machine-readable (hard-blocked every prior
    run). No active datable "who's hiring" thread surfaced with per-post links.
  - **LinkedIn / Indeed / Glassdoor / Wellfound / Built In** — only aggregator
    landing pages, no per-posting dates or stable direct links → nothing logged.
    No founder/recruiter post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows = calendar dates (Jul 01 – Jul 07, used
  directly). speedyapply = "age" field (all in-window rows already logged).
  **zapplyjobs minute/hour/day stamps ("13m","20h","5d") are scraper FIRST-SEEN
  stamps, NOT confirmed post dates** — but for a 30-DAY window even a "6d
  first-seen" comfortably falls inside the window, so zapply day-stamped net-new
  rows are tiered here with the first-seen caveat noted. YC community rows have
  **no verifiable post date** (JD 403) → flagged recency-unverified.
- **De-duped OUT as already logged** (surfaced again this run, NOT repeated
  below): UST HealthProof (Assoc DE), Novartis (Scientific DE), SEL (Assoc SWE
  AI/ML), Capgemini (Jr DE ×3), NewsBreak (Applied AI Eng), Tata Consultancy (Jr
  DE), Unity (MLE ×2), CNN (MLE I — Atlanta), Together AI (Analytics Eng),
  MeritFirst (AI Eng ×2), AssetMark (Assoc DE), Lincoln Financial (Actuarial DE),
  iFIT (Jr Salesforce AI Eng), PayPal (MLE ×2 — Austin), Phenom (Assoc DE), XiFin
  (Assoc MLE), AMIGO (Applied AI Eng), Ludo Robotics (ML/AI Eng), BD (Commercial
  Analytics Eng), HPE (DS — Spring TX; incl. zapply "HPE University" dup), Esri
  (DS I), Quantifind (Assoc DS ×3), Rivian (Durability Analytics Eng), Civic
  Nation, CharterUP, MRM, Kroenke Sports, Veolia (Meter DA / DE), Costco (DA
  Asset Reporting), Harris (Facility DA), Turning Point (DA I), Core Specialty
  (Actuarial DA — Chicago variant logged 07-06).

### Tier 1 — Hot & strong fit (net-new)
_None this run clear the full bar (explicit-entry + on-target-title + in-window +
low-visa-risk + strong applied-AI fit + non-gov/non-niche). The genuinely
entry-labeled net-new rows are all Data-Analyst/DE at niche or public-sector
employers (Tier 2/3); the strongest applied-AI matches are YC startups with
unverified seniority (Community). Honest result of an 11th same-window pass — the
high-fit rows have all been logged in prior backfills._

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Raymond James Financial | Wealth-management / financial-services firm; large public (non-FAANG, non-trading-floor) | People Analytics Analyst – Qlik Sense (Remote) | https://raymondjames.wd1.myworkdayjobs.com/RaymondJamesCareers/job/Remote-Illinois---United-States/People-Analytics-Analyst---Qlik-Sense_R-0011894 | zapply "40m" first-seen (in-window; scraper stamp) | Silent, larger company — **verify** | **"People Analytics Analyst" = exact target-list title + Remote**; SQL/BI/Qlik fit; HR-analytics is on the profile's target list; gap: seniority unverified, Qlik-specific | zapplyjobs |
| Hinge Health | Digital MSK / physical-therapy health platform; large growth-stage (public) | Data Analyst (Remote US) | https://jobs.ashbyhq.com/hinge-health/7cc944a7-d01b-4700-a744-6ad846fcb966/application | zapply "20h" first-seen | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | **Remote-US DA at a health-tech co that sponsors**; SQL/BI + product-analytics fit; gap: seniority unverified, healthcare domain | zapplyjobs |
| Workday, Inc. | HR / finance enterprise SaaS; large public (non-FAANG) | People Analytics Analyst | https://workday.wd5.myworkdayjobs.com/Workday/job/USA-CA-Pleasanton/People-Analytics-Analyst_JR-0108449-1 | zapply "1d" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | **"People Analytics Analyst" target-list title** at an HR-software leader (people-analytics is exactly their product domain); Pleasanton CA; SQL/BI fit; gap: seniority unverified | zapplyjobs |
| Fidelity Investments | Financial-services / asset management; very large private (non-FAANG) | Data Engineer | https://fmr.wd1.myworkdayjobs.com/fidelitycareers/job/Westlake-TX/Data-Engineer_2124554-1 | zapply "27m" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | **Westlake, TX = in-state (DFW-metro)**; dbt/SQL/Airflow DE fit at a large sponsor; gap: no entry marker → seniority unverified, big-finance policy | zapplyjobs |
| Bloomerang | Nonprofit donor-management / fundraising CRM SaaS; mid-size (Indianapolis) | Associate Conversion Data Analyst (Remote US) | https://jobright.ai/jobs/info/6a4c607a6189f64e437f1dab | Jul 06 (jobright) | Silent, mid-size — likely OK | **Explicit "Associate" + Remote-US**; conversion/growth-analytics DA; SQL/BI fit; small-mid co = lower formal-immigration-policy risk; gap: SaaS-growth-analytics niche, not applied-AI | jobright DA |
| PrizePicks | Daily-fantasy-sports / gaming platform; growth-stage private | Data Engineer (Atlanta / Remote) | https://jobright.ai/jobs/info/6a4bd26dc2d11a6a46678cf8 | Jul 06 (jobright) | Silent, growth-stage — likely OK | DE at a fast-scaling consumer-gaming co; Atlanta-pref/Remote; dbt/SQL/Airflow fit; gap: no entry marker → seniority unverified | jobright ENG |
| Louisiana Economic Development | State economic-development agency (delivery / "Client Innovation Center"); public-sector | Associate Data Engineer – Client Innovation Center (Entry Level) | https://jobright.ai/jobs/info/6a4d13e10209ea6fd6850c04 | Jul 07 (jobright) | Silent, public-sector — **verify** (state agency may prefer work-auth w/o sponsorship) | **Explicit "Associate" + "Entry Level"**; Baton Rouge LA; DE stack fit; gap: state-government/delivery-center domain, public-sector roles sometimes restrict to citizens/PR — verify eligibility before effort | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority or domain risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Danaher | Life-sciences / diagnostics conglomerate; very large public (non-FAANG) | Data Analyst, Global Trade Compliance | https://jobright.ai/jobs/info/6a4cfdf235e45603c4bb21f3 | Jul 07 (jobright) | Silent, larger company — **verify** | DA target title; Washington DC; SQL/BI fit; gap: trade-compliance niche + no entry marker → seniority unverified + large-co policy | jobright DA |
| Hologic | Medical-device / women's-health diagnostics; large public | Business Intelligence Development Analyst | https://ebwb.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX/job/11925 | zapply "17h" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | **BI target title** (BI-Developer variant); Marlborough MA; SQL/BI fit; gap: med-device domain, seniority unverified | zapplyjobs |
| Bloom Energy | Clean-energy / solid-oxide fuel-cell manufacturer; large public | Equipment Maintenance Data Analyst | https://bloomenergy.wd1.myworkdayjobs.com/bloomenergycareers/job/Fremont-California/Equipment-Maintenance-Data-Analyst_JR-23323 | zapply "1d" first-seen | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | DA target title; Fremont CA; SQL/BI fit; gap: equipment-maintenance-ops niche (far from AI/RAG), seniority unverified | zapplyjobs |
| SCS Engineers | Environmental consulting / engineering firm; mid-large | Data Analyst | https://jobright.ai/jobs/info/6a4c16876189f64e437f114a | Jul 06 (jobright) | Silent, mid-large — verify | DA target; Atlanta GA; SQL/BI fit; gap: environmental-consulting niche far from applied-AI, seniority unverified | jobright DA |
| Petco | Pet-retail / Petco Love foundation arm; large public | Data Analyst (Petco Love) | https://jobright.ai/jobs/info/6a4c18914f64ba41dcb5e81e | Jul 06 (jobright) | Silent, larger company — verify | DA target; San Diego CA; SQL/BI fit; gap: nonprofit-foundation/retail niche, seniority unverified | jobright DA |
| Liberty University | Private Christian university; large (education) | Business Data Analyst I | https://jobright.ai/jobs/info/6a4c2f8b6189f64e437f1759 | Jul 06 (jobright) | Likely OPT-friendly (universities are cap-exempt & routinely hire OPT), **verify** | **Explicit "I" entry**; Lynchburg VA; SQL/BI fit; gap: higher-ed-IT domain (may have faith-statement/residency preferences — verify) | jobright DA |
| St. Louis County, MN | County government; public-sector | Data Analyst | https://jobright.ai/jobs/info/6a4d0bdac643fd23fed3b67e | Jul 06 (jobright) | **Likely restricted** — county-government roles commonly require citizenship/PR + residency | DA target; Duluth MN; SQL/BI fit but **public-sector work-auth restriction very plausible** → confirm F-1-OPT eligibility before any effort | jobright DA |
| McCorquodale Transfer, LLC | Small moving / relocation-logistics company; small | Data Analyst (100% onsite, no remote) | https://jobright.ai/jobs/info/6a3962fa6484fb75f2b312f5 | Jul 06 (jobright) | Silent, small — likely OK | DA target at a small logistics co; **onsite-only West Palm Beach FL** (no remote / relocation required); SQL/BI fit; gap: tiny employer, onsite-only, small-shop-analytics scope | jobright DA |

### Intern / Co-op (in-scope per this run's brief, but timing-flagged for a May-2026 grad → OPT starts Jul 13 2026)
_Prompt lists Intern/Contract as in-scope. These are the only net-new intern rows that aren't co-ops at already-logged employers. A **Fall-2026 internship conflicts with a new-grad FTE search** and would consume OPT time on an intern rung — listed for completeness, not recommended over FTE._

| Company | Role | Direct link | Posted | Visa | Note |
|---|---|---|---|---|---|
| Cloudflare | Data Engineer Intern (Fall 2026) | https://boards.greenhouse.io/cloudflare/jobs/8047201?gh_jid=8047201 | zapply "20h" first-seen | ✅ Sponsor | **Austin, TX (in-state)** + strong infra co; but Fall-2026 intern timing is off for a May-2026 grad on OPT |
| Eurofins | Business Intelligence Intern | https://jobs.smartrecruiters.com/Eurofins/744000131132249 | zapply "4w" first-seen | 🏛 H-1B Co. | Lancaster PA; bio-testing lab; intern rung + niche |

### Community / informal leads (YC Work-at-a-Startup — real direct links; JD pages 403 → seniority/visa/post-date UNVERIFIED)
_All are YC seed/early startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying. Net-new only (StackAI, Luminai, Automat, Amigo, Model ML, Firstbase, DeepAware, Karumi, AfterQuery, Confido, Artisan, SpruceID, FurtherAI, Soff, Zymbly, Bretton AI, Cekura, Puntt, Maywood, HackerRank, Nixo, Aravolta, Terrakotta, Peakflo already logged/excluded in prior runs)._
- **Delve** — Applied AI Engineer (AI-native compliance platform; "fastest-growing compliance company"). https://www.ycombinator.com/companies/delve/jobs/u6ggqYv-applied-ai-engineer — **strong fit: applied-AI + fast-growing SaaS.** Seniority unverified.
- **PermitFlow** — Applied AI Engineer (construction-permitting software; $31M Series A). https://www.ycombinator.com/companies/permitflow/jobs/W67Dl1F-applied-ai-engineer — Applied-AI target title, funded growth-stage. Seniority unverified.
- **Terra API** — AI Engineer (health / wearable-data API platform). https://www.ycombinator.com/companies/terra-api/jobs/0f5CP0r-ai-engineer — AI-Engineer target title; API/data-integration fit. Seniority unverified.
- **Gem** — AI Product Engineer (AI-first recruiting platform; $150k–260k+equity). https://www.ycombinator.com/companies/gem/jobs/4Uathaz-ai-product-engineer-san-francisco — Applied-AI-adjacent ("AI Product Engineer"); SF. Seniority unverified (comp range spans levels).
- **ClaimSorted** — Forward Deployed Engineer (insurtech; build/deliver onboarding systems for insurers). https://www.ycombinator.com/companies/claimsorted/jobs/8N1SLMl-forward-deployed-engineer — FDE target title at an insurtech startup. Seniority unverified.
- **Quindar** — Forward Deployed (Product) Engineer (satellite-operations software platform). https://www.ycombinator.com/companies/quindar/jobs/pfKZs3i-forward-deployed-engineer — FDE target title, BUT **satellite/space domain → possible ITAR/US-person requirement; verify before effort.** Seniority unverified.
- **EXCLUDED (seniority/geo/intern):** Paragon (Founding FDE + FDE Intern), Weave (FD Engineering *Manager*), Saphira AI (Founding Applied-AI, 5+ yrs), Bild AI (Founding Eng Applied-AI), Kastle (Founding Applied-AI), Peakflo (FDE — **India/Remote**).

### Excluded (net-new sightings this run, logged so future runs don't re-surface)
- **Defense / federal / clearance / gov (US-person near-certain):** Innovative Defense Technologies (Associate AI Engineer — Mount Laurel NJ + Arlington VA), Parsons (Data Analyst DC + AI/ML Engineer — **Aberdeen MD = Aberdeen Proving Ground**), Lentech (Junior Data Scientist — **Fort Meade MD**), California Correctional Health Care Services (Data Analyst / Research Data Analyst I — state corrections).
- **FAANG-tier / near-FAANG / trading-floor (referral or out-of-scope):** NVIDIA (Applied ML Engineer Circuit-Design NCG 2026 ×2), Tesla (AI Engineer — Optimus Whole-Body-Controls), **Jane Street (Machine Learning Engineer — prop-trading/quant, profile wants non-trading-floor)**, Centene (Data Scientist **II** — mid), Capital One (Data Analyst Associate — **2027 start, too far out**).
- **Research / clinical / public-sector / education / student-board:** Penn State (Data Scientist — Hawaii, student-jobs board), Beth Israel Lahey (Healthcare Data Analyst — OBGYN/clinical), Senseye/Siemens (Research Data Analyst), Ensign College (Student-Employee Data Analyst), Consumer Reports (Data Analyst — limited-duration), University of Rochester Advancement (Data Scientist), Corning (QA Data Analyst), Volvo Group (BI — Fall-2026 program), Danaher/Harris/etc. niche rows noted inline.
- **Co-op (explicitly co-op, weak timing for May-2026 grad):** Campbell Soup (Data Engineer DA&AI Co-Op, Data Engineer Operational-Support Co-op, Data Engineer Agentic-AI & ML-Ops Co-op, Agentic AI Engineer Co-Op ×2).

### Bonus — adjacent titles worth adding to the search vocabulary
- **"People Analytics Analyst" (Raymond James — Qlik Sense; Workday — Pleasanton)** — the profile's **People-Analytics / HR-Data-Analyst** target surfaces under this exact title at financial-services + HR-SaaS employers; add `"People Analytics Analyst"` (and the `Qlik Sense` qualifier) as a first-class search term — a bare "Data Analyst" search under-weights it.
- **"Associate Conversion Data Analyst" (Bloomerang)** — growth/conversion-analytics DA variant with an explicit entry rung.
- **"Business Intelligence Development Analyst" (Hologic)** — BI-Developer target variant behind a longer title.
- **"AI Product Engineer" (Gem)** — product-flavored Applied-AI title a plain "AI Engineer" search misses.
- **TX in-state net this run:** Fidelity (Westlake — DFW-metro), Cloudflare intern (Austin). PayPal/MeritFirst (Austin) + Tata (Plano) already logged.

### TODO for next (daily) run
- **CONCURRENCY:** this is the 6th backfill on `main` in ~5 days (07-03 → 07-07). Always
  `git fetch origin main` and read the LATEST log before de-duping — same-window
  one-day-apart passes over the same sources are now ~90%+ overlap; expect a short
  net-new list and DO NOT pad it. Tier 1 was legitimately empty this run.
- **Source health:** `speedyapply/NEW_GRAD_USA` is now effectively **dead for net-new**
  (0 this run; 20–110d-dominated) — demote to a quick spot-check. **`zapply` + `jobright
  ENG`** remain the only productive trackers (jobright DA caps at ~7 days; jobright BA
  thin). Keep **curl + local Python parse, NOT WebFetch**, for the trackers (all HTTP 200).
- **HN July thread `48747976`** still 000/403 on every machine-read path (Algolia
  items/search, hnhiring, nchelluri) — re-confirmed. WebSearch-over-mirrors now returns
  mostly **anonymous email-application posts** (no stable links). Highest-value unsolved
  community item; Reddit/Discord still hard-blocked.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/ashby/workday/
  oracle/smartrecruiters/jobright = 403 (WebFetch) / 000 (curl egress-denied). All visa
  buckets inferred; zapply's H-1B/Sponsor column is the only per-company signal.
- **YC `site:ycombinator.com/companies … "Forward Deployed Engineer" / "Applied AI
  Engineer"`** remains the single most productive community channel — run both queries
  every pass (net-new this run: Delve, PermitFlow, Terra API, Gem, ClaimSorted, Quindar).

## Run: 2026-07-08 17:11 (DEEP BACKFILL — 30 day window)

**THIS IS A ONE-TIME DEEP BACKFILL, NOT A DAILY PASS.** Run 2026-07-08, 30-day
window (~Jun 8 – Jul 8). Future daily runs should keep using 24h and treat
everything below as already-seen. Read `leads_log.md` in FULL first and de-duped
against ALL twelve prior runs — **including the 07-03 → 07-07 backfills, which
used this same 30-day window and the same sources within days of this one.** As
expected for a 7th same-window pass in ~6 days, the large majority of what the
trackers surfaced was already logged; **only genuinely net-new leads (not in any
prior run, by URL and by company/role) appear below** — a deliberately short,
honest list, not a padded one. Dedup was done programmatically (extracted all 369
prior URLs + 147 jobright IDs + all logged company names from the full log, then
filtered every candidate against them) AND by prose-mention grep for the shortlist.

**Coverage summary (fully / partially / not at all):**
- **FULLY COVERED (curl'd raw markdown from `raw.githubusercontent.com`, all HTTP
  200, parsed locally with Python — the proven method; NOT WebFetch):**
  - `zapplyjobs/New-Grad-Data-Science-Positions` (484 lines) — read in full;
    richest source again. Carries a Visa column (`🏛 H-1B Co.` / `✅ Sponsor` /
    blank) = **company-level** sponsorship signal (generally OPT-friendly), NOT a
    per-JD guarantee. 59 target-title/non-senior/in-window rows after parse; after
    non-defense + non-FAANG + dedup, ~4 net-new (Red Hat, Fastly + already-logged).
  - `jobright-ai/2026-Engineering-New-Grad` (`master` branch, 5298 lines) — read in
    full; calendar-dated. In-window target rows span **Jul 01 – Jul 08**. 55 parsed;
    most were TikTok/SpaceX/Tesla (FAANG-adjacent/senior) or already-logged.
  - `jobright-ai/2026-Data-Analysis-New-Grad` (`master`, 315 lines) — read in full,
    still **caps at "last ~7 days" (Jul 01 – Jul 08)** per its capacity constraint;
    30-day depth unavailable (same cap every prior run).
  - `jobright-ai/2026-Business-Analyst-New-Grad` (`master`, 114 lines) — read in
    full; **0** target-title in-window rows after dedup (thin, as every prior run).
  - `speedyapply/2026-AI-College-Jobs` → `NEW_GRAD_USA.md` (379 lines) — read in
    full. **No longer dead this run** — yielded the best net-new explicit-"I" entry
    rows (Uber DA I, Lurie Children's DE I, Snap Finance DA I, Flashpoint DE I,
    Handshake MLE I). 27 in-window (≤30d) target rows parsed; ~5 net-new after dedup.
    (Contrast 07-07 which found 0 — the age window rolled forward and surfaced fresh
    rows.) NOTE the two jobright ENG repos and BA repo are on `master`, not `main`
    (my first `main` fetch 404'd — flagged for future runs).
- **PARTIALLY COVERED (WebSearch works; underlying JD pages 403 → bodies /
  seniority / exact post date / visa language UNVERIFIED):**
  - **YC Work-at-a-Startup** — `WebSearch` over `site:ycombinator.com/companies …
    "Forward Deployed Engineer"` and `… "Applied AI Engineer"` returned real direct
    `ycombinator.com/companies/.../jobs/` URLs (the one reliable community channel,
    every run). Net-new FDE cluster logged in the Community section. The Applied-AI
    query returned **zero** net-new (all — Maywood, Model ML, Delve, PermitFlow,
    Firstbase, Artisan, + Founding-excluded Bild/Saphira/Kastle — already logged).
- **NOT COVERED / BLOCKED (unchanged structural blockers, re-confirmed this run):**
  - **Individual JD verification — ALL still blocked.** `curl` to greenhouse /
    ashby / workday / oracle / smartrecruiters / jobright = **HTTP 000 (egress
    tunnel denied)**; `WebFetch` to the same = **403** (every prior run). **No JD
    body read** → EVERY visa bucket below is inferred from company type + role (+
    zapply's H-1B column where present), NOT JD text. Every "verify" must be opened
    manually. Seniority for any role not explicitly labeled entry/junior/associate/
    "I"/"1"/new-grad is **unverified** and flagged inline.
  - **HN "Ask HN: Who is hiring? (July 2026)" thread `48747976`** — re-tested this
    run: `hn.algolia.com/api/v1/items/48747976` = **000**, `hn.algolia.com/api/v1/
    search` = **000** (egress-denied). Same blocker as every prior run. Nothing from
    HN logged. Remains the #1 un-mined community gap.
  - **Reddit / Discord / Slack** — not machine-readable (hard-blocked every prior
    run). No active datable "who's hiring" thread surfaced with per-post links.
  - **LinkedIn / Indeed / Glassdoor / Wellfound / Built In** — only aggregator
    landing pages, no per-posting dates or stable direct links → nothing logged. No
    founder/recruiter post with a stable direct link surfaced this run.
- **Recency basis:** jobright rows = calendar dates (Jul 01 – Jul 08, used
  directly). speedyapply = "age" field in days (17d/22d/9d/13d/1d) read against the
  Jul-8 refresh — treated as first-seen-age; all comfortably inside the 30-day
  window. zapply minute/hour stamps ("54m") are scraper FIRST-SEEN, not confirmed
  post dates, but inside window. YC community rows have **no verifiable post date**
  (JD 403) → flagged recency-unverified.
- **De-duped OUT as already logged** (surfaced again this run, NOT repeated below):
  UT Austin (Data Engineer I — logged 07-05), Nasdaq (Investigative DS/AI Eng —
  excluded 07-05), Gen Digital (MLE I), iFIT (Jr Salesforce AI Eng), Rolls-Royce
  (Jr MLE), Capgemini (Jr DE), UST / UST HealthProof (Assoc DE), Tata (Jr DE),
  NewsBreak (Applied AI Eng), Unity (MLE), CNN (MLE I Atlanta), Together AI
  (Analytics Eng), MeritFirst (AI Eng), Lincoln Financial (Actuarial DE), PayPal
  (MLE ×2 Austin), Phenom (Assoc DE), BD (Commercial Analytics Eng), HPE (DS),
  Travelers (DE I Richardson TX), GlobalFoundries (NCG DE), SBT Global (Jr DA),
  A-TEK (Health IT DA I), PTC (Jr DA/Analytics Eng), Vanguard/Elevance/State
  Street/ICF/Caterpillar/Blueprint/Volvo/AST/Core Specialty/Senseye/Civic
  Nation/CharterUP/Harris (all prior).

### Tier 1 — Hot & strong fit (net-new)
_Explicit-entry + on-target-title + in-window + commercial (non-defense, non-FAANG) + strong applied-AI/data fit. Visa inferred (JDs all 403/000)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Handshake | Early-career recruiting / campus-hiring marketplace; large growth-stage (private, ~$3.5B val) | Machine Learning Engineer I | https://jobs.ashbyhq.com/handshake/dd1fd4fc-6f6d-4a3d-8c54-dd91ed48dd70 | speedyapply 22d first-seen (≈Jun 16) | Silent, growth startup — likely OK | **Explicit "I" entry MLE at a growth-stage AI-invested product co** — the single strongest net-new applied-ML fit this run; SF; recsys/matching + LLM work maps to the candidate's ship-real-systems profile; gap: SF onsite, recsys-leaning vs RAG/LLM, seniority-verify (JD 403) | speedyapply |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403/000)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Uber | Ride-hail / delivery / mobility platform; very large public (non-FAANG, in scope) | Data Analyst I - Tech | https://www.uber.com/global/en/careers/list/160033 | speedyapply 17d first-seen (≈Jun 21) | Silent, larger company — **verify** | **Explicit "I" entry DA** ($173k/yr listed) at a large in-scope tech co; SF; SQL/analytics/experimentation fit; gap: large-co immigration policy unread, DA not applied-AI-eng | speedyapply |
| Snap Finance | Consumer point-of-sale lending / lease-to-own fintech; mid-large private | Data Analyst I | https://snapfinance.wd1.myworkdayjobs.com/en-US/snap_external_careers/job/Metro-9---West-Valley-City/Data-Analyst-I_R-2803 | speedyapply 9d first-seen (≈Jun 29) | Silent, mid-large — likely OK | **Explicit "I" entry DA** at a consumer-fintech; West Valley City UT; SQL/BI fit; gap: seniority-verify, DA-not-eng, fintech-analytics niche | speedyapply |
| Ann & Robert H. Lurie Children's Hospital of Chicago | Pediatric academic medical center; large (hospital, cap-exempt) | Data Engineer I | https://luriechildrens.wd1.myworkdayjobs.com/en-US/externalportal/job/Streeterville-Chicago-IL/Data-Engineer-I_JR2026-1951 | speedyapply 1d first-seen (≈Jul 7) | Likely OPT-friendly (hospitals/universities are cap-exempt & routinely hire OPT), **verify** | **Explicit "I" entry DE** at a cap-exempt employer (lower visa risk); Chicago IL; dbt/SQL/ETL fit; gap: healthcare-data domain, onsite | speedyapply |
| Flashpoint | Commercial cyber threat-intelligence / risk-data platform; mid-large private | Data Engineer I | https://jobs.ashbyhq.com/flashpoint.io/84e64d83-f0b2-43db-8151-94dc75f2c705 | speedyapply 13d first-seen (≈Jun 25) | Silent, mid-large — **verify** | **Explicit "I" entry DE + Remote-US**; dbt/SQL/Airflow fit; gap: threat-intel domain (commercial, not gov, but data-sensitive — verify no US-person clause), seniority-verify | speedyapply |
| Red Hat | Enterprise open-source software (IBM subsidiary); large (non-FAANG) | Machine Learning Engineer | https://redhat.wd5.myworkdayjobs.com/jobs/job/Boston/Machine-Learning-Engineer_R-058400 | zapply 54m first-seen (in-window; scraper stamp) | 🏛 H-1B Co. (zapply) → likely OPT-OK, **verify** | MLE target title at a major open-source shop; Boston; strong applied-ML/infra fit; gap: **no entry marker → seniority unverified**, large-co policy | zapplyjobs |
| Fastly | Edge-cloud / CDN / compute platform; large public (non-FAANG) | Data Engineer | https://www.fastly.com/about/jobs/apply?gh_jid=8048891 | zapply 54m first-seen (in-window; scraper stamp) | ✅ Sponsor (zapply) → likely OPT-OK, **verify** | DE target at an infra co that **explicitly sponsors**; SF; dbt/SQL/Airflow fit; gap: no entry marker → seniority unverified | zapplyjobs |
| Burford Capital | Litigation-finance / legal-asset investment firm; mid-large public | AI Engineer | https://jobright.ai/jobs/info/6a0a86c9a203b1052e44da9a | Jul 07 (jobright) | Silent, larger company — **verify** | **AI Engineer target title** at a finance firm building internal AI; NYC; applied-AI fit; gap: no entry marker → seniority unverified, onsite NYC, finance domain | jobright ENG |
| Astrana Health | Value-based / physician-network healthcare-delivery tech; large public (non-FAANG) | Forward Deployed Engineer | https://jobright.ai/jobs/info/6a4df512c643fd23fed3e387 | Jul 07 (jobright) | Silent, larger company — **verify** | **FDE target title** at a health-tech co; Monterey Park CA (hybrid); customer-facing deploy fit; gap: no entry marker → seniority unverified, healthcare domain | jobright ENG |
| Northwell Health | Largest NY health system / hospital network; very large (non-profit health) | Associate Business Intelligence Analyst (Onsite) | https://jobright.ai/jobs/info/6a4d272ed27b2c4dda9b6672 | Jul 07 (jobright) | Likely OPT-friendly (non-profit hospital, cap-exempt), **verify** | **Explicit "Associate" BI Analyst** = entry rung + BI target title; Staten Island NY; SQL/BI/reporting fit; gap: onsite-only, healthcare-BI niche | jobright DA |
| NetSuite (Oracle) | Cloud ERP / business-software suite (Oracle-owned); large (non-FAANG) | Machine Learning Engineer (Remote) | https://jobright.ai/jobs/info/6a4d245bd27b2c4dda9b658d | Jul 07 (jobright) | Silent, larger company — **verify** | MLE target + **Remote-US**; applied-ML fit; gap: no entry marker → seniority unverified, Oracle-scale immigration policy | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority or domain risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Bechtel Corporation | Engineering / construction / project-management firm; very large private | Data Scientist / AI Engineer | https://jobright.ai/jobs/info/6a4dd908c643fd23fed3e0fb | Jul 07 (jobright) | Unclear — **verify** | AI-Engineer target title, Reston VA; **CAVEAT: Bechtel runs large federal/gov & nuclear projects → some roles carry US-person/clearance requirements** even though the company is commercial; verify before effort; seniority unverified | jobright ENG |
| Virtusa | IT-services / digital-consulting firm; large | Associate Engineer - Technology (AI/ML) | https://jobright.ai/jobs/info/6a4d77f9d27b2c4dda9b7bf3 | Jul 07 (jobright) | Silent, larger company — **verify** | **Explicit "Associate" + AI/ML**; NYC; applied-ML fit; gap: **IT-services consultancy may staff client accounts / bench** (scope risk), verify the role is a real product-team hire | jobright ENG |
| CodeVertex Innovations | Small/opaque IT-services vendor; small | Entry-Level Data Analyst | https://jobright.ai/jobs/info/6a4dff391544d7246c0d188d | Jul 08 (jobright) | Unclear — **verify** | **Explicit "Entry-Level" + Remote-US** DA; SQL/BI fit; gap: opaque small vendor → **verify legitimacy/scope before effort** (staffing-shop risk, same pattern as AgileGrid flagged 07-06) | jobright DA |
| Leica Biosystems (Danaher) | Cancer-diagnostics / pathology instruments (Danaher operating co); large | Data Analyst, Global Trade Compliance | https://jobright.ai/jobs/info/6a4d52040209ea6fd6851c6f | Jul 07 (jobright) | Silent, larger company — **verify** | DA target, Washington DC (remote); **CAVEAT: almost certainly the SAME req as "Danaher – Data Analyst, Global Trade Compliance (DC)" logged 07-07** (Leica Biosystems is a Danaher company) — treat as a likely dup; trade-compliance niche + seniority unverified | jobright DA |

### Community / informal leads (YC Work-at-a-Startup — real direct links; JD pages 403 → seniority/visa/post-date UNVERIFIED)
_All are YC seed/early startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying. Net-new only (FurtherAI, Aravolta, Cekura, Luminai, Maywood, Model ML, Delve, PermitFlow, Firstbase, Artisan, CollectWise + Founding-excluded Paragon/Bild/Saphira/Kastle already logged/excluded in prior runs)._
- **Cedana** — Forward Deployed Engineer: AI + HPC (checkpoint/restore & GPU-workload orchestration; customer-facing technical engagement). https://www.ycombinator.com/companies/cedana/jobs/d1vYocG-forward-deployed-engineer-ai-hpc — FDE target title; infra/HPC-heavy (systems-leaning vs applied-GenAI). Seniority unverified.
- **Mercura** — Forward Deployed Engineer (FDE): "the technical person who turns a signed deal into a live, working AI deployment." https://www.ycombinator.com/companies/mercura/jobs/UihXnwP-forward-deployed-engineer-fde — clean commercial-FDE fit (deploy AI for customers). Seniority unverified.
- **Trellis AI** — Forward Deployed Engineer (full-time): build/deploy computer-use agents for patients to access life-saving medicine (processes billions in therapies). https://www.ycombinator.com/companies/trellis-ai/jobs/f4GWvH0-forward-deployed-engineer-full-time — **explicit full-time** + agentic-AI deploy = strong fit to the candidate's LangGraph/agent work. Seniority unverified.
- **HappyRobot** — Forward Deployed Engineer: customer-facing technical role helping customers maximize an AI (logistics-voice-agent) platform. https://www.ycombinator.com/companies/happyrobot/jobs/atsn2pi-forward-deployed-engineer — FDE target title at a funded AI-agents startup. Seniority unverified.
- **EXCLUDED (seniority/founding this run):** Paragon (*Founding* FDE), Bild AI (*Founding* Applied-AI), Saphira AI (*Founding*, 5+ yrs), Kastle (*Founding* Applied-AI).

### Intern / Co-op & Part-time (in-scope per brief, but timing-flagged for a May-2026 grad → OPT starts Jul 13 2026)
_Prompt lists Intern/Contract as in-scope. Listed for completeness, not recommended over FTE — a Fall-2026 intern/co-op or part-time residency conflicts with a new-grad FTE search and consumes OPT time on a non-FTE rung._
| Company | Role | Direct link | Posted | Visa | Note |
|---|---|---|---|---|---|
| d-Matrix | Applied AI Engineering Intern | https://jobs.ashbyhq.com/d-matrix/93a6e6ee-3391-4437-8459-e28eb05eace7/application | zapply 1mo first-seen | ✅ Sponsor | AI-chip startup, Santa Clara; **Applied-AI target + sponsors**, but intern rung |
| Aptura | Associate – AI Residency (Applied AI x Corporate Finance) — **Part-time** (5 near-identical IB/PE/M&A variants) | https://jobs.ashbyhq.com/aptura/db948822-50bd-483e-ab3f-32aeb84ba5e2 | speedyapply 8d first-seen | (blank) | NYC; applied-AI-in-finance residency but **part-time** — not an FTE path |

### Recency note
All tiered jobright rows carry calendar post dates (Jul 07 – Jul 08). speedyapply rows carry day-age first-seen stamps (1d–22d → ≈Jun 16 – Jul 7), all inside the 30-day window. Red Hat/Fastly carry zapply minute first-seen stamps (54m, inside window, scraper-first-seen not a confirmed post date — flagged inline). YC community rows have no verifiable post date (JD 403) → recency-unverified. No separate "Recency unverified" tier needed — every net-new tiered lead is datable within the window except the YC community rows (flagged).

### Excluded (net-new sightings this run, logged so future runs don't re-surface)
- **Defense / federal / clearance / gov (US-person near-certain):** Booz Allen Hamilton (Data Engineer DC/Honolulu, AWS Streaming DE Springfield, Cybersecurity AI/ML Eng McLean, Computer Vision AI Eng McLean), CACI (Data Analyst DC, JIATF-401 DE Alexandria, Data-Access-Layer DE ×2 Remote), KBR (DE Chantilly), GDIT (Agentic AI Engineer Falls Church), Guidehouse (Business Ops & Data Analyst McLean, Junior DE McLean — gov consulting), Peraton (Jr Cloud SWE AI/ML TS/SCI Annapolis Junction, Jr Software DE Fort Meade), Captivation Software (SWE 1 AI/ML Annapolis Junction — NSA-adjacent), Radiance Technologies (Jr DA — defense, excluded prior), ITA-International (Jr DA — maritime/defense-services contractor), Anduril Industries (Jr People Data Analyst Boston — weapons/defense → US-person), Tocaro Blue (Data Analyst Pensacola — maritime-domain-awareness, defense-adjacent), Innovative Defense Technologies (Associate AI Engineer Mount Laurel/Arlington), California Correctional Health Care Services (Research Data Analyst I / Data Analyst — state corrections), Bechtel noted in Tier 3 (verify, not hard-excluded).
- **FAANG-tier / near-FAANG / trading-floor (referral or out-of-scope):** Google (Cloud Data & AI Eng, Applied AI Eng Audio/XR), Amazon/AWS (Applied Scientist AWS Automated Reasoning, Systems Dev Eng AI/ML Dedicated Cloud, Data Engineer Ads, BI Engineer I SCOT Toronto, ICQA DA), Apple (MLE SIML / Health AIML / Foundation Models, Applied AI Eng), Meta (Data Engineer Product Analytics University Grad), TikTok/ByteDance (numerous MLE/Applied-Scientist Graduate — 2026/2027 Start, mostly PhD), SpaceX (AI Eng Platform Infra Special Programs, ML Eng Surrogate Modeling — Special Programs/ITAR-adjacent), Tesla (AI Eng Optimus Whole-Body-Controls), Jane Street (MLE — prop-trading/quant), Salesforce (DE MTS/SMTS/LMTS — level ambiguous, large), Intel (MLE Santa Clara — seen prior, DTCO DE Intern), Adobe (MLE — seen prior).
- **Non-US geography (F-1 OPT is US-only):** Baker Hughes (AI Engineer — Haryana India), Flight Centre Travel Group (Jr DE — Toronto ON ×2), Lyft (Data Analyst — Toronto), Ericsson (BI co-op — Ottawa), FCC Construcción (DA Co-op — Toronto), Veolia (DE — Paramus NJ is US but its EU parent SmartRecruiters posting; kept for verify only), Baltic Apprenticeships (DA Apprentice — UK), Islington Council / Flight Centre (UK/Canada).
- **Co-op / intern / part-time / student / clinical / research (weak timing or non-fit):** Campbell Soup (Data Engineer DA&AI Co-Op ×3, Agentic AI Engineer Co-Op ×2), Intel (DTCO DE Intern Austin), TikTok/ByteDance (MLE Intern Seattle, Applied Scientist Intern), Volvo Group (BI Fall-2026), Ensign College (Student-Employee DA), University of Pennsylvania (AI Solutions Specialist — **Temporary**), Beth Israel Lahey (Healthcare DA — OBGYN/clinical), Senseye/Siemens (Research DA), Capital One (Data Analyst Associate 2027 / Data Analyst Intern Summer 2027 — start too far out), Aptura (5× AI-Residency **part-time**, noted in Intern section).

### Bonus — adjacent titles worth adding to the search vocabulary
- **Explicit "I" entry titles are the highest-signal net-new source this run** (Uber DA I, Lurie Children's DE I, Snap Finance DA I, Flashpoint DE I, Handshake MLE I) — the `"<Title> I"` / `"<Title> 1"` suffix on speedyapply reliably marks the entry rung when a JD can't be read; keep parsing for it explicitly.
- **Cap-exempt employers = lower visa risk (hospitals + universities):** Lurie Children's (DE I), Northwell Health (Assoc BI Analyst) — non-profit hospitals and universities are H-1B cap-exempt and routinely hire OPT, a materially lower-risk visa bucket than for-profit large-cos. Weight these up.
- **"Associate Business Intelligence Analyst" (Northwell)** — the BI-Analyst/BI-Developer target behind an explicit "Associate" entry marker at a health system.
- **YC commercial-FDE cluster keeps refilling** (net-new this run: Cedana, Mercura, Trellis AI, HappyRobot) — the `site:ycombinator.com/companies "Forward Deployed Engineer"` query remains the single most productive community channel; the Applied-AI variant is now fully-mined (0 net-new this run).
- **TX in-state net this run:** none net-new (UT Austin DE I already logged 07-05; Travelers DE I Richardson already logged). Fidelity Westlake / PayPal Austin / Tata Plano remain the standing TX-metro options from prior runs.

### TODO for next (daily) run
- **CONCURRENCY:** this is the 7th backfill on `main` in ~6 days (07-03 → 07-08). Always
  `git fetch origin main` and read the LATEST log before de-duping — same-window
  one-day-apart passes over the same sources are ~90%+ overlap; expect a short net-new
  list and DO NOT pad it. Tier 1 was a single lead this run.
- **REPO BRANCHES:** `jobright-ai/2026-Engineering-New-Grad`, `-Data-Analysis-New-Grad`,
  and `-Business-Analyst-New-Grad` are on **`master`**, not `main` (a `main` fetch 404s).
  `speedyapply` + `zapplyjobs` are on `main`. Hard-code the right branch per repo to
  avoid a wasted 404 round-trip.
- **Source health:** `speedyapply/NEW_GRAD_USA` **revived this run** (best explicit-"I"
  net-new after several dead runs — the age window rolls forward, so keep checking it,
  don't demote permanently). `zapply` + `jobright ENG` remain the workhorses (jobright
  DA caps at ~7 days; jobright BA still 0). Keep **curl + local Python parse, NOT
  WebFetch** (all HTTP 200).
- **HN July thread `48747976`** still 000 on every machine-read path (Algolia items +
  search) — re-confirmed. Reddit/Discord still hard-blocked. Highest-value unsolved
  community item; YC WebSearch remains the only working community channel.
- **JD/visa verification** unchanged #1 structural blocker: greenhouse/ashby/workday/
  oracle/smartrecruiters/jobright = 403 (WebFetch) / 000 (curl egress-denied). All visa
  buckets inferred; zapply's H-1B/Sponsor column is the only per-company signal.

---

## Run: 2026-07-11 17:12 (DEEP BACKFILL — 30 day window)

**This is a one-time DEEP BACKFILL, not the daily 24h pass** — window is the last **30 days (≈Jun 11 – Jul 11 2026)**. This is the 8th backfill on `main` in ~8 days (07-03 → 07-08 → 07-11), so overlap with prior runs is very high; the net-new list below is deliberately short and NOT padded. Every lead is cross-checked against the full prior log (company + role); exact repeats are dropped.

### Coverage & honesty notes (read before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via curl + local Python parse):** `jobright-ai/2026-Engineering-New-Grad` (master), `jobright-ai/2026-Data-Analysis-New-Grad` (master), `jobright-ai/2026-Business-Analyst-New-Grad` (master — 0 in-scope net-new), `speedyapply/2026-AI-College-Jobs` (main), `speedyapply/2026-SWE-College-Jobs` (main — 0 net-new in-scope). YC Work-at-a-Startup via WebSearch (`site:ycombinator.com/companies` FDE + AI-Engineer queries).
- **Sources NOT covered / BLOCKED this run (unchanged structural blockers, re-confirmed):**
  - **Individual JD verification — STILL 403 on everything.** Re-tested live this run: `WebFetch` to jobright.ai (Quora req) = **403**, `WebFetch` to ycombinator.com (Klarity req) = **403**. `curl` egress = **000**. **No JD body read** → EVERY visa bucket below is inferred from company type + role, NOT JD text. Every "verify" must be opened manually.
  - **HN "Ask HN: Who is hiring? (July 2026)" thread `48747976`** — re-tested this run on FOUR paths: `news.ycombinator.com/item` = **403**, `hnhiring.com/search` = **403**, `nchelluri.github.io/hnjobs` = **403**, `dheerajck.github.io/hnwhoishiring` = **000**. HN remains the #1 un-mined community gap — machine-unreadable on every path tried across all runs. Two named leads leaked via WebSearch *snippets* (no clickable per-post link retrievable): **Prolific — AI Solutions Engineer** (applied automation / ML / agentic; on-target title, link NOT captured) and **Cardog** (Toronto, Canada → non-US, excluded).
  - **speedyapply `NEW_GRAD_USA` standalone repo** — 404 this run (was the best explicit-"I" source on 07-08). It appears to have moved to a file INSIDE `2026-AI-College-Jobs/NEW_GRAD_USA.md` (per a WebSearch hit) rather than its own repo; the `2026-AI-College-Jobs/README.md` I parsed is mostly intern/PhD rows. **Flag for next run:** try `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` directly.
  - **Reddit / Discord / Slack** — not machine-readable, hard-blocked every prior run; not re-tested (no working path exists). No datable "who's hiring" thread with per-post links.
  - **LinkedIn / Indeed / Glassdoor / Wellfound / Built In** — only aggregator landing pages, no per-posting dates/stable links → nothing logged. No founder/recruiter post with a stable direct link surfaced.
- **Recency basis:** jobright rows carry calendar post dates (used directly, all Jul 04–Jul 11, inside window). speedyapply rows carry day-age first-seen stamps. YC community rows have **no verifiable post date** (JD 403) → recency-unverified, flagged inline.
- **De-duped OUT as already logged** (surfaced again this run with the SAME role, NOT repeated below): Innodata (Applied AI Associate), Chime (AI/ML Engineer), CRISP DC (Data Engineer Associate), Quantifind (Assoc DS), Gravie (Data Analyst), Liberty University (Business Data Analyst I), AssetMark (Associate Data Engineer), CyberProof/UST (Assoc DE Early-Career — Bellevue/Frisco/Atlanta variants), AEG (Assoc DS), Together AI (Analytics Eng), Astrana Health (FDE), Northwell (BI Analyst), Danaher (DA Global Trade Compliance), PTC (Jr DA/Analytics Eng), Tocaro Blue (DA), Core Specialty (Actuarial DA), AST (BI Analyst), CharterUP (DA), California Correctional (Research DA I), Capital One (DA Associate 2027 / DA Intern 2027), U Penn (AI Solutions Specialist — Temporary), Ensign College (Student DA), HackerRank (FDE — same YC link), StackAI (Forward Deployed AI Eng — same YC link), FurtherAI/Mercura/Cekura/Paragon (YC, logged). WaFd Bank BI was **explicitly "kept out" in a prior run** (seniority-unverified) — not re-surfaced.
- **Excluded by hard filter this run (logged so future runs don't re-surface):**
  - *FAANG / near-FAANG / referral-channel:* Amazon (Applied Scientist Brand Protection; DS I SCOT; ICQA DA), TikTok/ByteDance (numerous MLE/Applied-Scientist Graduate — near-FAANG, referral), Tesla (AI Eng Optimus), SpaceX (AI Eng Special Programs / ML Surrogate Modeling / Starlink DE — ITAR), Figma (DS Core Data — PhD).
  - *Defense / federal / clearance / gov (US-person near-certain):* Booz Allen (DE Honolulu ×2, DS ×8 Fort Meade/Stafford/Atlanta), Peraton (Jr Software DE Fort Meade), AMERICAN SYSTEMS (DE Jr Quantico), Northrop Grumman (Assoc DS Palmdale), CACI (DS Norco), General Dynamics/GDIT (Human Performance DS I Hurlburt Field), MANTECH (Jr DS Sterling), Constellis (DA Philadelphia), Command Holdings (DA — *Cleared*, El Paso), Technomics (Cyber Risk DE Arlington), Clarity Innovations (DE MacDill AFB), DCCA (MLE Littleton), Morgan Business Consulting (Jr DS Arlington), Lentech (Jr DS Fort Meade), Mission Technologies/HII (BI Dev "Data Scientist 2" Fairfax), Elbit Systems of America (Ops DA Roanoke — defense mfg), **The Nuclear Company (AI Engineer 1 — DC; nuclear-energy build, clearance/US-person risk → moved to exclude)**, Sitreps 2 Steercos (FDE — gov/defense-adjacent naming).
  - *Trading-floor / prop-quant:* Jump Trading (Campus AI Research Eng — Deep Learning), Point72 (DS Proprietary Research).
  - *Non-US geography (F-1 OPT is US-only):* Prolific (AI-Training roles — Oxford UK), TrendAI (Applied AI Jr Web Dev — Ottawa), Cardog (Toronto), ING (parent posting Amsterdam — but a US Waco-TX variant exists, see Intern section).
  - *Co-op / intern / temp / student / research-clinical / niche-QA (weak timing or non-fit):* SharkNinja (SharkByte Applied AI Co-op Fall-2026), Campbell Soup (Agentic AI Eng Co-Op ×2, DE DA&AI Co-Op — logged), Intel (DTCO DE Intern Austin — logged), Michael Baker (Pavement DA — *Temp*), U Penn (AI Solutions Specialist — *Temporary*, logged), Ensign College (Student DA, logged), Northwestern (Research DA Associate ×2 — clinical/infectious-disease), Mass General Brigham (Research DA per-diem; Clinical Research Coord/DA), Baltimore Orioles (DS *Fellow* — sports fellowship ×4), Cornell (Commercialization DA — tech-transfer niche), Corning (QA DA), Behr/Masco (DA Procurement — niche), Vanguard (College-to-Corporate IT Internship — DA), Magnera (IT DA Intern), ConnectPrep (DA Internship), Capital One (DA Intern Summer 2027 — logged).

### Tier 1 — Hot & strong fit (net-new)
_Explicit entry/new-grad marker + on-target title + in-window + commercial (non-defense, non-FAANG) + strong applied-AI/data fit. Visa inferred (JDs all 403)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Vagaro | SMB SaaS — booking/business-mgmt for salons/spas/fitness; mid-size private | **Jr.** AI Engineer | https://jobright.ai/jobs/info/6a45bf2bc2d11a6a4666a001 | Jul 09 (jobright cal) | Silent, small-mid — likely OK | **Explicit "Jr." + AI Engineer** at a commercial SaaS co — cleanest net-new entry applied-AI title this run; Pleasanton CA (onsite); shipping LLM features into a real product maps to the ship-real-systems profile; gap: onsite Bay Area, seniority beyond "Jr." unverified (JD 403) | jobright ENG |
| Quora | Q&A knowledge platform / Poe AI-chat app; large private (non-FAANG) | Machine Learning Engineer, **New Grad** (Remote) | https://jobright.ai/jobs/info/6a4f0064fc327f422fef4b01 | Jul 08 (jobright cal) | Silent, larger co — **verify** (Poe = LLM product, likely OPT-OK) | **Explicit "New Grad" MLE + Remote-US** at an LLM-product company (Poe) — title/level/remote all on-target; applied-ML + LLM fit is strong; gap: large-co immigration policy unread, recsys/ranking may lean more ML-systems than RAG | jobright ENG |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, JD 403)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Rakuten International | E-commerce / fintech / digital-content conglomerate (US arm); large | Early Career AI Engineer (**Contract**) | https://jobright.ai/jobs/info/6a4ea9621544d7246c0d3b71 | Jul 08 (jobright cal) | Silent, larger co — **verify** | **Explicit "Early Career" + AI Engineer**; contract is in-scope per brief; Bellevue WA / San Mateo CA; applied-AI fit; gap: contract (not FTE), large-co policy, onsite | jobright ENG |
| Janus Henderson Investors | Global asset-management firm; large public | **Junior** Data Engineer | https://jobright.ai/jobs/info/6a4f975c9469c0662034e31d | Jul 09 (jobright cal) | Silent, larger co — **verify** | **Explicit "Junior" DE**; Denver CO; dbt/SQL/Airflow/pipeline fit; gap: finance-data domain, large-co immigration policy | jobright ENG |
| Axos Bank | Branchless digital bank / fintech; mid-large public | JBATA — Data Engineer (associate-training program) | https://jobright.ai/jobs/info/6a50dd1001740136c2142004 | Jul 10 (jobright cal) | Silent, mid-large — **verify** | "JBATA" reads as a junior/associate rotational bank-analyst track → likely entry rung; San Diego CA; SQL/DE fit; gap: banking-analytics domain, confirm the JBATA program is entry-level and OPT-eligible | jobright ENG |
| Somatus | Value-based kidney-care health-tech; growth-stage private | Machine Learning Engineer (Remote option) | https://jobright.ai/jobs/info/6a4e9fe30ea38951a6ff3ec0 | Jul 07–08 (jobright cal) | Silent, growth-stage — likely OK, **verify** | MLE target title at a growth health-tech co; McLean VA (a remote variant also listed); applied-ML fit; gap: **no entry marker → seniority unverified**, healthcare-data domain | jobright ENG |
| AcuityMD | Medtech commercial-intelligence SaaS; growth-stage startup | Data Analyst, **Software Engineering Track** (Remote) | https://jobright.ai/jobs/info/6a513da5ae4052672fe982b6 | Jul 08–10 (jobright cal) | Silent, growth startup — likely OK | DA on an **eng track + Remote-US** at a funded startup — analytics-engineer-flavored DA maps well to dbt/SQL/analytics-eng profile; Boston HQ but remote; gap: seniority-verify, medtech domain | jobright ENG |
| Generate:Biomedicines | Generative-AI biotech (protein/therapeutic design); large private (well-funded) | Data Scientist **I** | https://jobright.ai/jobs/info/6a4fe35b397d8d353c28d003 | Jul 09 (jobright cal) | Silent, larger private — **verify** | **Explicit "I" entry** DS at a generative-AI-first biotech; Somerville MA (onsite); ML/DS + generative-AI-adjacent domain fit; gap: bio/wet-lab-adjacent data may want domain background, onsite | jobright DA |
| CareFirst BlueCross BlueShield | Regional health insurer (non-profit-ish, mid-Atlantic); large | **Associate** Data Analyst (Hybrid) | https://jobright.ai/jobs/info/6a4e4d259469c0662034ac35 | Jul 08 (jobright cal) | Likely OPT-friendly (large health-insurer, routine OPT hiring), **verify** | **Explicit "Associate" DA**; Baltimore MD hybrid; SQL/BI/reporting fit; gap: healthcare-payer-analytics niche, hybrid onsite | jobright DA |
| Trinity Health | Large national Catholic non-profit health system; very large (cap-exempt-adjacent) | **Associate** Data Scientist (Remote) | https://jobright.ai/jobs/info/6a4eb19ffc327f422fef3d17 | Jul 08 (jobright cal) | Likely OPT-friendly (non-profit health system), **verify** | **Explicit "Associate" DS + Remote**; non-profit health system = lower visa risk; SQL/ML/analytics fit; gap: healthcare domain, DS-not-applied-AI-eng | jobright DA |
| Boston Consulting Group (BCG) | Global management-consulting firm; very large | **Junior** Analyst — BCG Vantage, GenAI / People & Org | https://jobright.ai/jobs/info/6a4ea5619469c0662034c2b8 | Jul 08 (jobright cal) | Silent, larger co — **verify** | **Explicit "Junior" + GenAI** knowledge-analyst role at BCG; Boston; touches the People-Analytics + GenAI target area; gap: consulting-knowledge-team (not product eng), large-co policy | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Kikoff | Consumer credit-building fintech; growth-stage startup | Data Scientist, Operations | https://jobright.ai/jobs/info/6a5101ea57513b72e0c62fcf | Jul 10 (jobright cal) | Silent, growth startup — likely OK | On-target DS at a funded fintech startup; SF (onsite); **no entry marker → seniority unverified**; ops-DS may skew analytics-reporting vs applied-AI | jobright DA |
| TransRe | Global reinsurance firm; large | Data Analyst | https://jobright.ai/jobs/info/6a518d0278e364789ca5a33a | Jul 10 (jobright cal) | Silent, larger co — **verify** | DA target; NYC (onsite); SQL/BI fit; **no entry marker → seniority unverified**, reinsurance-analytics niche | jobright DA |
| PhysicsX | AI-for-engineering-simulation (physics ML); growth-stage (UK-HQ, US roles) | Data Scientist | https://jobright.ai/jobs/info/6a3e6a884d047136e0936162 | Jul 07 (jobright cal) | Unclear — **verify** (UK-HQ co, confirm the role is a US-based US-work-authorized req) | Strong applied-ML mission fit (simulation ML); SF listing; **no entry marker → seniority unverified**, UK-HQ → verify US work-authorization path | jobright DA |
| Alta Resource Technologies | Small/opaque data/IT-services vendor; small | **Junior** Data Engineer | https://jobright.ai/jobs/info/6a4e21d89469c0662034a732 | Jul 08 (jobright cal) | Unclear — **verify** | Explicit "Junior" DE but **opaque small vendor → verify legitimacy/scope before effort** (staffing-shop risk pattern); Boulder CO | jobright ENG |
| Burlington Stores | Off-price retail chain; large public | AI Data Scientist | https://jobright.ai/jobs/info/6a2a5ddcc07d4b6ae1c45917 | Jul 07 (jobright cal, ~repost) | Silent, larger co — **verify** | "AI Data Scientist" title fit; Beverly NJ (hybrid); **no entry marker → seniority unverified**, retail-analytics; older req id (possible earlier post reposted) | jobright ENG |
| CarParts.com | E-commerce auto-parts retailer; mid-large public | Data Analyst | https://jobright.ai/jobs/info/6a5003ddfc327f422fef76c2 | Jul 09 (jobright cal) | Silent, mid-large — **verify** | DA target; Long Beach CA (onsite); SQL/BI/e-commerce-analytics fit; **no entry marker → seniority unverified** | jobright DA |
| Sunsweet Growers | Agricultural grower-cooperative (dried fruit); mid-size | Business Intelligence Developer | https://jobright.ai/jobs/info/6a4fcdf01544d7246c0d6812 | Jul 09 (jobright cal) | Silent, mid-size — likely OK, **verify** | **BI Developer target title**; Yuba City CA (rural, onsite); Power BI/SQL/BI fit; gap: rural onsite, seniority-verify, ag-co-op domain | jobright DA |
| Intelliswift (an LTTS Company) | IT-services / digital-engineering staffing firm; large | **Junior** Data Analyst | https://jobright.ai/jobs/info/6a29a3cc1de59e0682a809b2 | Jul 08 (jobright cal, ~repost) | Silent, larger co — **verify** | **TX in-state (Plano)** + explicit "Junior" DA; SQL/BI fit; gap: **IT-services staffing shop → may bench/staff to client accounts** (scope risk), older req id | jobright DA |
| Saratoga County Chamber / Hudson River Community CU | Local chamber of commerce + community credit union (likely same cross-posted req); small | Analytics Engineer **I** | https://jobright.ai/jobs/info/6a50eec08d7d3e6cf1cbd81b | Jul 09–10 (jobright cal) | Silent, small — likely OK, **verify** | **Explicit "I" Analytics Engineer** (rare title match) but **tiny local orgs** (Corinth NY, onsite/hybrid) — small employers sometimes can't accommodate OPT; low comp/scope likely; verify legitimacy | jobright ENG |
| A.P. Moller – Maersk | Global shipping/logistics giant; very large | Data Analyst | https://jobright.ai/jobs/info/6a4ff379397d8d353c28d499 | Jul 09 (jobright cal) | Unclear — **verify** (jobright company link resolved to maerskperu.com → confirm this is the US Cinnaminson-NJ req, not a LATAM posting) | DA target; Cinnaminson NJ (onsite); logistics-analytics fit; gap: verify it's a US-authorized req, large-co policy, seniority-verify | jobright DA |
| Ryan Specialty | Specialty insurance holding company; large public | Data Analyst | https://jobright.ai/jobs/info/6a510cc0bf63b66c79978705 | Jul 10 (jobright cal) | Silent, larger co — **verify** | DA target; Richmond VA (onsite); SQL/BI/insurance-analytics fit; **no entry marker → seniority unverified** | jobright DA |
| Gotion Inc. | EV-battery manufacturer (Chinese-parent, US ops); large | Data Analyst | https://jobright.ai/jobs/info/6a51b48357513b72e0c664ca | Jul 10 (jobright cal) | Unclear — **verify** | DA target, Fremont CA; **CAVEAT: Chinese-parent battery maker with US-gov scrutiny (CFIUS/security-sensitive) → some roles may carry citizenship/security constraints** even though commercial; verify before effort | jobright DA |
| TriWest Healthcare Alliance | Administers healthcare for US military/VA beneficiaries; large | Data Analyst (Remote) | https://jobright.ai/jobs/info/6a51b8fd02522b5b722ea403 | Jul 10 (jobright cal) | Unclear — **verify** | DA + Remote fit, but **CAVEAT: TriWest administers VA/DoD healthcare → some roles carry US-person/background constraints**; Phoenix AZ (remote); verify no citizenship clause | jobright DA |
| University of Rochester (Advancement) | R1 university fundraising/advancement office; large (cap-exempt employer) | Data Analyst | https://jobright.ai/jobs/info/6a5245898576ec69c014b39e | Jul 11 (jobright cal) | Likely OPT-friendly (university, H-1B cap-exempt), **verify** | Cap-exempt employer = lower visa risk; **CAVEAT: this is the SAME "University of Rochester Advancement" (fundraising-ops) team flagged/excluded in a prior run** — donor/fundraising analytics is a niche, non-applied-AI fit; kept in Tier 3 for the cap-exempt visa angle only | jobright DA |

### Community / informal leads (YC Work-at-a-Startup — real direct links from WebSearch; JD pages 403 → seniority/visa/post-date UNVERIFIED)
_All are YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility before applying. Net-new only (FurtherAI, Mercura, Cekura, Paragon, HackerRank, StackAI, Retell, Cedana, Trellis AI, HappyRobot, Bild, Saphira, Kastle, etc. already logged/excluded)._
- **Klarity** — AI Backend Engineer: doc-processing / contract-review AI. https://www.ycombinator.com/companies/klarity/jobs/LcmNldo-ai-backend-engineer — **WebSearch snippet says "1-3 years OR exceptional new grads with strong portfolios"** → explicitly new-grad-open; SF/Bay Area; strong applied-AI + portfolio-driven fit (candidate has a live RAG platform + fine-tuned LLM to show). **Best net-new community lead this run.** Seniority/visa JD-unverified (403).
- **AssemblyAI** — Forward Deployed Engineer: speech-AI / voice-agent API platform (well-funded). https://www.ycombinator.com/companies/assemblyai/jobs/m0Ng8am-forward-deployed-engineer — FDE target at a funded AI-infra co; customer-facing deploy of AI maps to the ship-real-systems + agent profile. Seniority unverified.
- **Eloquent AI** — AI Engineer, Platform: AI-agents for regulated/financial workflows. https://www.ycombinator.com/companies/eloquent-ai/jobs/sJHxcvc-ai-engineer-platform — AI Engineer target + agent/LLM domain overlaps the candidate's LangGraph/RAG-financial-intelligence work. Seniority unverified.
- **Saturn** — AI Engineer: https://www.ycombinator.com/companies/saturn/jobs/0RDVUZG-ai-engineer — AI Engineer target title at a YC startup; **CAVEAT: a "Senior AI Engineer" variant exists at the same company → the plain "AI Engineer" req may still be mid-level; seniority unverified** (403). Tier-3-equivalent community lead.
- **Informal / HN (link NOT captured — thread 403):** **Prolific — AI Solutions Engineer** (applied automation / ML / agentic engineering) surfaced only in an HN-thread WebSearch *snippet*; on-target title (AI Solutions Engineer) and Prolific is a legitimate UK/US research-data company, but **no stable direct apply link could be retrieved** (HN 403 on all paths). Logged honestly without a fabricated URL — verify Prolific's careers page manually for a US-based, US-work-authorized req.

### Intern / Co-op (in-scope per brief, but timing-flagged for a May-2026 grad → OPT starts Jul 13 2026)
_Listed for completeness, NOT recommended over FTE — a Fall/Summer-2026 or 2027 intern/co-op conflicts with a new-grad FTE start and burns OPT runway on a non-FTE rung._
| Company | Role | Direct link | Posted | Visa | Note |
|---|---|---|---|---|---|
| Cotiviti | Intern — AI Engineer (Remote) | https://careers-cotiviti.icims.com/jobs/19531/intern---ai-engineer/job | speedyapply 2d first-seen (~Jul 9) | Silent, larger co — verify | Healthcare-payment-analytics co; **Remote-US AI-eng intern** — the most on-profile intern this run, but intern rung + timing |
| ING | Intern — Data Scientist — GenAI Chatbot (Waco, TX +1) | https://ing.wd3.myworkdayjobs.com/en-US/icsgblcor/job/ (Waco-TX variant) | speedyapply 10d first-seen (~Jul 1) | Silent, larger co — verify | **TX in-state (Waco)** + GenAI; intern rung; note the parent req is Amsterdam-based (non-US) → confirm the US Waco variant |
| Nelnet | Intern — AI Engineer (Lincoln, NE) | https://nelnet.wd1.myworkdayjobs.com/en-US/mynelnet/job/Lincoln-NE/Intern | speedyapply 7d first-seen (~Jul 4) | Silent, larger co — verify | Student-loan-servicing fintech; AI-eng intern; intern rung |

### Recency note
All tiered jobright rows carry calendar post dates **Jul 07 – Jul 11 2026**, comfortably inside the 30-day (Jun 11 – Jul 11) window. speedyapply intern rows carry day-age first-seen stamps (2d–10d → ~Jul 1–9), inside window. **YC community rows and the Prolific/HN informal lead have NO verifiable post date (JD/thread 403) → recency-unverified, flagged inline.** No lead in the main tiers falls outside the window, so no separate "Recency unverified" tier is needed — the JD-403 community/informal rows are the only undatable ones and are marked as such.

### Bonus — adjacent titles & search-vocabulary notes
- **"JBATA" (Axos Bank)** — bank associate-training-analyst program acronyms are a hidden entry-rung signal; worth grepping bank postings for program-name acronyms rather than the word "junior."
- **"Data Analyst, Software Engineering Track" (AcuityMD)** — analytics-engineer-flavored DA titles ("...SWE track", "Analytics Engineer I") remain the highest-signal fit for this profile's dbt/SQL/analytics-eng half; keep parsing for the "I"/"Track" qualifiers.
- **Cap-exempt / non-profit health & education = lower visa risk:** Trinity Health (Assoc DS), CareFirst (Assoc DA), University of Rochester (DA) this run — non-profit health systems, insurers, and universities are the materially lower-risk visa bucket; weight up.
- **Generative-AI-native non-software domains** (Generate:Biomedicines — generative-AI biotech) surface real applied-ML "DS I" roles outside the usual SaaS pool; the candidate's generative/fine-tuning work is a genuine hook there.
- **YC `site:ycombinator.com/companies "Forward Deployed Engineer" / "AI Engineer"` remains the ONLY working community channel** — it refilled 4 net-new this run (Klarity, AssemblyAI, Eloquent AI, Saturn). Run both queries every pass.

### TODO for next (daily) run
- **CONCURRENCY:** 8th backfill on `main` in ~8 days. Always `git fetch origin main` and read the LATEST log before de-duping — one-day-apart passes over the same sources are ~90%+ overlap. Expect a short net-new list; do NOT pad.
- **REPO BRANCHES (hard-code to avoid 404 round-trips):** `jobright-ai/2026-*-New-Grad` repos are on **`master`**; `speedyapply/2026-AI-College-Jobs` + `2026-SWE-College-Jobs` on **`main`**. The standalone `speedyapply/NEW_GRAD_USA` repo **404'd this run** — the best-explicit-"I" data may now live at `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (a *file*, not a repo); **try that path next run.** `zapplyjobs` repo names not re-confirmed this run (prior runs used it as a workhorse for the H-1B/Sponsor column) — re-locate the correct `zapplyjobs/*` repo next run.
- **STRUCTURAL BLOCKERS (all re-confirmed 403/000 this run, unchanged):** individual JD verification (jobright/greenhouse/ashby/workday/YC) = 403 WebFetch / 000 curl → all visa buckets inferred. HN July thread `48747976` = 403 on news.ycombinator.com AND all three mirrors (hnhiring, nchelluri, dheerajck) → HN still fully un-minable. Reddit/Discord/Slack still hard-blocked. LinkedIn/Indeed/Glassdoor/Wellfound = aggregator pages only.
- **Keep curl + local Python parse of the GitHub tracker READMEs** (all HTTP 200) as the reliable spine; WebSearch YC as the only community supplement.

---

## Run: 2026-08-10 17:15 (DEEP BACKFILL — 30 day window)

**One-time DEEP BACKFILL, not the daily 24h pass** — window is the last **30 days (≈Jul 11 – Aug 10 2026)**. **Note: this is the first run in ~30 days** (prior entry was 2026-07-11), so this pass re-establishes the baseline. Every lead is cross-checked against the FULL prior log (company + role + link); exact repeats are dropped. 340 distinct companies were already logged historically → the net-new list is curated, not padded.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `jobright-ai/2026-Engineering-New-Grad` (**master**, 2.4 MB), `jobright-ai/2026-Data-Analysis-New-Grad` (**master**), `jobright-ai/2026-Business-Analyst-New-Grad` (**master**).
  - `speedyapply/2026-AI-College-Jobs` (**main**), `speedyapply/2026-SWE-College-Jobs` (**main**).
  - **NEW SOURCE — resolved last run's TODO:** `speedyapply/2026-AI-College-Jobs/NEW_GRAD_USA.md` (**main**, 121 KB) — HTTP 200. **This is the single best source: it carries REAL, STABLE ATS apply links** (greenhouse / ashby / workday / lever / icims / workable), NOT jobright redirects. All "direct-link" Tier rows below come from it. **Fold it into the daily run permanently.**
- **WebSearch (works):** YC `site:ycombinator.com/companies` for `"Forward Deployed Engineer"` and `"AI Engineer"` (2 queries); the HN **"Ask HN: Who is hiring? (August 2026)"** thread `49156683` (snippets only); one general ATS query.
- **Sources BLOCKED this run — JD verification IMPOSSIBLE on every path:** `WebFetch` returned **EGRESS_BLOCKED** and `curl` returned **000** for **jobright.ai, ycombinator.com, jobs.ashbyhq.com, job-boards.greenhouse.io, apply.workable.com, careers-cfins.icims.com, hnhiring.com**. **No individual JD body could be read this run.** ⇒ **EVERY visa bucket below is INFERRED from company type + role, NOT from JD text.** Every "verify" must be opened manually by the candidate.
- **HN thread:** company-name snippets leaked via WebSearch, but `hnhiring.com` / `news.ycombinator.com` are egress-blocked ⇒ **no per-post direct apply link is retrievable.** HN informal leads below are logged by NAME ONLY (verify on each company's own careers page) — no fabricated links.
- **Reddit / Discord / Slack:** not machine-readable, hard-blocked every prior run; no working path exists; not re-tested. **LinkedIn / Indeed / Glassdoor / Wellfound / Built In:** aggregator landing pages only, no per-posting dates or stable per-post links ⇒ nothing logged from them. No founder/recruiter post with a stable direct link surfaced.
- **Recency basis:** NEW_GRAD_USA rows carry day-age stamps (3d–28d → ~Jul 13 – Aug 7, inside window). jobright rows carry calendar dates (Aug 03–05, inside window). **YC + HN informal leads have NO verifiable post date (source egress-blocked) → recency-unverified, flagged inline in their own section.**
- **Excluded by hard filter this run (logged so future runs don't re-surface):** *Defense/clearance/federal:* Red Alpha (DS — TS/SCI+Poly), Accenture Federal Services (Jr DS, Annapolis Junction), Booz Allen (DS Fort Meade; AI Engineer-Mid San Antonio), Constellis (DA — Denver Federal Center / Philadelphia), Black Cape (Python DE — clearance). *Trading-floor / prop-quant:* Bridgewater Associates (Research Assoc, Equities DE), Connor Clark & Lunn Infrastructure (Quant Equity DA — Vancouver). *Non-US:* ALS (Jr MLE — N. Vancouver BC), Connor Clark & Lunn (Vancouver). *PhD/postdoc/research:* J&J Innovative Medicine (Postdoc DS AI/ML), Figma (DS Core Data — PhD). *FAANG-tier / ITAR / >30d:* SpaceX (DE Starlink, 31d, ITAR), all TikTok/Google/NVIDIA/Adobe rows in NEW_GRAD_USA. *Spam / non-fit:* FundiConnectSA ("HOW TO BECOME A DATA SCIENTIST: A 2026 GUIDE" — blog spam, not a job), Welocalize (Thai Generative AI Analyst — language-annotation, requires Thai). *De-duped OUT (company+role+link already logged):* Penumbra (Associate FDE — **identical link** logged 07-03), Upstart (Applied Scientist), Allstate (Applied MLE All Levels), Bristol Myers Squibb (Assoc Engineer Analytical AI), Quantcast (MLE), WelbeHealth (AI Engineer I), Morningstar (Assoc AI Eng), GlobalFoundries (Biz App & DE NCG), Hudson River Community CU / Saratoga (Analytics Engineer I), Innodata (GenAI Associate — multistate repost spam), CoreWeave, ETAP, Thumbtack, UST/UST HealthProof, Voleon, Fanatics, AEG, Vagaro, Quora, Klarity, Cedana, telli.

### Tier 1 — Hot & strong fit (net-new, DIRECT verifiable-domain ATS link)
_Explicit entry/junior/associate marker OR strong applied-AI title + commercial (non-defense, non-FAANG) + in-window + direct stable link. Visa INFERRED (no JD readable)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| LiteLLM (BerriAI) | Open-source LLM gateway/proxy — unified API across 100+ LLM providers; seed/early startup (YC) | **AI Engineer** | https://jobs.ashbyhq.com/litellm/6e025e39-6f8a-46bd-91f7-8784d1f5076b | ~Jul 31 (10d age, NEW_GRAD_USA) | Silent, small startup — likely OK | **Bullseye:** the candidate's exact LLM-gateway/LangChain/model-routing stack; AI-Engineer target title at a fast-growing LLM-infra startup where a live-RAG + fine-tuned-LLM portfolio is the hiring signal; gap: seniority marker absent (JD egress-blocked), Bay Area | NEW_GRAD_USA |
| BIP Ventures | Atlanta VC firm + portfolio/fintech build studio; mid-size | **Junior AI Engineer** — Financial Services / Venture Capital | https://apply.workable.com/bipventures/j/75C9D6B9AF/ | ~Aug 7 (3d age) | Silent, small-mid — likely OK | **Explicit "Junior" AI Engineer in financial services** — maps directly onto the flagship live RAG/financial-intelligence platform; strong applied-AI + finance-domain fit; gap: VC-studio scope may vary, visa unverified | NEW_GRAD_USA |
| Crum & Forster | Specialty/commercial insurance (Fairfax Financial); large | **Associate Data Engineer** (Remote) | https://careers-cfins.icims.com/jobs/5053/associate-data-engineer-%28remote%29/job | ~Jul 31 (10d age) | Silent, larger co — **verify** | **Explicit "Associate" DE + Remote-US** — dbt/SQL/Airflow/pipeline core fit; remote removes relocation friction; gap: insurance-data domain, large-co immigration policy unread | NEW_GRAD_USA |
| Parafin | Embedded-finance / SMB-capital fintech (YC, well-funded) | **Data Analytics Engineer** | https://jobs.ashbyhq.com/parafin/b6fbdb8d-aa25-4216-a0bb-9af06607bd96 | ~Jul 17 (24d age) | Silent, startup — likely OK | **Analytics Engineer target title at a funded fintech** — dbt/SQL/analytics-eng half of the profile is the direct match; gap: seniority marker absent, fintech-data domain | NEW_GRAD_USA |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, no JD readable)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| NewsBreak | Local-news + content app w/ ad platform; large private | **Applied AI Engineer — Advertising Agents, New Grad** | https://job-boards.greenhouse.io/newsbreak/jobs/4700278006 | ~Jul 28 (13d age) | Silent, larger co — **verify** | **Explicit "New Grad" + Applied AI + agentic** — on-target title; NewsBreak logged before with a *different* role, this req/link is net-new; gap: ad-tech ranking may skew ML-systems | NEW_GRAD_USA |
| Handshake | Early-career recruiting platform / Handshake AI data arm; large private | **Forward Deployed Engineer I** — Handshake AI | https://jobs.ashbyhq.com/handshake/99a2dfed-a319-4136-8cd3-5747ab9793c3 | ~Jul 22 (19d age) | Silent, larger co — **verify** | **Explicit "I" FDE** = entry rung of a bullseye title; Handshake logged before with a different role, this req/link is net-new; customer-facing AI-deploy fit | NEW_GRAD_USA |
| Equifax | Credit-bureau / data-analytics giant; very large public | Generative AI Engineer | https://equifax.wd5.myworkdayjobs.com/en-US/external/job/USA---Atlanta---One-Atlantic-Center/Generative-AI-Engineer_J00178093 | ~Jul 20 (21d age) | Silent, larger co — **verify** | **GenAI Engineer target title**; Atlanta; RAG/LLM fit; gap: no entry marker → seniority unverified, large-co immigration policy | NEW_GRAD_USA |
| Milwaukee Tool (TTI) | Power-tool / industrial-tech manufacturer; very large | **Applied Machine Learning Engineer I** — Advanced Eng & Technology | https://tti.wd1.myworkdayjobs.com/en-US/milwaukee/job/Brookfield-WI/Applied-Machine-Learning-Engineer-I---Advanced-Engineering---Technology_R75643 | ~Jul 13 (28d age) | Silent, larger co — **verify** | **Explicit "I" Applied MLE** — clean entry rung; Brookfield WI (onsite); applied-ML fit; gap: industrial/hardware ML domain, onsite | NEW_GRAD_USA |
| Amira Learning | K-12 reading-tutor AI (speech/NLP edtech); growth-stage startup | Machine Learning Engineer / AI Systems Engineer | https://job-boards.greenhouse.io/amiralearning/jobs/4333066009 | ~Jul 28 (13d age) | Silent, growth startup — likely OK | MLE/AI-Systems title at a funded AI edtech; speech/NLP applied-AI fit; gap: seniority marker absent | NEW_GRAD_USA |
| Pulsora | Enterprise sustainability / ESG data platform; growth-stage startup | Applied AI Engineer (US) | https://jobs.ashbyhq.com/pulsora%20inc/40114f0d-d976-43b6-867c-23e52d6c6fff | ~Jul 17 (24d age) | Silent, startup — likely OK | **Applied AI Engineer target title** at a funded enterprise-SaaS startup; end-to-end AI feature build fit; gap: ESG domain, seniority unverified | NEW_GRAD_USA |
| Arizent | B2B financial/professional media & info-services; mid-size | Data & AI Engineer | https://jobs.ashbyhq.com/arizent/5f246f2b-8cd1-41ec-916c-9ed37a6b07a5 | ~Jul 18 (23d age) | Silent, mid-size — likely OK, **verify** | "Data & AI Engineer" = DE + applied-AI blend, squarely on-profile; gap: seniority marker absent, media-data domain | NEW_GRAD_USA |
| The Brattle Group | Economic/financial litigation consulting; mid-large | Data and AI Engineer | https://job-boards.greenhouse.io/thebrattlegroup/jobs/4713471005 | ~Jul 16 (25d age) | Silent, mid-large — **verify** | Data+AI Engineer blend at an analytics-heavy consultancy; SQL/pipeline + applied-AI fit; gap: consulting-project scope, seniority unverified | NEW_GRAD_USA |
| Tyson Foods | Food/protein manufacturer (Fortune 100); very large | **Data Engineer I** | https://tysonfoods.wd5.myworkdayjobs.com/en-US/tsn/job/Tyson-on-Thompson---Springdale-Arkansas/Data-Engineer-I_R0475407-1 | ~Aug 7 (3d age) | Likely OPT-friendly (large routine-hiring enterprise), **verify** | **Explicit "I" DE**; Springdale AR (onsite); dbt/SQL/Airflow fit; gap: onsite rural AR, CPG/supply-chain domain | NEW_GRAD_USA |
| Varsity Brands | School spirit / sports & achievement products; large | **Data Engineer I** | https://varsitybrands.wd503.myworkdayjobs.com/en-US/ExternalCareerSite/job/TX---Farmers-Branch/Data-Engineer-I_JR114562 | ~Jul 31 (5d age) | Silent, larger co — **verify** | **TX in-state (Farmers Branch)** + explicit "I" DE — location + entry-level both strong; SQL/DE fit; gap: retail-data domain | NEW_GRAD_USA |
| AssistRX | Specialty-pharma patient-access tech; mid-large | Data Engineer | https://apply.workable.com/assist-rx/j/7F761604FA/ | ~Jul 31 (5d age) | Silent, mid-large — likely OK, **verify** | DE target; healthcare-tech; SQL/pipeline fit; gap: no entry marker → seniority unverified, healthcare-data domain | NEW_GRAD_USA |
| Striim | Real-time streaming data-integration platform; growth-stage | **Junior** Solutions Architect — MLOps & Real-Time Data Integration | https://job-boards.greenhouse.io/striiminc/jobs/5196023007 | ~Jul 25 (16d age) | Silent, growth startup — likely OK | **Explicit "Junior" + MLOps** (target entry-MLOps) at a streaming-data co; pipeline/real-time fit; gap: solutions-architect (customer-facing) not pure eng | NEW_GRAD_USA |
| Entegris | Semiconductor materials & purity solutions; large public | Specialist — AI Engineer | https://entegris.wd1.myworkdayjobs.com/en-US/entegriscareers/job/Bedford-MA/Specialist--AI-Engineer_REQ-13744 | ~Aug 6 (4d age) | Silent, larger co — **verify** | AI Engineer title at a large materials-science firm; Bedford MA; applied-AI fit; gap: "Specialist" level ambiguous (may be experienced), semiconductor domain | NEW_GRAD_USA |
| Commure | Healthcare-AI platform (clinical ops/agents); well-funded unicorn | Forward Deployed Engineer (Remote) | https://jobright.ai/jobs/info/6a344fb829c90c607e4de88c | Aug 4 (jobright cal) | Silent, growth — likely OK, **verify** | **FDE target + Remote** at a General-Catalyst-backed healthcare-AI unicorn; customer-facing AI deploy fit; gap: no entry marker → seniority unverified; **jobright link only (egress-blocked, unverifiable)** | jobright ENG |
| Fieldguide | AI for audit/advisory firms; Series-C startup | AI Engineer | https://jobright.ai/jobs/info/6a566414efb06a45240d5690 | Aug 5 (jobright cal) | Silent, startup — likely OK | AI Engineer target at a funded vertical-AI startup; end-to-end LLM feature fit; gap: seniority unverified; **jobright link only (unverifiable)** | jobright ENG |
| Kognitos | Natural-language business-automation AI; startup | Forward Deployed Engineer — **Associate** (Contract-to-Hire) | https://jobright.ai/jobs/info/6a72e8ee5049141ad172bb82 | Aug 4 (jobright cal) | Silent, startup — likely OK | **Explicit "Associate" FDE + contract-to-hire (in-scope)**; agentic-automation domain overlaps LangGraph work; gap: contract-to-hire, jobright link only (unverifiable) | jobright ENG |
| Flatiron Health | Oncology real-world-data health-tech (Roche); large | Applied AI Data Scientist — Product AI Team | https://jobright.ai/jobs/info/6a55508b4119652ff3864eaf | Aug 4 (jobright cal) | Silent, larger co — **verify** | **"Applied AI" DS on a Product AI team** — strong applied-AI title/fit; gap: no entry marker → seniority unverified, healthcare-data domain; jobright link only (unverifiable) | jobright ENG |
| Synechron | Fintech / financial-services IT consulting; large | **Junior AI Engineer** | https://jobright.ai/jobs/info/6a7273f602d93145bf894da5 | Aug 4 (jobright cal) | Silent, larger co — **verify** | **Explicit "Junior" AI Engineer**; Warren NJ; applied-AI + finance-domain fit; gap: consulting (may staff to client accounts), jobright link only (unverifiable) | jobright ENG |
| seoClarity | Enterprise SEO / search-analytics SaaS; mid-size | Data Analyst, AI & ML | https://jobright.ai/jobs/info/6a73fdc56a034212ea02a189 | Aug 4 (jobright cal) | Silent, mid-size — likely OK, **verify** | DA with an explicit AI/ML slant at a SaaS co; SQL/BI + applied-ML fit; Chicago hybrid; gap: seniority unverified, jobright link only | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| PlusAI (Plus) | Autonomous-trucking / self-driving AI; growth-stage | Data Engineer | https://jobright.ai/jobs/info/6a3994b16484fb75f2b327f2 | Aug 4 (jobright cal) | Silent, growth — likely OK | DE at an AV startup; pipeline fit; **no entry marker → seniority unverified**, AV-domain; jobright link only (unverifiable) | jobright ENG |
| Genpact | Global professional-services / digital-ops firm; very large | AI Engineer "4A" | https://jobright.ai/jobs/info/6a7340351ce9647cdbca6ed5 | Aug 4 (jobright cal) | Silent, larger co — **verify** | AI Engineer title but **"4A" band ambiguous** (may be experienced); IT-services shop → possible client-staffing; Atlanta; jobright link only | jobright ENG |
| Deloitte | Global consulting; very large | Logistics Data Analyst — Strategy & Transformation | https://jobright.ai/jobs/info/6a71f2d8e2b7476e7b21036b | Aug 4 (jobright cal) | Silent, larger co — **verify** | DA target at a large consultancy; SQL/BI fit; **no entry marker → seniority unverified**, consulting-project scope; jobright link only | jobright DA |
| North Carolina State University | R1 public university; large (H-1B cap-exempt) | Business Intelligence Analyst | https://jobright.ai/jobs/info/6a725711e2b7476e7b212e72 | Aug 4 (jobright cal) | Likely OPT-friendly (cap-exempt university), **verify** | Cap-exempt employer = lower visa risk; BI Analyst; Raleigh NC (onsite); **no entry marker → seniority unverified**, higher-ed-analytics niche | jobright DA |
| FedPoint | Long-term-care / benefits admin (federal LTC program); mid-size | **Associate** Data Analyst | https://jobright.ai/jobs/info/6a722bfe02d93145bf892fef | Aug 5 (jobright cal) | Unclear — **verify** (admins a federal benefits program → possible US-person clause) | Explicit "Associate" DA (entry) + Portsmouth NH hybrid; SQL/BI fit; **caveat: federal-benefits admin → verify no citizenship/background clause**; jobright link only | jobright DA |
| Mizuho | Global bank (Japanese-parent, US arm); very large | Data Engineer | https://jobright.ai/jobs/info/6a7375dc32ebbc14ffb4f177 | Aug 5 (jobright cal) | Silent, larger co — **verify** | DE target; NJ (onsite); SQL/pipeline fit; **no entry marker → seniority unverified**, banking-data domain; jobright link only | jobright ENG |
| Deluxe | Payments / business-services (checks → fintech); large | Data Scientist | https://jobright.ai/jobs/info/6a73341832ebbc14ffb4d88a | Aug 5 (jobright cal) | Silent, larger co — **verify** | DS target; NYC (onsite); ML/analytics fit; **no entry marker → seniority unverified**; jobright link only | jobright DA |
| Continuum Media | Media/advertising services; mid-size | Data Engineer | https://jobright.ai/jobs/info/6a626570c28982326de96810 | Aug 5 (jobright cal) | Silent, mid-size — likely OK, **verify** | DE target; Denver CO hybrid; pipeline fit; **no entry marker → seniority unverified**, ad-media domain; jobright link only | jobright ENG |
| AAA – The Auto Club Group | Auto-club / insurance member services; large | Business Intelligence Support Analyst (Remote) | https://jobright.ai/jobs/info/6a593f1763a8f619507c12ad | Aug 5 (jobright cal) | Silent, larger co — **verify** | BI Analyst + Remote; SQL/BI fit; **"Support Analyst" may skew ops/reporting** vs eng, seniority unverified; jobright link only | jobright DA |
| Lansing Building Products | Building-products distribution; mid-large | **Junior** Business Intelligence Analyst | https://jobright.ai/jobs/info/6a67c6da5d2a117fb9ced469 | Aug 4 (jobright cal) | Silent, mid-large — likely OK, **verify** | **Explicit "Junior" BI Analyst**; Richmond VA (onsite); Power BI/SQL fit; gap: distribution-analytics niche, onsite; jobright link only | jobright DA |
| Protect Democracy | Nonprofit (pro-democracy advocacy); small-mid | Data Scientist (Remote) | https://jobright.ai/jobs/info/6a6b2f72acb0a61f9dbbf9d8 | Aug 4 (jobright cal) | Silent, small nonprofit — likely OK, **verify** | DS + Remote; nonprofits sometimes can't sponsor/accommodate OPT — verify; mission-driven analytics, **no entry marker**; jobright link only | jobright DA |
| Boston Globe Media | Regional news-media org; mid-size | AI Solutions Specialist (**6+ month temporary**) | https://jobright.ai/jobs/info/6a72625745b6af1c30dbe737 | Aug 4 (jobright cal) | Silent, mid-size — **verify** | On-target "AI Solutions" title but **explicitly temporary (6+ mo)** → burns OPT runway on a non-FTE rung; Boston hybrid; jobright link only | jobright ENG |
| Weekday | Recruiting-intermediary posting on behalf of client cos; startup | Machine Learning Engineer — Model Eval & Experimentation | https://apply.workable.com/weekday-1/j/BF32A485B8/ | ~Jul 30 (11d age) | Unclear — **verify** | MLE title + on-target (eval/experimentation), but **Weekday is a recruiting intermediary → actual employer/visa stance opaque**; verify who the role is really for | NEW_GRAD_USA |
| EQL Tech | Early-stage CV/AI startup | **Founding** AI Engineer — Computer Vision | https://apply.workable.com/eqltech/j/82B0C510DF/ | ~Jul 28 (13d age) | Silent, startup — likely OK | AI Engineer title but **"Founding" → typically senior/high-ownership**; CV-heavy (candidate skews LLM/RAG not vision); tiny startup may not accommodate OPT | NEW_GRAD_USA |
| AutoStore | Warehouse-automation robotics; large | AI Engineer — HW Development | https://autostore.wd3.myworkdayjobs.com/en-US/autostore/job/Atlanta-USA/AI-Engineer---HW-Development_JR102615 | ~Jul 30 (11d age) | Silent, larger co — **verify** | AI Engineer title but **hardware-development-focused** → weaker fit for an LLM/RAG software profile; Atlanta | NEW_GRAD_USA |
| Bespoke Technologies | Opaque small IT/data vendor | Data Engineer Analyst — WDP | http://bespoketechinc.applytojob.com/apply/540EXNvUfv/Data-Engineer-Analyst-WDP | ~Jul 31 (5d age) | Unclear — **verify** | DE/analyst title but **opaque small vendor (staffing-shop risk pattern)** → verify legitimacy/scope before effort | NEW_GRAD_USA |
| Syncreon Consulting | IT staffing / consulting | Data Engineer (Snowflake/Databricks/dbt/ETL — **W2 independent consultant**) | https://jobs.smartrecruiters.com/SyncreonConsulting/744000140942829-data-engineer-snowflake-databrick-dbt-etl-w2-position-independent-consultant | ~Aug 1 (9d age) | Unclear — **verify** | **Strong dbt/ETL keyword match** BUT **W2/independent-consultant staffing posting** → bench/client-staffing risk; verify real placement before effort | NEW_GRAD_USA |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility. Net-new only (Klarity, Cedana, telli, Bild already logged)._
- **Bretton AI** — Forward Deployed Engineer: AI-agent platform for **financial services** (customers incl. Robinhood, Mercury, Gusto). https://www.ycombinator.com/companies/bretton-ai/jobs/E8Bd0s3-forward-deployed-engineer — **Best community fit this run:** FDE target + financial-AI domain maps directly onto the candidate's RAG/financial-intelligence flagship + LangGraph agent work. Seniority/visa unverified (403/egress-blocked).
- **Maywood** — Applied AI Engineer: LLMs + code-generation + intelligent agents embedded into CI/CD. https://www.ycombinator.com/companies/maywood/jobs/DV7GBKh-applied-ai-engineer — strong fit with the candidate's **fine-tuned-LLM-for-code-review** flagship. Seniority unverified.
- **Cotera** — Forward Deployed Engineer (AI): deploy enterprise AI agents, NY office. https://www.ycombinator.com/companies/cotera/jobs/FPIIOXR-forward-deployed-engineer-artificial-intelligence — FDE + agent-deploy fit. Seniority unverified.
- **Karumi** — AI/ML Applied Engineer: voice AI + browser automation + LLMs. https://www.ycombinator.com/companies/karumi/jobs/Ht5Bs00-ai-ml-applied-engineer — applied-AI/LLM fit. Seniority unverified.
- **Terra API** — AI Engineer: health/wearable data-integration API. https://www.ycombinator.com/companies/terra-api/jobs/0f5CP0r-ai-engineer — AI Engineer target; data-API domain. Seniority unverified.
- **Synthio Labs** — Forward Deployed Engineer, Product: deploy data-driven solutions in client environments. https://www.ycombinator.com/companies/synthio-labs/jobs/lXwyZPN-forward-deployed-engineer-product — FDE + data fit. Seniority unverified.
- **Avallon AI** — **Founding** Forward Deployed (Solutions) Engineer: customer-facing AI-agent implementation. https://www.ycombinator.com/companies/avallon-ai/jobs/EKbBPmB-founding-forward-deployed-engineer — FDE target, but **"Founding" → likely senior/high-ownership** (Tier-3-equivalent). Seniority unverified.

### Community / informal leads — HN "Ask HN: Who is hiring? (August 2026)" (thread 49156683; NAME-ONLY — mirrors egress-blocked, NO direct apply link retrievable)
_Logged honestly without fabricated URLs. Verify each on the company's own careers page. On-target titles surfaced in WebSearch snippets:_
- **Confido** — hiring **Applied AI Engineer** AND **MLOps Engineer** (plus backend/fullstack/infra) — building an "AI operating system for CPG brands." Two on-target titles; strongest HN lead. No stable per-post link retrievable (hnhiring.com egress-blocked).
- **Ojin** — Product Engineer, real-time AI voice agents on a distributed GPU fabric (small team). Adjacent (product-eng, applied-AI). Link not retrievable.
- **Strello Health** — AI voice agents for healthcare; post-seed, revenue-generating. Engineering roles; adjacent. Link not retrievable.
- **Interview Resources** — **Full-Stack AI Engineer**, remote, $250k seed. On-target title; adjacent (full-stack). Link not retrievable.
- **Hatchet** — Product engineers, open-source background-jobs infra. Adjacent (infra, not applied-AI). Link not retrievable.

### Recency note
All Tier-1/2/3 rows are inside the 30-day window (Jul 11 – Aug 10): NEW_GRAD_USA rows carry 3d–28d age stamps (~Jul 13 – Aug 7); jobright rows carry Aug 03–05 calendar dates. **YC + HN informal leads have NO verifiable post date (source egress-blocked) → recency-unverified, and are confined to their own community sections, NOT the dated tiers.** No dated lead falls outside the window, so no separate "Recency unverified" tier is needed beyond those community sections.

### Bonus — adjacent titles & search-vocabulary notes
- **New high-signal adjacent titles seen this run:** "Data & AI Engineer" (Arizent, Brattle), "AI Systems Engineer" (Amira), "Associate Engineer — Analytical AI Engineering" (BMS), "Solutions Architect — MLOps" (Striim), "AI Solutions Specialist" (Boston Globe). The **"Data & AI Engineer" / "...AI Engineering" blends** are an underused query — they surface DE+applied-AI hybrids that pure "AI Engineer" queries miss.
- **Entry-rung qualifiers that keep paying off:** "Associate / I / Junior" prefixes on FDE, DE, MLE, AI Engineer (this run: Associate DE Crum&Forster, DE I Tyson/Varsity, Applied MLE I Milwaukee, FDE I Handshake, Associate FDE Kognitos, Junior AI Eng BIP/Synechron). Grep these prefixes rather than the free word "entry-level."
- **Cap-exempt / lower-visa-risk bucket this run:** NC State University (BI Analyst) — universities remain the materially lower visa-risk employer; weight up when they appear.
- **TX in-state hits:** Varsity Brands (DE I, Farmers Branch) — closest-to-home dated lead this run.

### TODO / notes for next (daily) run
- **ADD `NEW_GRAD_USA.md` TO THE PERMANENT SPINE:** `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (HTTP 200) is now the **best single source** — real ATS apply links (greenhouse/ashby/workday/lever/icims/workable), age-stamped. Parse it every run. (Resolves the 07-11 TODO.)
- **REPO BRANCHES (confirmed this run):** `jobright-ai/2026-*-New-Grad` → **master**. `speedyapply/2026-AI-College-Jobs` + `2026-SWE-College-Jobs` + the `NEW_GRAD_USA.md` file → **main**.
- **STRUCTURAL BLOCKERS (re-confirmed, comprehensive):** JD verification is impossible on EVERY path — `WebFetch` = EGRESS_BLOCKED and `curl` = 000 for jobright.ai, ycombinator.com, ashbyhq.com, greenhouse.io, workable.com, icims.com, hnhiring.com. ⇒ all visa buckets are inferred; the candidate must open each link manually. Only `raw.githubusercontent.com` and `WebSearch` are reachable.
- **COMMUNITY CHANNELS THAT ACTUALLY WORK (for future daily runs):** (1) WebSearch `site:ycombinator.com/companies "<title>"` — refilled 7 net-new YC leads this run; run FDE + AI-Engineer queries every pass. (2) WebSearch the HN monthly "Who is hiring?" thread for company-name snippets (Aug thread = `49156683`) — yields names but NOT links. Reddit/Discord/Slack produced nothing minable (no working path).
- **CADENCE:** first run in ~30 days — the next daily run should expect near-total overlap with this entry; keep the net-new list short and do NOT pad.

---

## Run: 2026-08-12 17:15 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Jul 13 – Aug 12 2026)**. **Context:** the prior entry (2026-08-10, 2 days ago) was *also* a 30-day backfill (Jul 11 – Aug 10), so this window overlaps it ~93%. Every lead below is cross-checked against the **FULL** prior log (465 logged URLs / 340+ companies) by exact apply-link and by company+role; exact repeats dropped. Net-new is curated from what's genuinely new in the last 2 days plus in-window rows the 08-10 pass didn't surface — **not padded**.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (the best source — **real, stable ATS apply links**: greenhouse/ashby/workday/lever/icims/workable, age-stamped). Parsed all 385 rows; **fixed last run's implicit assumption** — rows come in BOTH 6-col (with Salary) and 5-col (no Salary) shapes, so a salary-requiring parser silently drops ~⅔; this run's parser is column-count-agnostic.
  - `jobright-ai/2026-Engineering-New-Grad` (**master**, 5,921 rows), `jobright-ai/2026-Data-Analysis-New-Grad` (**master**, 318 rows), `jobright-ai/2026-Business-Analyst-New-Grad` (**master**). jobright rows carry calendar dates (Aug 05–12 visible; tracker caps depth to recent days).
- **WebSearch (works):** YC `site:ycombinator.com/companies` for FDE / Applied-AI / Data-Eng (4 queries); HN **"Ask HN: Who is hiring? (August 2026)"** thread `49156683` (snippets only, 3 queries).
- **JD VERIFICATION STILL IMPOSSIBLE ON EVERY PATH (re-confirmed this run):** `curl` = `000` and `WebFetch` = `EGRESS_BLOCKED` for **jobright.ai, jobs.ashbyhq.com, job-boards.greenhouse.io** (tested live), and by prior-run record for workday/workable/icims/lever/oracle/smartrecruiters/ycombinator/hnhiring.com/nchelluri.github.io. **I could not read a single JD body.** ⇒ **EVERY visa bucket below is INFERRED from company type + role, NOT from JD text; every seniority marker comes from the title string only.** The candidate must open each link manually to confirm sponsorship/YoE/clearance.
- **HN mirrors:** `nchelluri.github.io/hnjobs/` and `hnhiring.com` both **egress-blocked** again — thread is confirmed LIVE (id `49156683`) and searchable via WebSearch, but **no per-post direct apply link is retrievable**. HN on-target snippets this run were senior/government (Statecraft FDE Sr/Staff — "AI workforce for US Government" → likely US-person; an unnamed Chelsea-NYC AI shop at $200–350k) → nothing new/logged from HN.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound:** unchanged — no machine-readable path; aggregator landing pages only; no founder/recruiter post with a stable direct link surfaced. Nothing logged from them.
- **Recency:** NEW_GRAD_USA rows carry day-age stamps (0d–29d → ~Jul 14 – Aug 12, all in window). jobright rows carry Aug 05–12 calendar dates (all in window). YC community leads have NO verifiable post date (source egress-blocked) → recency-unverified, confined to their own section. No dated lead falls outside 30 days, so no separate "Recency unverified" tier is needed beyond the community section.
- **Excluded by hard filter this run (logged so future runs don't re-surface):** *Defense/federal/clearance:* Booz Allen (Agentic AI Eng — Annapolis Junction; AI/ML Engineer Junior — Wharton NJ; AI Engineer-Mid — San Antonio; Human Capital DA — Chantilly; Data Scientist — Arlington), ManTech (DS), Constellis (DA — Lakewood), MetroStar (Assoc DE), ECS (Jr DE), Chenega MIOS (DA), Halvik (BI Specialist), Guidehouse (DE — San Antonio), The Aerospace Corporation (Jr SW & Data Eng — El Segundo), Prometheus Computing (DS), VSolvit (DS I), KSA Integration (AI Data Analyst Jr), Voyager Technologies (Supply Chain DA), Aquila Hash (DA — data-center). *Trading-floor / prop-quant / hedge-fund:* Citadel + Citadel Securities (all Quant Trader/Researcher/ML Researcher — PhD/trading-floor), Belvedere Trading, Five Rings, Akuna Capital, Bridgewater (Research Assoc — Equities DE), Bracebridge Capital (ML Analyst). *FAANG-tier / ITAR / handled-via-referral:* all TikTok/ByteDance/Amazon/AWS/Google/Adobe/Salesforce rows, SpaceX (Applied AI Starlink — ITAR), Roblox (SWE Data Eng — no entry marker). *Non-US:* Loblaw (Brampton ON), BMO (Toronto), IDEX (Vancouver), Deloitte (Perth AU), Rodan Energy (Mississauga co-op), Emergent (Bangalore). *PhD/research/postbac:* SentiLink (Applied Scientist — PhD; kept in Tier 3 as it says "New Grad"), Figma (DS Core Data — PhD), Argonne (Postbac ML). *Co-op / student intern (candidate grads May 2026):* SharkNinja (Applied AI & Analytics Co-op). *Staffing-shop / opaque / already-logged-same-link:* OmegaHires (×2, applytojob), CodeVertex Operations (Entry-Level DA — opaque remote), Daily Management Resorts / Blueberry Hill LitCon (opaque remote DA), Tata Consultancy Services (AI/GenAI FDE, AI Engineer, Analytics DE — client-staffing/H-1B model), Genpact (AI Engineer 4A — **already logged 08-10**), UST / UST HealthProof (DE — **already logged**), Syncreon Consulting (W2 independent consultant — **already logged 08-10**, link only differs by `?oga=true`), Bespoke Technologies (**already logged 08-10**).

### Tier 1 — Hot & strong fit (net-new, DIRECT verifiable-domain ATS link)
_Explicit entry marker (New Grad / Associate / I) AND strong applied-AI/target title + commercial (non-defense, non-FAANG) + in-window + real stable ATS link. Visa INFERRED (no JD readable)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Rocket Companies (Quicken Loans) | Mortgage / consumer fintech; large public | **Machine Learning Engineer I** | https://quickenloans.wd5.myworkdayjobs.com/en-US/rocket_careers/job/Lake-Vista-TX/Machine-Learning-Engineer-I_R-084092 | ~Aug 11 (1d age, NEW_GRAD_USA) | Silent, larger co — **verify** | **TX in-state (Lake Vista/DFW) + explicit "I" MLE** — location + entry-level both strong; Python/ML deploy fit; gap: mortgage-fintech domain, large-co immigration policy unread. (Rocket logged before only with a Detroit MLE — this TX req/link is net-new.) | NEW_GRAD_USA |
| SavvyMoney | Credit-score & financial-wellness SaaS for banks/credit-unions; mid-size | **AI Engineer** (CA or USA Remote) | https://jobs.ashbyhq.com/savvymoney/f809e324-ceb0-41d9-aa04-f09767ae4313 | ~Aug 12 (0d age) | Silent, mid-size — likely OK, **verify** | **AI Engineer target title + fully Remote-US** at a fintech — maps onto the flagship RAG/financial-intelligence platform; remote removes relocation friction; gap: seniority marker absent (JD egress-blocked) | NEW_GRAD_USA |
| T-Mobile | Telecom carrier; large public (non-FAANG) | **Associate AI Engineer** (2 open reqs) | https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Bellevue-Washington/Associate-AI-Engineer_REQ368120 · REQ354075 | ~Aug 11 (1d age) | Silent, larger co — **verify** | **Explicit "Associate" AI Engineer** — clean entry rung, enterprise applied-AI; Bellevue WA. (T-Mobile logged before only with an Overland-Park req; these two Bellevue reqs are net-new.) gap: large-co policy unread | NEW_GRAD_USA |

### Tier 2 — Worth a look (net-new; caveat = seniority and/or visa unverified, no JD readable)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Zest AI | AI credit-underwriting platform for lenders; growth-stage | **Data Analyst** | https://job-boards.greenhouse.io/zestai/jobs/6135604004 | ~Aug 6 (6d age) | Silent, growth startup — likely OK | DA at an **AI-first fintech** — strong domain overlap with the financial-intelligence flagship; SQL/BI fit; gap: seniority marker absent | NEW_GRAD_USA |
| DataVisor | Fraud-detection / AML AI SaaS; mid-size | **Data Scientist — AI Solutions** | https://apply.workable.com/datavisor-jobs/j/FC5ABB4A50/ | ~Aug 5 (7d age) | Silent, mid-size — likely OK, **verify** | "AI Solutions" DS — applied-AI + anomaly-detection fit (candidate has anomaly-detection projects); gap: seniority marker absent. (DataVisor logged before with a different role — this req/link net-new.) | NEW_GRAD_USA |
| RVO Health | Digital-health media (Healthline / Optum Perks; RedVentures×Optum JV); large | **Data Analyst — People Analytics** | https://job-boards.greenhouse.io/rvohealth/jobs/4721689005 | ~Aug 8 (4d age) | Silent, larger co — **verify** | **People Analytics = explicit target title**; SQL/BI fit; gap: HR-data niche, large-co policy unread | NEW_GRAD_USA |
| EquipmentShare | Construction-equipment rental + telematics platform; growth-stage | **Data Analyst — People** | https://www.equipmentshare.com/careers/openings/?gh_jid=8091776 | ~Jul 28 (15d age) | Silent, growth co — likely OK, **verify** | **People-analytics DA** (target title); SQL/BI fit; gap: HR-data niche. (EquipmentShare logged before with a different gh_jid — this role/link net-new.) | NEW_GRAD_USA |
| USC (Univ. of Southern California) | R1 private university; large — **H-1B cap-exempt** | **Business Data Analyst** | https://usc.wd5.myworkdayjobs.com/en-US/externalusccareers/job/Los-Angeles-CA---University-Park-Campus/Business-Data-Analyst_REQ20178458 | ~Aug 10 (2d age) | **Likely lower visa-risk (cap-exempt employer)**, verify | Cap-exempt university = materially lower visa risk; Business/Data Analyst; SQL/BI fit; gap: higher-ed-analytics niche, onsite LA | NEW_GRAD_USA |
| Emory University | R1 private university; large — **H-1B cap-exempt** | **Data Analyst — Rollins School of Public Health** | https://staff-emory.icims.com/jobs/170084/data-analyst---rollins-school-of-public-health/job | ~Jul 31 (12d age) | **Likely lower visa-risk (cap-exempt)**, verify | Cap-exempt university; public-health data analytics; SQL/BI fit; gap: academic/public-health niche, onsite Atlanta | NEW_GRAD_USA |
| Sunwater Capital (Legis1) | Legislative & regulatory data-intelligence product; small-mid | **Junior Data Analyst — Legis1** | https://jobs.lever.co/sunwatercapital/8f57e7a2-250e-4b84-8a01-d3c186361003 | ~Aug 7 (5d age) | Silent, small-mid — likely OK | **Explicit "Junior" DA** at a data-product shop; SQL/BI + civic-data fit; gap: legislative-data niche, N. Bethesda MD | NEW_GRAD_USA |
| Restaurant Brands International | Parent of Burger King/Tim Hortons/Popeyes; Fortune 500 | **Data Engineer I — Burger King** | https://rbi.wd3.myworkdayjobs.com/en-US/rbi_external_career_site/job/Corp---Miami-Corporate-Office/Data-Engineer-I--Burger-King_R3622 | ~Aug 7 (5d age) | Silent, larger co — **verify** | **Explicit "I" DE**; dbt/SQL/Airflow fit; Miami; gap: QSR/retail-data domain, large-co policy | NEW_GRAD_USA |
| Walt Disney | Media/entertainment; very large public (non-FAANG) | **Data Engineer I** | https://disney.wd5.myworkdayjobs.com/en-US/disneycareer/job/Santa-Monica-CA-USA/Data-Engineer-I_10147074 | ~Aug 6 (6d age) | Silent, larger co — **verify** | **Explicit "I" DE** at a marquee media co; SQL/pipeline fit; Santa Monica; gap: large-co immigration policy unread | NEW_GRAD_USA |
| GreenSky (Goldman-adjacent) | Point-of-sale consumer-lending fintech; large | **Data Analyst — Compliance Testing** | https://careers-greensky.icims.com/jobs/5181/data-analyst---compliance-testing/job | ~Aug 11 (1d age) | Silent, larger co — **verify** | DA at a fintech; SQL/BI fit; gap: compliance-testing skew (audit/reporting) vs applied-AI, large-co policy | NEW_GRAD_USA |
| Western Alliance Bank | Regional commercial bank; large | **Data Analyst — Analytics & Reporting** | https://westernalliancebank.wd5.myworkdayjobs.com/en-US/wab/job/Phoenix-AZ/Analyst---Analytics---Reporting_R13175 | ~Aug 1 (11d age) | Silent, larger co — **verify** | DA/analytics-reporting; SQL/BI fit; Phoenix; gap: banking-reporting skew, seniority marker absent | NEW_GRAD_USA |
| Thorlabs | Photonics / optical-instruments manufacturer; large private | **Data Analyst I** | https://apply.workable.com/thorlabs/j/6D087ACB75/ | ~Jul 30 (13d age) | Silent, larger co — likely OK, **verify** | **Explicit "I" DA**; SQL/BI fit; Newton NJ (onsite); gap: manufacturing-data niche | NEW_GRAD_USA |
| Kemper | Insurance (auto/life/health); large public | **Associate — Audit Data Analyst** | https://kemper.wd5.myworkdayjobs.com/en-US/kemper_careers/job/Chicago-Illinois/Associate--Audit-Data-Analyst_R-26-0036275 | ~Jul 31 (12d age) | Silent, larger co — **verify** | **Explicit "Associate" DA**; SQL/BI fit; Chicago; gap: internal-audit skew vs applied-AI | NEW_GRAD_USA |
| S&P Global | Financial information / ratings / data; very large public | Machine Learning Engineer | https://spgi.wd5.myworkdayjobs.com/en-US/spgi_internal/job/New-York-NY/Machine-Learning-Engineer_330796 | ~Jul 27 (16d age) | Silent, larger co — **verify** | MLE target title at a financial-data giant; ML fit; **no entry marker → seniority unverified**; NYC; large-co policy | NEW_GRAD_USA |

### Tier 2 (cont.) — jobright-sourced (target title + in-window, but **jobright link only = unverifiable / egress-blocked**)
_These carry only a `jobright.ai/jobs/info/…` redirect (not a raw ATS link) and jobright is egress-blocked, so the link cannot be verified this run — treat as leads to confirm on the company's own careers page. Company+role are net-new vs the full log._

| Company | What they do / size | Role | Direct link (jobright, unverifiable) | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Nextdoor | Neighborhood social network; large public (non-FAANG) | **Machine Learning Engineer — New Grad 2026** | https://jobright.ai/jobs/info/6a762fa44817aa43070472cc | Aug 10 (jobright cal) | Silent, larger co — **verify** | **Dallas TX (local) + explicit "New Grad" MLE** — location + level both bullseye; strongest jobright lead this run; gap: link unverifiable (open Nextdoor careers directly), large-co policy | jobright ENG |
| CrowdStrike | Endpoint/cloud cybersecurity; large public | **Engineer I, Data Scientist — New Grad** (Hybrid) | https://jobright.ai/jobs/info/6a5e7403270e3033b045e028 | Aug 11 (jobright cal) | Silent, larger co — **verify** | **Explicit "I" + New Grad** DS; Sunnyvale; ML/analytics fit. (CrowdStrike logged before only with an Agentic-AI Eng role — this DS req is net-new.) gap: link unverifiable, large-co policy | jobright ENG |
| Oscar Health | Health-insurance tech ("Hyperion" platform); large public | **Data Scientist I** | https://jobright.ai/jobs/info/6a7b6ee877e6b569c61c0754 | Aug 12 (jobright cal) | Silent, larger co — **verify** | **Explicit "I" DS**; NYC hybrid; ML/analytics fit. (Oscar logged before with a different role — net-new.) gap: link unverifiable, healthcare-payer domain | jobright DA |
| SewerAI | Infrastructure-inspection CV/AI (sewer/pipe); startup | **Junior Analytics Engineer** (Remote) | https://jobright.ai/jobs/info/6a6be55f5c54bc4752ceb8d1 | Aug 8 (jobright cal) | Silent, small startup — likely OK | **Explicit "Junior" Analytics Engineer + Remote** — dbt/SQL analytics-eng half of the profile; low visa risk. (SewerAI logged before with a different role — net-new.) gap: link unverifiable | jobright ENG |
| Constant Contact | SMB email/digital-marketing SaaS; large private | **Analytics Engineer** | https://jobright.ai/jobs/info/6a5a7baa4da96a42cfd96389 | Aug 8 (jobright cal) | Silent, larger co — likely OK, **verify** | Analytics-Engineer target title; dbt/SQL fit; Waltham MA hybrid; gap: link unverifiable, seniority marker absent | jobright ENG |
| Rivian | EV manufacturer; large public | **Analytics Engineer — Service Parts** | https://jobright.ai/jobs/info/6a7760917b3417772adea4d0 | Aug 8 (jobright cal) | Silent, larger co — **verify** | Analytics-Engineer target title; dbt/SQL fit; Plymouth MI (onsite). (Rivian logged before with different roles — net-new.) gap: link unverifiable, supply-chain-parts niche | jobright ENG |
| Achieve | Consumer fintech (debt resolution / personal loans); large | **Data Scientist (AHL)** (Remote) | https://jobright.ai/jobs/info/6a67e069872eb74f9eadb880 | Aug 10 (jobright cal) | Silent, larger co — likely OK, **verify** | DS + **Remote** at a fintech; ML/analytics fit; gap: link unverifiable, no entry marker → seniority unverified | jobright DA |
| Yes Energy | Power-market data & analytics; mid-size | **Business Intelligence Analyst I** | https://jobright.ai/jobs/info/6a79f172b17cba5690364726 | Aug 10 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "I" BI Analyst** (target title); SQL/BI fit; Boston hybrid; energy-data domain; gap: link unverifiable | jobright DA |
| HUB International | Insurance brokerage; large | **Business Intelligence Associate** | https://jobright.ai/jobs/info/6a79e863a26ccc369f83b5a6 | Aug 10 (jobright cal) | Silent, larger co — **verify** | **Explicit "Associate" BI**; SQL/BI fit; Norwell MA hybrid; gap: link unverifiable, insurance-reporting skew | jobright DA |
| iFIT | Connected-fitness (NordicTrack/ProForm); large private | **Junior Salesforce AI Engineer** (Remote) | https://jobright.ai/jobs/info/6a585c039838a11e5d8379d5 | Aug 11 (jobright cal) | Silent, larger co — likely OK, **verify** | **Explicit "Junior" AI Engineer + Remote**; applied-AI fit; gap: Salesforce-platform-specific, link unverifiable | jobright ENG |
| Axos Bank | Digital-first bank; mid-large | Data Engineer (JBATA program) | https://jobright.ai/jobs/info/6a7ba17cecf5194164fbf536 | Aug 11 (jobright cal) | Silent, larger co — **verify** | DE target; SQL/pipeline fit; San Diego; "JBATA" suggests a rotational/associate track; gap: link unverifiable, seniority unclear | jobright ENG |
| iTradeNetwork | Food/perishables supply-chain SaaS; mid-size | AI/ML Software Engineer | https://jobright.ai/jobs/info/6a54c43b82ab8a43579ce85f | Aug 11 (jobright cal) | Silent, mid-size — likely OK, **verify** | AI/ML SWE; applied-ML fit; SF Bay hybrid; gap: link unverifiable, seniority marker absent | jobright ENG |
| Mayo Clinic | Healthcare / academic medical center; very large | AI-ML Engineer — Finance | https://jobright.ai/jobs/info/6a7a2c48bb6ca93ae561a3ea | Aug 10 (jobright cal) | Silent, larger co — likely OK, **verify** | AI/ML Engineer in a Finance function; applied-ML + finance-analytics fit; Rochester MN hybrid; gap: link unverifiable, seniority unclear | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| SentiLink | Identity-fraud prevention for fintechs; growth-stage | Applied Scientist — **PhD** New Grad | https://jobs.ashbyhq.com/sentilink/cbe2397c-5e7a-4649-a8c0-07e5d1204e82 | ~Aug 9 (3d age) | Silent, growth startup — likely OK | Applied-Scientist target title + fintech-fraud domain fit, BUT **explicitly "PhD"** → candidate is MS; JD unreadable to confirm MS-acceptable | NEW_GRAD_USA |
| FanDuel | Sports-betting / iGaming; large public | Data Scientist | https://jobright.ai/jobs/info/6a7a53f1ab1385611f8feb76 | Aug 10 (jobright cal) | Silent, larger co — **verify** | DS fit BUT regulated-gaming (**state gaming-license/background step**) + no entry marker → seniority unverified; NYC; link unverifiable | jobright DA |
| WEX | Payments / fleet / corporate-spend fintech; large public | Fraud / Credit Data Scientist — Risk Solutions | https://jobright.ai/jobs/info/6a58e240686b4755d1e0cf1b | Aug 8 (jobright cal) | Silent, larger co — **verify** | DS + Remote + fraud/credit domain fit BUT **no entry marker → seniority unverified**; link unverifiable | jobright DA |
| NXP Semiconductors | Automotive/edge semiconductors; large public | AI/ML-driven ASIC Design & Implementation Automation Engineer | https://nxp.wd3.myworkdayjobs.com/en-US/careers/job/Austin-Oakhill-Office/AI-ML-driven-ASIC-Design-and-Implementation-Automation-Engineer_R-10065561 | ~Aug 10 (2d age) | Silent, larger co — **verify** | AI/ML title BUT **applied to ASIC/hardware design automation** → weak fit for an LLM/RAG software profile; Austin TX (local though); semis domain | NEW_GRAD_USA |
| Capgemini | Global IT consulting; very large | Junior Software Engineer — Python + Gen AI | https://jobright.ai/jobs/info/6a7a021cab1385611f8fcd0e | Aug 11 (jobright cal) | Silent, larger co — **verify** | **"Junior" + Python + GenAI** appealing BUT consulting → likely client-staffing/bench model; Columbia SC; link unverifiable | jobright ENG |
| Weekday | Recruiting-intermediary posting for client cos; startup | LLM Red Team Specialist — Failure Modes & Edge Cases | https://apply.workable.com/weekday-1/j/DFC4380908/ | ~Aug 1 (11d age) | Unclear — **verify** | On-target LLM/eval title BUT **Weekday is a recruiting intermediary → actual employer/visa stance opaque**; verify who the role is really for | NEW_GRAD_USA |
| Jobgether | Job-matching intermediary/aggregator; startup | Java Gen AI Engineer | https://jobs.lever.co/jobgether/9f57e1ee-4628-45de-9888-df6acf52f710 | ~Aug 11 (1d age) | Unclear — **verify** | GenAI title BUT **aggregator/intermediary posting → real employer opaque**; Java-heavy (candidate skews Python); verify legitimacy | NEW_GRAD_USA |
| Mortenson | Construction / builder; large | Associate Data Scientist — Estimating | https://jobright.ai/jobs/info/6a7a1e1fbb6ca93ae561a025 | Aug 10 (jobright cal) | Silent, larger co — likely OK, **verify** | **Explicit "Associate" DS** BUT construction-estimating niche (domain-heavy); Minneapolis hybrid; link unverifiable | jobright DA |
| Zoomph | Sports/sponsorship analytics SaaS; small-mid | Associate Data Analyst (Remote) | https://jobright.ai/jobs/info/6a77e7e867a1ad0bc53cd14d | Aug 8 (jobright cal) | Silent, small-mid — likely OK | **Explicit "Associate" DA + Remote** BUT sports-sponsorship-analytics niche; link unverifiable | jobright DA |
| Brighton Jones | Wealth-management firm; mid-size | Business Intelligence Analyst | https://jobright.ai/jobs/info/6a7b54d0ecf5194164fbd509 | Aug 11 (jobright cal) | Silent, mid-size — likely OK, **verify** | BI Analyst target title BUT wealth-mgmt-reporting skew; Seattle; **no entry marker**; link unverifiable | jobright DA |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility. **Net-new only** (Bretton, Maywood, Cotera, Karumi, Terra API, Synthio, Avallon, FurtherAI, Soff, Kastle, Delve, Model ML, Klarity, Cedana, telli, Bild already logged)._
- **Variance** — Forward Deployed AI Engineer: AI agents investigating billions of events/day to fight fraud & abuse; FDE owns product implementation into customer data backends. https://www.ycombinator.com/companies/variance/jobs/0BmwPv6-forward-deployed-ai-engineer — **Best community fit this run:** FDE target + fraud/anomaly domain maps onto the candidate's anomaly-detection + agent work. Seniority/visa unverified.
- **Veritus** — Forward Deployed Software Engineer: client-facing role scaling AI voice agents, translating real-world requirements into production agents. https://www.ycombinator.com/companies/veritus/jobs/ikiycL5-forward-deployed-software-engineer — FDE + agent-deploy fit. Seniority unverified.
- **Cozmo AI** — Forward Deployed Engineer: deploy/integrate AI-agent product in customer environments. https://www.ycombinator.com/companies/cozmo-ai/jobs/yZj5zoB-forward-deployed-engineer — FDE + agent fit. Seniority unverified.
- **Dex (joindex)** — **AI Engineer Intern** (open to new grads): LLMs + browser-native AI. https://www.ycombinator.com/companies/joindex/jobs/fysveVu-ai-engineer-intern — **in-scope intern**; applied-AI/LLM fit. Seniority/timing unverified (candidate grads May 2026 — confirm intern-to-FTE or post-grad-eligible).
- **Slash** — Data Engineer – Analytics: build dashboards + internal analytics stack on **dbt + Metabase** (fintech, business banking). https://www.ycombinator.com/companies/slash/jobs/EO9An7z-data-engineer-analytics — near-exact dbt/analytics-eng stack match. Seniority unverified (snippet gave no YoE).

### Bonus — adjacent titles & search-vocabulary notes
- **Parser fix worth carrying forward:** NEW_GRAD_USA rows come in **5-col (no salary) AND 6-col (salary)** shapes. A salary-anchored regex silently drops the salary-less rows (which is where most non-quant startup roles live — e.g. LiteLLM). Parse by splitting on `|` and locating the apply-`<img>` cell + the trailing `\d+d` age cell, not by fixed column positions.
- **"People Analytics" / "…— People" DA roles are live and on-target** (RVO Health, EquipmentShare this run) — grep `people analytics` / `human capital` (the latter often flags a *defense* HR-analytics role → screen for clearance, e.g. Booz Allen Human Capital DA excluded this run).
- **Cap-exempt universities keep surfacing entry DA/BI roles** (USC, Emory this run) — remain the materially lower visa-risk bucket; weight up.
- **TX in-state hits this run:** Rocket/Quicken MLE I (Lake Vista/DFW — Tier 1), Nextdoor MLE New Grad (Dallas — jobright), NXP ASIC (Austin — Tier 3). DFW MLE roles are the closest-to-home leads.
- **YC FDE pipeline is the most reliable community refill** — `site:ycombinator.com/companies "Forward Deployed Engineer"` returned 4 net-new (Variance/Veritus/Cozmo/plus already-logged FurtherAI) — run it every pass; the FDE+financial/fraud-AI subset is the tightest fit for this candidate.

### TODO / notes for next (daily) run
- **SPINE UNCHANGED & CONFIRMED:** `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (best; real ATS links) + `jobright-ai/2026-*-New-Grad` (**master**) + `speedyapply` mains. Only `raw.githubusercontent.com` and `WebSearch` are reachable.
- **STRUCTURAL BLOCKER PERSISTS (re-confirmed live this run):** every JD/ATS host egress-blocked (`curl`=000 / `WebFetch`=EGRESS_BLOCKED): jobright.ai, ashbyhq.com, greenhouse.io, + (by record) workday/workable/icims/lever/oracle/smartrecruiters/ycombinator/hnhiring.com/nchelluri.github.io. ⇒ all visa buckets inferred; candidate must open each link manually. No new readable path found.
- **HN thread live** (Aug = `49156683`) but mirrors all egress-blocked → names-only via WebSearch, no links; this run HN surfaced only senior/government roles → nothing logged. Keep it a low-yield check.
- **jobright-only rows are a knowingly-degraded source:** the redirect links can't be verified while jobright is egress-blocked. Prefer NEW_GRAD_USA raw-ATS rows; log jobright rows only when company+role are net-new and clearly on-target, always flagged unverifiable (as above).

---
## Run: 2026-08-16 17:20 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Jul 17 – Aug 16 2026)**. **Context:** the prior two entries (2026-08-10 and 2026-08-12) were *also* 30-day backfills, so this window overlaps them ~85–90%. Every lead below is cross-checked against the **FULL** prior log (510 logged URLs / 340+ companies, plus jobright IDs and company+role pairs) by exact apply-link, jobright-ID, and company+role; exact/effective repeats dropped. Net-new is curated from what's genuinely new in the last ~4 days plus in-window rows the prior passes didn't surface — **not padded**.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` — **the best source (real, stable ATS apply links**: greenhouse/ashby/workday/lever/icims/workable/smartrecruiters, age-stamped). Parsed all 387 rows; column-count-agnostic parser (5-col & 6-col shapes). **NOTE: the tracker has rolled to the 2027 new-grad cycle** ("2027 USA AI New Graduate Positions") — age stamps (days-since-post) remain valid, so the 30-day filter still holds.
  - `speedyapply/2026-SWE-College-Jobs/main/NEW_GRAD_USA.md` (619 rows scanned for AI/ML/data titles).
  - `jobright-ai/2026-Engineering-New-Grad` (**master**, ~5.9k rows), `jobright-ai/2026-Data-Analysis-New-Grad` (**master**), `jobright-ai/2026-Business-Analyst-New-Grad` (**master**). jobright rows carry calendar dates; tracker depth caps at ~Aug 09–16 this pull (all in window).
- **WebSearch (works):** YC `site:ycombinator.com/companies` for **FDE / AI-Engineer / Data-Engineer** (3 queries); HN **"Ask HN: Who is hiring? (August 2026)"** thread `49156683` (snippets only); 2 general OPT/entry queries.
- **JD VERIFICATION STILL IMPOSSIBLE ON EVERY PATH (re-confirmed live this run):** `curl` = `000` and `WebFetch` = `EGRESS_BLOCKED` for **jobright.ai, jobs.ashbyhq.com, job-boards.greenhouse.io, www.ycombinator.com, and www.optnation.com** (all tested live this run), plus by prior-run record workday/workable/icims/lever/oracle/smartrecruiters/hnhiring.com/nchelluri.github.io. **I could not read a single JD body.** ⇒ **EVERY visa bucket below is INFERRED from company type + role, NOT from JD text; every seniority marker comes from the title string only.** The candidate must open each link manually to confirm sponsorship/YoE/clearance.
- **Only `raw.githubusercontent.com` + `WebSearch` are reachable.** No new readable path found this run. Tested a *new* host — `optnation.com` (an OPT-focused board that surfaced a Dallas lead via WebSearch) — also **egress-blocked**, so that lead's JD is unverifiable too (logged with its direct link in the informal section, flagged).
- **HN thread:** live (`49156683`) but all mirrors egress-blocked → names-only via WebSearch; this run surfaced only Bucket Robotics (full-stack CV), a senior Ruby/EM role, and Sitewire (construction-finance, remote) → **nothing on-target for an applied-AI new grad; nothing logged.** Keep it a low-yield check.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In:** unchanged — no machine-readable path; aggregator landing pages only; **NOT covered** beyond incidental WebSearch snippets. No founder/recruiter post with a stable direct link surfaced this run.
- **Recency:** NEW_GRAD_USA rows carry day-age stamps (1d–29d → ~Jul 18 – Aug 15, all in window). jobright rows carry Aug 09–16 calendar dates (all in window). YC community leads have NO verifiable post date (source egress-blocked) → recency-unverified, confined to their own section. No dated lead falls outside 30 days, so no separate "Recency unverified" tier is needed beyond that section.
- **Effective-duplicate YC links caught & DROPPED (same company+role already logged, even where the job-slug differed):** Luminai (FDE — same link), Aravolta (FDE — same link), Artisan (Data Engineer — same link), Cekura (FDE US — logged with a different slug, same role), Paragon/deployparagon (Founding FDE — already excluded).

### Tier 1 — Hot & strong fit (net-new, DIRECT verifiable-domain ATS link)
_Explicit entry marker (New/University Grad / Associate / Junior / I) AND strong applied-AI/target title + commercial (non-defense, non-FAANG) + in-window + real stable ATS link. Visa INFERRED (no JD readable)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| General Motors | Automotive OEM; very large public (non-FAANG) | **Machine Learning Engineer, AI Inference Solutions (University Grad)** | https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Sunnyvale-California-United-States-of-America/Machine-Learning-Engineer--AI-Inference-Solutions--University-Grad-_JR-202610103 | ~Aug 13 (3d age, NEW_GRAD_USA) | Silent, larger co — **verify** | **Explicit "University Grad" + MLE + AI-inference** (applied-AI/model-serving, squarely on-profile); GM logged before only with other roles — this req/link is net-new; gap: large-co immigration policy unread, Sunnyvale onsite | NEW_GRAD_USA |
| Kyndryl | IT infrastructure services (IBM spinoff); very large public | **Early Career Consult Program — Associate AI Engineer** | https://kyndryl.wd5.myworkdayjobs.com/en-US/kyndrylprofessionalcareers/job/USDALFRI---Dallas-Frisco-AI-HUB-FRI/Early-Career-Consult-Program---Associate-AI-Engineer_R-66739-2 | ~Aug 13 (3d age) | Silent, larger co — **verify** | **TX in-state (Dallas/Frisco AI HUB) + explicit "Associate" + "Early Career Program"** — location + entry-level both bullseye; applied-AI fit; gap: IT-services shop → possible client-staffing, large-co policy | NEW_GRAD_USA (jobright confirms) |
| Morgan Stanley | Global investment bank / wealth mgmt; very large public | **Junior Data Analyst** | https://ms.wd5.myworkdayjobs.com/en-US/external/job/Dallas-Texas-United-States-of-America/Data-Analyst_PT-JR040220 | ~Aug 14 (2d age) | Silent, larger co — **verify** | **TX in-state (Dallas) + explicit "Junior" DA** — location + level both strong; SQL/BI fit; (MS logged before only with senior/quant roles — this junior req is net-new); gap: bank-reporting skew, large-co policy | NEW_GRAD_USA (jobright confirms) |

### Tier 2 — Worth a look (net-new; DIRECT ATS link; caveat = seniority and/or visa unverified, no JD readable)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Abacus Insights | Healthcare-data interoperability / integration SaaS; growth-stage | **Associate Data Engineer** (Remote — USA) | https://boards.greenhouse.io/abacusinsights/jobs/8674746002 | ~Aug 5 (11d age) | Silent, growth startup — likely OK | **Explicit "Associate" DE + Remote-US** — dbt/SQL/pipeline core fit; remote removes relocation friction; healthcare-data domain; gap: seniority confirmed only by title | NEW_GRAD_USA |
| Neogen | Food-safety & animal-genomics diagnostics; large public | **Data Analyst I** | https://neogen.wd5.myworkdayjobs.com/en-US/neogencareers/job/Lincoln-NE/Data-Analyst-I_REQ-10958 | ~Aug 14 (2d age) | Silent, larger co — **verify** | **Explicit "I" DA**; SQL/BI fit; Lincoln NE (onsite); gap: food-safety/genomics domain | NEW_GRAD_USA |
| World Fuel Services (World Kinect) | Global fuel/energy logistics & marketing; large public | **Data Analyst** (Remote — Miami) | https://wfscorp.wd5.myworkdayjobs.com/en-US/wfscareers/job/MIAMI-FL-Remote/Data-Analyst_R22467 | ~Aug 14 (2d age) | Silent, larger co — **verify** | DA + **Remote**; SQL/BI fit; gap: no entry marker → seniority unverified, energy-logistics domain | NEW_GRAD_USA |
| Gartner | Research/advisory & IT-analyst firm; very large public | **Data Analyst — 2026/2027 graduates** | https://gartner.wd5.myworkdayjobs.com/en-US/ext/job/Stamford-CT/Data-Analyst---2026-2027-graduates_112849 | ~Aug 13 (3d age) | Silent, larger co — **verify** | **Explicit new-grad ("2026/2027 graduates")**; SQL/BI fit; Stamford CT / Irving TX; gap: advisory-analytics scope, large-co policy | NEW_GRAD_USA |
| Abbott | Medical devices / diagnostics; very large public | **OpEx Data Analyst I** | https://abbott.wd5.myworkdayjobs.com/en-US/abbottcareers/job/United-States---Minnesota---Plymouth/OpEx-Data-Analyst-I_31158893 | ~Aug 12 (4d age) | Silent, larger co — **verify** | **Explicit "I" DA**; operational-excellence analytics; SQL/BI fit; Plymouth MN; gap: ops/manufacturing-data niche, large-co policy | NEW_GRAD_USA |
| Bosch | Automotive & industrial technology; very large private | **Associate Vehicle Data Analyst** | https://jobs.smartrecruiters.com/BoschGroup/744000143592222-associate-vehicle-data-analyst | ~Aug 15 (1d age) | Silent, larger co — **verify** | **Explicit "Associate" DA**; vehicle-telemetry data; SQL/BI fit; Owatonna MN; gap: automotive-data domain, onsite | NEW_GRAD_USA |
| Knowledge Services | Managed workforce / staffing & gov-services firm; mid-size | **Junior Data Engineer** | https://careers-knowledgeservices.icims.com/jobs/31209/junior-data-engineer/job | ~Aug 10 (6d age) | Unclear — **verify** | **Explicit "Junior" DE**; dbt/SQL/pipeline fit; Indianapolis; gap: workforce/staffing firm → verify whether direct-hire or client-placement, possible gov-services clearance screen | NEW_GRAD_USA |

### Tier 2 (cont.) — jobright-sourced (target title + in-window, but **jobright link only = unverifiable / egress-blocked**)
_These carry only a `jobright.ai/jobs/info/…` redirect (not a raw ATS link) and jobright is egress-blocked, so the link cannot be verified this run — confirm each on the company's own careers page. Company+role are net-new vs the full log._

| Company | What they do / size | Role | Direct link (jobright, unverifiable) | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| University of Kentucky | R1 public university; large — **H-1B cap-exempt** | **Institutional Data Analyst Associate** | https://jobright.ai/jobs/info/6a7f7d03927c79391ad099fd | Aug 14 (jobright cal) | **Likely lower visa-risk (cap-exempt university)**, verify | Cap-exempt employer = materially lower visa risk; **explicit "Associate"** DA; SQL/BI fit; Lexington KY; gap: higher-ed-analytics niche, link unverifiable | jobright DA |
| United States Cold Storage | Cold-chain / refrigerated warehousing & logistics; large private | **Data Engineer I** | https://jobright.ai/jobs/info/6a7f6669927c79391ad089ff | Aug 14 (jobright cal) | Silent, larger co — likely OK, **verify** | **Explicit "I" DE**; dbt/SQL/pipeline fit; Camden NJ; gap: cold-chain/logistics domain, link unverifiable | jobright ENG |
| Alpine Bank | Colorado community/regional bank; mid-size | **Data Engineer I** | https://jobright.ai/jobs/info/6a7a32d5ab1385611f8fdd4e | Aug 13 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "I" DE**; SQL/pipeline fit; Rifle CO; gap: banking-data domain, onsite CO, link unverifiable | jobright ENG |
| Alight Solutions | Cloud HR / benefits-administration platform; large | **AI Engineer** (Virtual / Remote) | https://jobright.ai/jobs/info/6a7d305aa346cb6c8d5f1d1b | Aug 12 (jobright cal) | Silent, larger co — **verify** | **AI Engineer target title + Remote**; applied-AI fit; HR/benefits domain overlaps people-analytics; gap: seniority marker absent, large-co policy, link unverifiable | jobright ENG |
| Omnea | Procurement / spend-management AI platform; growth-stage startup | **AI Solutions Associate** | https://jobright.ai/jobs/info/6a61e1f7eaa37f43e758ab7b | Aug 14 (jobright cal) | Silent, startup — likely OK | **Explicit "Associate" + "AI Solutions"** (on-target) at a funded procurement-AI startup; customer-facing applied-AI fit; NY; gap: link unverifiable | jobright ENG |
| Mathematica | Public-policy research & data-analytics firm; large | **Data Analytics Developer** (Remote Eligible) | https://jobright.ai/jobs/info/6a6570fd979290281c708092 | Aug 14 (jobright cal) | Silent, larger co — **verify** (some work is federally-funded → screen for citizenship clause) | Analytics-developer title; SQL/BI + data-pipeline fit; Remote; gap: **policy-research work is often federal-contract → verify no US-person requirement**, link unverifiable | jobright DA |
| CyberProof (UST) | Managed cybersecurity / SOC services (UST subsidiary); mid-large | **MLOps Engineer** (Remote — USA) | https://jobright.ai/jobs/info/6a7f9dcead9ff00c26baf777 | Aug 14 (jobright cal) | Unclear — **verify** | **MLOps target title + Remote**; pipeline/deploy fit; (CyberProof/UST logged before only with an *Associate DE* — this MLOps req is net-new); gap: UST-family client-staffing/H-1B model risk, seniority absent, link unverifiable | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Lennox International | HVAC/climate-control manufacturer; large public | **AI Engineering Fall Co-Op** | https://jobright.ai/jobs/info/6a60d28fc752926c226824ba | Aug 13 (jobright cal) | Silent, larger co — **verify** | **RICHARDSON TX = candidate's exact city** (bullseye location) BUT it's a **Fall Co-Op** → typically for currently-enrolled students; candidate graduates May 2026 (timing gap); worth a direct inquiry re: post-grad/contract conversion; link unverifiable | jobright ENG |
| Verizon | Telecom carrier; very large public (non-FAANG) | Engineer II — AI/ML Engineering | https://verizon.wd12.myworkdayjobs.com/en-US/verizon-careers/job/Irving-Texas/Engineer-II---AI-ML-Engineering_R-1099534-1 | ~Aug 12 (4d age) | Silent, larger co — **verify** | **TX in-state (Irving)** + applied-AI/ML BUT **"II" → likely 2–4 yr (not entry)**; large-co policy | NEW_GRAD_USA |
| Crowe | Public accounting / consulting firm; large | Machine Learning Software Engineer 1 | https://crowe.wd12.myworkdayjobs.com/en-US/external_careers/job/Chicago-IL-USA/Machine-Learning-Software-Engineer-1_R-71006 | ~Aug 14 (2d age) | Silent, larger co — **verify** | **Explicit "1" MLE** appealing BUT accounting/consulting shop → possible client-staffing/engagement model; Chicago; large-co policy | SWE NEW_GRAD |
| TransUnion | Credit-bureau / consumer-data giant; very large public | Marketing Data Analyst | https://transunion.wd5.myworkdayjobs.com/en-US/transunion/job/Chicago-Illinois/Marketing-Data-Analyst_19041413-1 | ~Jul 29 (18d age) | Silent, larger co — **verify** | DA fit BUT **no entry marker → seniority unverified**; marketing-analytics skew; Chicago; large-co policy | NEW_GRAD_USA |
| DaVita Kidney Care | Dialysis / kidney-care healthcare provider; very large public | Data Analyst — Clinical Analytics & Reporting (Remote) | https://davita.wd1.myworkdayjobs.com/en-US/dkc_external/job/09567---Denver-HQ-Non-CA-or-CO-Remote/Data-Analyst--Clinical-Analytics-and-Reporting_R0455734 | ~Jul 22 (25d age) | Silent, larger co — **verify** | DA + **Remote** BUT **no entry marker → seniority unverified**; clinical-reporting niche; large-co policy | NEW_GRAD_USA |
| Corning | Materials-science / glass & ceramics manufacturer; very large public | Data Analyst | https://jobright.ai/jobs/info/6a7ce64cd77e8156a8e35037 | Aug 12 (jobright cal) | Silent, larger co — **verify** | DA fit BUT **no entry marker → seniority unverified**; Phoenix AZ; manufacturing-data niche; (Corning logged before with a QA-DA role — net-new); link unverifiable | jobright DA |
| Wavestone | Management & IT consulting; large | Junior AI Engineer (Pittsburgh, PA) | https://jobright.ai/jobs/info/6a7f7c81e51a1e18a241313e | Aug 14 (jobright cal) | Silent, larger co — **verify** | **"Junior" AI Engineer** appealing BUT consulting → likely client-staffing/bench model; Pittsburgh; link unverifiable | jobright ENG |
| Liberty Blume (Liberty Global) | Business-services / shared-services arm of Liberty Global; large | Agentic AI Engineer | https://jobright.ai/jobs/info/6a7f3127e2030208f276c53e | Aug 13 (jobright cal) | Silent, larger co — **verify** | **"Agentic AI" = strong LangGraph/agent-stack overlap** BUT no entry marker → seniority unverified; Denver CO; back-office-services domain; link unverifiable | jobright ENG |
| New York Life | Mutual life-insurance company; very large | Associate, Insurance Analytics & Business Intelligence | https://jobright.ai/jobs/info/6a7cd4a877d5f033c4b90d6d | Aug 12 (jobright cal) | Silent, larger co — **verify** | **Explicit "Associate" BI** BUT insurance-reporting skew vs applied-AI; NY; large-co policy; link unverifiable | jobright DA |
| Interval Partners | Investment-management firm (alternative data); mid-size | Data Scientist / Data Engineer — Alternative Data & AI | https://jobright.ai/jobs/info/6a7cae407c52154b59f5bb02 | Aug 12 (jobright cal) | Unclear — **verify** | DS/DE + **alt-data & AI** appealing BUT **buy-side / alt-data desk → quant-adjacent** (prop-data culture, verify no trading-floor constraints); no entry marker; NY; link unverifiable | jobright ENG |
| Conductor Quantum | Quantum-computing (silicon spin-qubit) startup; early-stage | AI Systems Engineer | https://jobright.ai/jobs/info/6a767896bb6ca93ae5612b45 | Aug 14 (jobright cal) | Silent, startup — likely OK | AI-Systems-Engineer title BUT **quantum-hardware domain** → weak fit for an LLM/RAG software profile; SF; seniority unverified; link unverifiable | jobright ENG |
| Procter & Gamble | Consumer-goods multinational; very large public | Forward Deployed Software Engineer — Warehouse Innovation | https://pg.wd5.myworkdayjobs.com/en-US/1000/job/CINCINNATI-GENERAL-OFFICES/Forward-Deployed-Software-Engineer--Warehouse-Innovation_R000155929 | ~Aug 13 (3d age) | Silent, larger co — **verify** | **FDE target title** BUT warehouse/industrial-automation focus + **no entry marker → seniority unverified**; Cincinnati onsite; large-co policy | SWE NEW_GRAD |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK; tiny startups sometimes can't accommodate — verify). Open each to confirm entry-level + US-eligibility. **Net-new only** — Luminai / Aravolta / Artisan / Cekura / Paragon dropped this run as effective duplicates of prior entries._
- **JustAI** — Forward Deployed Engineer: work side-by-side with enterprise customers to design AI automation into their infrastructure. https://www.ycombinator.com/companies/justai/jobs/lvEg20g-forward-deployed-engineer — **Best community fit this run:** FDE target + enterprise-AI-automation maps onto the candidate's LangGraph/agent + FDE profile. Seniority/visa unverified (egress-blocked).
- **Edexia** — **Founding AI Engineer** (JD explicitly accepts new grads; Python + ML): AI grading/education. https://www.ycombinator.com/companies/edexia/jobs/eAEdKOv-founding-ai-engineer — on-target AI-Engineer + **explicitly new-grad-open** despite "Founding"; applied-AI fit. Seniority nuance unverified.
- **Brickanta** — Software / AI Engineering (open to students, new grads, and experienced; "builders over credentials"). https://www.ycombinator.com/companies/brickanta/jobs/DKZym3b-software-ai-engineering — explicitly new-grad-friendly applied-AI role. Seniority/visa unverified.
- **Basis (basis-2)** — Data Engineer: implement & scale production data systems, databases + cloud infra (AI-for-accounting startup). https://www.ycombinator.com/companies/basis-2/jobs/tsjFZP0-data-engineer — DE target; SQL/pipeline/cloud fit. Seniority unverified.
- **Rollstack (rollstack-2)** — Data Engineer: build/scale core data infrastructure & internal data stack (reporting-automation SaaS). https://www.ycombinator.com/companies/rollstack-2/jobs/pyiJefE-data-engineer — DE target; pipeline/infra fit. Seniority unverified.
- **Parahelp** — **Founding** AI Engineer: AI customer-support agents. https://www.ycombinator.com/companies/parahelp/jobs/PhUMEwg-founding-ai-engineer — on-target AI-Engineer + agent domain BUT **"Founding" → likely senior/high-ownership** (Tier-3-equivalent). Seniority unverified.
- **Bloom (bloom-4)** — **AI Engineering Student Internship** (Winter or Summer 2026): AI app-builder (YC X25). https://www.ycombinator.com/companies/bloom-4/jobs/VAkpMHI-ai-engineering-student-internship-winter-or-summer-2026 — **in-scope intern** + applied-AI/LLM fit BUT student-internship framing (candidate grads May 2026 — confirm post-grad/FTE-conversion eligibility). Timing unverified.

### Community / informal leads — other sources
- **OPTnation (OPT-focused job board)** — **AI / Machine Learning Engineer (Entry Level)**, Dallas TX, employer listed as **Voltt Talent Staffing**. https://www.optnation.com/ai-machine-learning-engineer-entry-level-job-in-ai-machine-learning-engineer-entry-level-view-jobid-39518 — surfaced via WebSearch on an **explicitly OPT-friendly board** (rare, and Dallas-local), but **the OPTnation page is egress-blocked so the JD/date could not be verified**, and the employer is a **staffing firm** (bench/client-placement + "potential H1B sponsorship" language per the search snippet) → treat as a Tier-3-equivalent lead to vet directly. Logged with its direct link, not fabricated. **New note for future runs: `optnation.com` is an OPT-specific board worth WebSearch-mining, though its pages are not directly fetchable here.**
- **HN "Ask HN: Who is hiring? (August 2026)" (thread `49156683`):** live but mirrors egress-blocked → WebSearch surfaced only Bucket Robotics (full-stack CV), a senior Ruby/EM role, and Sitewire (construction-finance remote) — **nothing on-target for an applied-AI new grad; nothing logged.**

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Defense / clearance / federal:** Booz Allen (AI Engineer — DC; Data Analyst-Junior — DC; AI Engineer-Mid — San Antonio; AI/ML Engineer-Junior — Wharton NJ; Human Capital DA — Chantilly), Naval Nuclear Laboratory (Associate DE — Niskayuna), Ian Evan & Alexander / IEA (AI/ML Engineer Junior — Annapolis Junction), Technomics (Cyber Risk DE — Arlington), Chenega MIOS (DA — Alexandria), Halvik (BI Specialist — VA Beach), Aquila Hash (DA data-center — Ashburn), Voyager Technologies (Supply Chain DA), General Dynamics Bath Iron Works (Config/Logistics DA — Brunswick ME, Navy/ITAR), Lynker (Data Analyst I — Geospatial/Water, Boulder; Marine Sensor DS AI/ML — Miami; NOAA-adjacent), Steampunk (MLOps — McLean, federal), Peraton (Cloud Admin AI/ML — TS/SCI), PGTEK (Associate Cloud AI Engineer — TS/SCI). **State/federal gov:** California Dept of Public Health (Research DA I), North Carolina Dept of Agriculture (DA).
- **Trading-floor / prop-quant / buy-side:** Bridgewater Associates (Research Associate — Equities DE). (Interval Partners kept in Tier 3 with a quant-adjacent caveat.)
- **FAANG-tier / semis-FAANG-tier / ITAR (referral-handled or blocked):** all TikTok / NVIDIA / Qualcomm rows, SpaceX (AI Engineer — Special Programs, ITAR/clearance), Zoox (Contract Student Worker — MLE), Scale AI (ML Research Engineer — Agents), Bank of America (SWE II — AI/ML, Plano — "II" mid), KLA (SWE — AI/ML, Austin — semis, no entry marker).
- **Non-US (F-1 OPT is US-only):** Loblaw, BMO, PartnerRe, Canadian Tire, IDEX, McGill, Roma Finance, Thatcham Research, Clarksons Research, Sapling Financial, Campus4Tech, Softwerx, PVIA, ADS Environmental, DarkVision, Deliveree, Belfast HSC Trust, Home Group, Emergent (Bangalore).
- **Mid-level (II/III / Experienced):** Emory Healthcare (Data Analyst II ×3, Atlanta), Fabletics (Data Analyst II), PwC (Data Engineer — Experienced Associate), Cervélo/Santa Cruz Bicycles (Master Data Analyst — data-governance, not seniority-entry).
- **Staffing-shop / opaque / spam / already-logged-same-link:** OmegaHires (Big Data Engineer GCP — applytojob), Sparks Wiz Limited (Junior DA), Daily Management Resorts (DA — opaque remote), A-1 Electrical Contractors (AI Systems & Automation Assistant — admin), Publicis ×6 (Data Analyst — ad-agency multipost spam), Digital United (AI Solutions Associate — already logged), Reynolds Consumer Products (AI Solutions Analyst — already logged), UST / UST HealthProof (DE / Associate DE / MLOps variants — already logged; CyberProof MLOps kept as net-new UST-family role), Fortinet (Applied AI Agent — already logged), The Nuclear Company (AI Engineer 1 — already logged).
- **Effective-duplicate YC (same company+role already logged):** Luminai (FDE), Aravolta (FDE), Artisan (Data Engineer), Cekura (FDE US), Paragon/deployparagon (Founding FDE).

### Bonus — adjacent titles & search-vocabulary notes
- **New high-signal adjacent titles this run:** "MLE, **AI Inference Solutions**" (GM — model-serving/applied-AI, a strong under-queried phrase), "**Data Analytics Developer**" (Mathematica — DE/analytics blend), "**AI Solutions Associate**" (Omnea — entry applied-AI), "**Institutional Data Analyst**" (Univ. of Kentucky — cap-exempt), "**Agentic AI Engineer**" (Liberty Blume — direct LangGraph/agent overlap; grep `agentic` going forward), "**Vehicle Data Analyst**" (Bosch — domain-prefixed DA). Grep `AI inference`, `agentic`, `analytics developer`, `AI solutions associate` in future passes.
- **Entry-rung qualifiers that keep paying off** (grep these prefixes, not the free words "entry-level"): "University/New Grad / Associate / Junior / I / 1" on MLE, AI Engineer, DE, DA, BI — this run: GM (University Grad MLE), Kyndryl (Associate AI Eng), MS (Junior DA), Abacus (Associate DE), Neogen/Abbott/US Cold Storage/Alpine (DA/DE **I**), Bosch/UKY/Omnea (Associate), Knowledge Services/Wavestone (Junior).
- **Cap-exempt universities remain the materially lower-visa-risk bucket** — this run: University of Kentucky (Institutional DA Associate). Weight up whenever a university surfaces.
- **TX in-state hits this run** (closest-to-home): Kyndryl Associate AI Engineer (Dallas/Frisco — Tier 1), Morgan Stanley Junior DA (Dallas — Tier 1), Verizon Engineer II AI/ML (Irving — Tier 3 mid), Lennox AI Eng Co-Op (**Richardson — candidate's exact city**, Tier 3 co-op), Bank of America SWE II AI/ML (Plano — excluded mid), KLA SWE AI/ML (Austin — excluded).
- **The YC FDE + AI-Engineer + Data-Engineer WebSearch triad remains the most reliable community refill** — 7 net-new YC leads this run (JustAI, Edexia, Brickanta, Basis, Rollstack, Parahelp, Bloom) after dropping 5 effective-duplicates; run all three queries every pass.

### TODO / notes for next (daily) run
- **SPINE UNCHANGED & CONFIRMED:** `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (best; real ATS links — **now on the 2027 cycle**, age-stamps still valid) + `speedyapply/2026-SWE-College-Jobs/main/NEW_GRAD_USA.md` (scan AI/ML/data titles) + `jobright-ai/2026-*-New-Grad` (**master**). Only `raw.githubusercontent.com` and `WebSearch` are reachable.
- **STRUCTURAL BLOCKER PERSISTS (re-confirmed live this run):** every JD/ATS host egress-blocked (`curl`=000 / `WebFetch`=EGRESS_BLOCKED): jobright.ai, ashbyhq.com, greenhouse.io, ycombinator.com, **optnation.com** (newly tested), + (by record) workday/workable/icims/lever/oracle/smartrecruiters/hnhiring.com/nchelluri.github.io. ⇒ all visa buckets inferred; candidate must open each link manually. No new readable path found.
- **NEW BOARD NOTED:** `optnation.com` is an **OPT-specific** board — WebSearch surfaced a Dallas entry AI/ML role there (Voltt Talent Staffing) — mine it via WebSearch in future runs, but expect its pages to be non-fetchable (JD unverifiable).
- **HN thread** live (Aug = `49156683`) but mirrors egress-blocked → names-only, low yield (only senior/CV/construction roles this run). Keep as a low-priority check.
- **jobright-only rows remain a knowingly-degraded source** — redirect links unverifiable while jobright is egress-blocked; prefer NEW_GRAD_USA raw-ATS rows; log jobright rows only when company+role are net-new and clearly on-target, always flagged unverifiable (as above).
- **CADENCE:** third 30-day backfill in ~6 days — near-total overlap expected next run; keep net-new short and do NOT pad.

---

## Run: 2026-08-20 17:12 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Jul 21 – Aug 20 2026)**. Fourth consecutive 30-day backfill; overlaps the 2026-08-16 backfill by ~28 days. Every lead below is cross-checked against the **FULL** prior log (547 URLs / 466 company+role pairs) by exact apply-link, jobright-ID, and company+role; exact/effective repeats dropped and listed at the bottom.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` — **the best source** (real, stable ATS apply links: greenhouse/ashby/workday/lever/icims/workable/smartrecruiters, age-stamped). Parsed all rows; column-count-agnostic parser (5-col & 6-col shapes). NOTE: tracker header now reads "**2027 USA AI New Graduate Positions**" (rolled to 2027 cycle); age stamps (days-since-post) still valid, 30-day filter still holds.
  - `speedyapply/2026-SWE-College-Jobs/main/NEW_GRAD_USA.md` (scanned for AI/ML/data/BI/FDE titles).
  - `jobright-ai/2026-Engineering-New-Grad` (**master**), `jobright-ai/2026-Data-Analysis-New-Grad` (**master**), `jobright-ai/2026-Business-Analyst-New-Grad` (**master**). jobright rows carry calendar dates; tracker depth caps at ~Aug 14–20 this pull (all in window).
  - Local parser: 9,792 rows read → 332 on target-title → 283 after URL+company+role dedup vs full log → 123 with explicit entry marker + 160 non-entry. Curated below.
- **WebSearch (works):** YC `site:ycombinator.com/companies` for **FDE / AI-Engineer / Data-Engineer** (3 queries); +1 supplementary. Surfaced 3 net-new YC leads plus one non-YC (Materia @ Thomson Reuters via themuse).
- **JD VERIFICATION STILL IMPOSSIBLE ON EVERY PATH (re-confirmed live this run):** `curl` on `boards.greenhouse.io` = **HTTP 000** and `jobright.ai` = **HTTP 000** (both tested live). By prior-run record: workday/ashbyhq/workable/icims/lever/oracle/smartrecruiters/ycombinator.com/optnation.com all egress-blocked too. **Could not read a single JD body.** ⇒ **EVERY visa bucket below is INFERRED from company type + role, NOT from JD text; every seniority marker comes from the title string only.** Candidate must open each link manually to confirm sponsorship/YoE/clearance.
- **Only `raw.githubusercontent.com` + `WebSearch` are reachable.** No new readable path found this run.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In / OPTnation / HN thread:** **NOT covered** — same aggregator/egress blockers as prior 8 runs. HN "Ask HN: Who is hiring? August 2026" (`49156683`) was last-run low-yield → skipped this run rather than padded.
- **Recency:** NEW_GRAD_USA rows carry day-age stamps (0d–29d → ~Jul 22 – Aug 20, all in window). jobright rows carry Aug 13–20 calendar dates (all in window). YC community leads have NO verifiable post date (yc.com egress-blocked) → recency-unverified, confined to their own section. No dated lead falls outside 30 days, so no separate "Recency unverified" tier is needed beyond that section.

### Tier 1 — Hot & strong fit (net-new, DIRECT verifiable-domain ATS link)
_Explicit entry marker (New Grad / Associate / Junior / Engineer 1 / I) + strong applied-AI/target title + commercial (non-defense, non-FAANG) + in-window + real stable ATS link. Visa INFERRED (no JD readable)._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Nordstrom | Retail; large public (non-FAANG) | **Engineer 1: AI Agentic Solutions (Hybrid - Seattle)** | https://nordstrom.wd501.myworkdayjobs.com/en-US/nordstrom_careers/job/Seattle-WA/Engineer-1--AI-Agentic-Solutions--Hybrid---Seattle--WA-_R-862126 | ~Jul 31 (20d age, NEW_GRAD_USA) | Silent, larger co — **verify** | **Explicit "Engineer 1" + "AI Agentic Solutions"** — bullseye title (direct LangGraph/agent-stack overlap); Seattle hybrid; large-co policy the only gap | NEW_GRAD_USA |
| Noom | Consumer health / behavior-change app; large private | **Agentic Engineer (New Grad)** | https://jobright.ai/jobs/info/6a84e47558ded76ad8fe9da8 | Aug 18 (jobright cal) | Silent, larger co — **verify** | **Explicit "New Grad" + "Agentic Engineer"** (target title bullseye); Princeton NJ; product-app AI fit; gap: jobright-only redirect, seniority in body unread | jobright ENG |
| Applied Systems | Insurance-technology SaaS (P&C agency-management); large private | **Associate AI Automation Engineer / AI Automation Engineer** (Remote — US) | https://careers-appliedsystems.icims.com/jobs/7719/associate-ai-automation-engineer-ai-automation-engineer/job | ~Jul 23 (28d age) | Silent, larger co — **verify** | **Explicit "Associate" + "AI Automation Engineer"** + **Remote-US** (removes relocation friction); applied-AI + agent-automation fit; gap: insurance-domain skew, large-co policy | NEW_GRAD_USA + jobright ENG |
| PNC | Regional bank; large public | **Software Engineer Associate — Business Intelligence Enablement** | https://pnc.wd5.myworkdayjobs.com/en-US/external/job/PA---Pittsburgh-15219/Software-Engineer-Associate---Business-Intelligence-Enablement_R232352-1 | ~Aug 17 (3d age) | Silent, larger co — **verify** | **Explicit "Associate" + "Business Intelligence Enablement"** (BI Eng / BI Developer target); Pittsburgh; (PNC logged before only with Assoc-DS roles — this BI-Enablement SWE req is net-new); gap: bank-policy + BI vs applied-AI trade | NEW_GRAD_USA + jobright DATA |
| Pangram Labs | AI content detection / classification startup; early-stage | **Machine Learning Engineer — Junior** | https://jobs.ashbyhq.com/pangramlabs/52d3bc99-944f-4ed7-ae61-8ed5333fff1d | ~Aug 18 (2d age) | Silent, startup — likely OK | **Explicit "Junior" MLE** at an applied-AI startup (LLM/classifier stack); NYC; gap: tiny-startup H-1B constraint post-OPT, ashby link egress-blocked but stable | NEW_GRAD_USA |
| BCG X | AI/data consulting arm of BCG; very large | **Forward Deployed AI Engineer, Campus, United States — BCG X (Dallas TX)** | https://jobright.ai/jobs/info/6a863663d34f700f87fc11d2 | Aug 19 (jobright cal) | Silent, larger co — **verify** | **TX in-state (Dallas — 15 min from Richardson) + explicit "Campus" (=new-grad rung) + "Forward Deployed AI Engineer"** — bullseye role + geography; consulting client-staffing model is the only real gap; multiple other cities open (see cont. row below) | jobright ENG |
| Penguin Random House | Book publishing (Bertelsmann); very large | **Junior AI Engineer** (Open to remote) | https://jobright.ai/jobs/info/6a84e5a4e12474455273d093 | Aug 18 (jobright cal) | Silent, larger co — **verify** | **Explicit "Junior" AI Eng + "Open to remote"** — remote removes friction; media-catalog + LLM domain plausible fit; gap: jobright-only redirect | jobright ENG |

### Tier 1 (cont.) — BCG X Forward Deployed AI Engineer / AI Scientist — Campus rung, multiple locations (same JD posted 6a86… on Aug 19; consolidated so future runs don't re-list city-by-city)
_Same "Campus" (new-grad) posting posted city-by-city on jobright Aug 19. Apply once, note preferred city. Dallas kept in main Tier 1 above for location bullseye._
- **Forward Deployed AI Engineer, Campus** — SF: https://jobright.ai/jobs/info/6a86363bd34f700f87fc11bf · NY: https://jobright.ai/jobs/info/6a8638622f4f0014cae291a4 · Seattle: https://jobright.ai/jobs/info/6a8631a8d34f700f87fc0fc4 · Chicago: https://jobright.ai/jobs/info/6a8636082f4f0014cae290eb · LA: https://jobright.ai/jobs/info/6a86363074e02153f145b3e2 · Boston: https://jobright.ai/jobs/info/6a86362b2f4f0014cae290f0 · Manhattan Beach: https://jobright.ai/jobs/info/6a863621cc81eb647e9f22cd · Pittsburgh: https://jobright.ai/jobs/info/6a863629e459fa3baa866c7c · DC: https://jobright.ai/jobs/info/6a8632f2e459fa3baa866afb
- **Forward Deployed AI Scientist, Campus** — Dallas: https://jobright.ai/jobs/info/6a863502cc81eb647e9f225a · NY: https://jobright.ai/jobs/info/6a86384d74e02153f145b4a8 · Chicago: https://jobright.ai/jobs/info/6a86385d2f4f0014cae291a3 · Seattle: https://jobright.ai/jobs/info/6a86371a2f4f0014cae29137 · Boston: https://jobright.ai/jobs/info/6a86319f4afae74a08344146 · LA: https://jobright.ai/jobs/info/6a86315acc81eb647e9f204d · Miami: https://jobright.ai/jobs/info/6a863171e459fa3baa8669c1 · Manhattan Beach: https://jobright.ai/jobs/info/6a8631a3cc81eb647e9f20ac · Pittsburgh: https://jobright.ai/jobs/info/6a8631d84afae74a08344192 · DC: https://jobright.ai/jobs/info/6a8631852f4f0014cae28e93

### Tier 2 — Worth a look (net-new; DIRECT ATS or jobright link; caveat = seniority marker present but softer, or link unverifiable)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Great American Insurance Group | Specialty P&C insurance; large public | **Junior Data Scientist** (Remote — USA) | https://gaig.wd1.myworkdayjobs.com/en-US/gaig_external/job/Remote-USA/Junior-Data-Scientist_R9395 | ~Aug 19 (1d age) | Silent, larger co — **verify** | **Explicit "Junior" DS + Remote-US**; insurance-analytics/ML fit; gap: no applied-AI angle explicit | NEW_GRAD_USA + jobright DATA |
| Bluesight | Healthcare medication-supply-chain SaaS; growth-stage | **Associate Data Analyst** (Remote — USA) | https://jobs.lever.co/bluesight/0478c8b8-e41b-4506-8dfb-b924e69b563b | ~Aug 12 (8d age) | Silent, growth startup — likely OK | **Explicit "Associate" DA + Remote-US**; SQL/BI fit; healthcare-supply-chain domain | NEW_GRAD_USA |
| Exelixis | Oncology biotech; large public | **Associate Engineer — AI and Agentic** | https://exelixis.wd1.myworkdayjobs.com/en-US/exel/job/Alameda-CA/Associate-Engineer---AI-and-Agentic_JR7031 | ~Aug 12 (8d age) | Silent, larger co — **verify** | **Explicit "Associate" + "AI and Agentic"** — bullseye title; Alameda CA (onsite); biotech domain the only gap | NEW_GRAD_USA |
| CliftonLarsonAllen | Public accounting / consulting; large | **Data Analyst Associate** | https://cliftonlarsonallen.wd115.myworkdayjobs.com/en-US/cla/job/St-Louis-MO/Data-Analyst-Associate_R17112 | ~Aug 17 (3d age) | Silent, larger co — **verify** | **Explicit "Associate" DA**; SQL/BI fit; St Louis; gap: accounting-shop client-staffing risk | NEW_GRAD_USA |
| Hayden AI | Traffic-enforcement computer-vision AI; growth-stage | **Associate Data Scientist** | https://jobs.ashbyhq.com/haydenai/6951fb04-478b-46f5-b918-123a69a28925 | ~Jul 22 (29d age) | Silent, growth startup — likely OK | **Explicit "Associate" DS at an applied-AI startup** (CV/computer-vision); SF; ML fit; gap: CV vs LLM/RAG focus | NEW_GRAD_USA + jobright DATA |
| CrowdStrike | Endpoint / cloud cybersecurity; very large public | **Engineer I — Data Scientist — New Grad (Hybrid)** | https://crowdstrike.wd5.myworkdayjobs.com/en-US/crowdstrikecareers/job/USA---Sunnyvale-CA/Engineer-I--Data-Scientist---New-Grad--Hybrid-_R29382-1 | ~Jul 28 (23d age) | Silent, larger co — **verify** | **Explicit "Engineer I — New Grad" DS**; Sunnyvale CA hybrid; (CrowdStrike logged before only with the *Agentic AI* Engineer I req — this DS req is net-new); gap: sec-domain skew | NEW_GRAD_USA |
| Modern Woodmen of America | Fraternal life-insurance benefits; mid-size | **Data Analyst I** | https://jobright.ai/jobs/info/6a84ccb8e12474455273cc9a | Aug 18 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "I" DA**; SQL/BI fit; Rock Island IL (onsite); gap: fraternal-insurance niche, link unverifiable | jobright DATA |
| NYCM Insurance | New York regional P&C insurer; mid-size | **Associate Data Scientist (Hybrid)** | https://jobright.ai/jobs/info/6a7e22d819ce4e6e9d9318bd | Aug 13 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "Associate" DS**; insurance-analytics fit; Edmeston NY hybrid; gap: link unverifiable, rural-NY onsite | jobright DATA |
| Security Mutual Life Insurance Co. of NY | Mutual life insurer; mid-size | **Associate Data Analyst — 1147** | https://jobright.ai/jobs/info/6a7b4b69ecf5194164fbd048 | Aug 19 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "Associate" DA**; SQL/BI fit; Binghamton NY (onsite); gap: link unverifiable, insurance-reporting skew | jobright DATA |
| Hyperdrive Bio | Biotech / drug-discovery data platform; early-stage startup | **Associate Data Engineer** | https://jobright.ai/jobs/info/6a861cb6cc81eb647e9f18f7 | Aug 19 (jobright cal) | Silent, startup — likely OK | **Explicit "Associate" DE at an applied-AI/biotech startup**; dbt/SQL/pipeline fit; US; gap: link unverifiable | jobright ENG |
| Clera | Voice-agent / consumer AI startup; early-stage (YC-adj) | **Founding AI Engineer** | https://jobright.ai/jobs/info/6a7e68a719ce4e6e9d932edc | Aug 16 (jobright cal) | Silent, startup — likely OK for OPT window | **AI Engineer target title + startup**; applied-AI/LLM fit; SF; gap: "Founding" → often expects high ownership/YoE, tiny-startup H-1B constraint post-OPT, link unverifiable | jobright ENG |
| Oscar Health | Health-insurance tech; large public | **Analytics Engineer I** | https://jobright.ai/jobs/info/6a6367f3979290281c7020c9 | Aug 14 (jobright cal) | Silent, larger co — **verify** | Fresh jobright ID for the same Analytics-Eng-I role Oscar logged in June (a re-post w/ new posting-ID); NYC; kept because posting is active in-window; dbt/SQL fit; gap: same-req echo, link unverifiable | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Bertelsmann SE & Co. KGaA | Media conglomerate (parent of Penguin Random House); very large private | **Junior AI Engineer** (Open to remote) | https://jobright.ai/jobs/info/6a84fbd6e459fa3baa861796 | Aug 18 (jobright cal) | Silent, larger co — **verify** | Parent-brand echo of the Penguin Random House Junior AI Eng posting kept in Tier 1; logged separately in case the parent-Bertelsmann req has different eligibility/location; verify vs the imprint posting | jobright ENG |
| MetLife | Life-insurance / financial services; very large public | Data Engineer | https://jobright.ai/jobs/info/6a865d7fcc81eb647e9f2a49 | Aug 19 (jobright cal) | Silent, larger co — **verify** | DE + non-defense large-co BUT **no entry marker → seniority unverified**; Cary NC; gap: bank-adjacent policy, link unverifiable | jobright ENG |
| Target | Retail; very large public (non-FAANG) | Data Engineer — Finance AI Solutions | https://jobright.ai/jobs/info/6a7de381ad9ff00c26ba8f4e | Aug 19 (jobright cal) | Silent, larger co — **verify** | DE at Finance-AI team (applied-AI-adjacent) BUT **no entry marker**; Brooklyn Park MN (onsite/hybrid); gap: retail-analytics vs applied-AI, seniority unverified, link unverifiable | jobright ENG |
| OneStream Software | Corporate-performance-management SaaS; large private | **AI Forward Deployed Engineer** (US) | https://jobright.ai/jobs/info/6a76342d4817aa430704742b | Aug 19 (jobright cal) | Silent, larger co — **verify** | **FDE target title + applied-AI + US remote-eligible** BUT **no entry marker → seniority unverified**; (OneStream logged before only with the *Associate AI Engineer* — this FDE req is net-new); link unverifiable | jobright ENG |
| LendingClub | Consumer-fintech / online lender; mid-large public | Banking & Deposits Data Analyst | https://lendingclub.wd1.myworkdayjobs.com/en-US/external/job/Boston-MA/Banking---Deposits-Data-Analyst_R0007452 | ~Aug 18 (2d age) | Silent, larger co — **verify** | DA + non-defense fintech BUT **no entry marker → seniority unverified**; Boston MA; gap: banking-reporting skew | NEW_GRAD_USA + jobright DATA |
| Hebbia | Enterprise-AI (LLM-for-finance/pro-services) growth-stage startup | Forward Deployed Investor (AI Strategist) | https://jobright.ai/jobs/info/6a0ca8294d9320363687a616 | Aug 18 (jobright cal) | Silent, growth startup — likely OK | **FDE-adjacent title + applied-AI startup on-target** BUT title is "Investor / AI Strategist" (customer-facing GTM, not core-eng); NYC; gap: role skews strategist not engineering, link unverifiable | jobright ENG |
| Uber | Ride-hail / mobility platform; very large public (non-FAANG, in scope) | **Data Scientist I, Tech** | https://jobright.ai/jobs/info/6a840e90e021cc586fb69474 | Aug 19 (jobright cal) | Silent, larger co — **verify** | **Explicit "I" DS** at a large in-scope tech co; SF; ML/analytics fit; (Uber logged before with DA-I not DS-I — net-new by role); gap: large-co policy, link unverifiable | jobright DATA |
| Chewy | Pet-supplies e-commerce; very large public | Data Scientist I | https://jobright.ai/jobs/info/6a864e5f2f4f0014cae29524 | Aug 20 (jobright cal) | Silent, larger co — **verify** | **Explicit "I" DS**; e-commerce ML/analytics fit; Boston MA; gap: retail-analytics skew, link unverifiable | jobright DATA |
| Moderna | mRNA biotech / pharma; large public | Data Scientist | https://modernatx.wd1.myworkdayjobs.com/en-US/m_tx/job/Cambridge-Massachusetts/Data-Scientist_R19572 | ~Aug 19 (1d age) | Silent, larger co — **verify** | DS at a large biotech BUT **no entry marker → seniority unverified**; Cambridge MA; gap: pharma/wet-lab-data skew, seniority unclear | NEW_GRAD_USA |
| LexisNexis Risk Solutions (RELX) | Data & analytics giant; very large public | **Data Scientist I — DSAP** | https://relx.wd3.myworkdayjobs.com/en-US/risksolutions/job/Alpharetta-GA/Data-Scientist-I--DSAP-_R116014 | ~Jul 28 (23d age) | Silent, larger co — **verify** | **Explicit "I" DS** at large in-scope data-analytics co; Alpharetta GA; ML/analytics fit; gap: risk-scoring niche, large-co policy | NEW_GRAD_USA |
| Mastercard | Payments network; very large public | Data Scientist I | https://mastercard.wd1.myworkdayjobs.com/en-US/corporatecareers/job/Salt-Lake-City-Utah-Holladay/Data-Scientist-I_R-286655 | ~Aug 06 (14d age) | Silent, larger co — **verify** | **Explicit "I" DS**; SLC UT or Holladay; ML/analytics fit; gap: payments-fraud niche, large-co policy | NEW_GRAD_USA |
| Radian | Mortgage-insurance / real-estate-analytics; mid-large public | Data Scientist I — MIRS (Hybrid — NYC 3d) | https://compass.wd501.myworkdayjobs.com/en-US/radian_external_career_site/job/New-York-NY/Data-Scientist-I--MIRS--Hybrid---at-least-3-days-in-NYC-office-_R20260095 | ~Aug 17 (3d age) | Silent, larger co — **verify** | **Explicit "I" DS**; NYC hybrid; ML/analytics fit; gap: mortgage-insurance niche | NEW_GRAD_USA |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK for 3-yr window; tiny startups often can't sponsor H-1B post-OPT — verify). Open each to confirm entry-level + US-eligibility. **Net-new only** vs prior runs — Crustdata (intern), Cotera, AssemblyAI, FurtherAI, HackerRank, Quindar, Bild AI, Paragon dropped as effective duplicates of prior entries._
- **Uplane** — Forward Deployed Software Engineer. https://www.ycombinator.com/companies/uplane/jobs/u4t9qJA-forward-deployed-software-engineer — FDE target; applied-AI startup; seniority/visa unverified. **Best net-new YC find this run.**
- **Hey Telo** — Founding AI Engineer (AI agents for the real world). https://www.ycombinator.com/companies/hey-telo/jobs/xcPARQI-founding-ai-engineer — AI-Engineer target + agent domain BUT **"Founding" → likely senior/high-ownership**; treat as Tier-3-equivalent. Seniority unverified.
- **Imagine AI** — Founding Data Engineer (F25 cohort, one of first hires). https://www.ycombinator.com/companies/imagine-ai/jobs/tqTTn1x-founding-data-engineer — DE target BUT **"Founding" at a June-2025-launch F25 startup → tiny, high-YoE-expected**; verify entry-level fit. Seniority/visa unverified.

### Community / informal leads — other sources
- **Materia (via Thomson Reuters, US)** — **AI Engineer, Materia — new grad 2026**, US-based new-grad AI Eng at Thomson Reuters (Materia = TR's tax-AI assistant). https://www.themuse.com/jobs/thomsonreuters/ai-engineer-materia-new-grad-2026 — surfaced via WebSearch. **Explicit "new grad 2026" + AI Engineer target** at a very large non-FAANG US employer. themuse aggregator page is egress-blocked so exact date + apply-through-URL unverifiable; the themuse listing URL itself IS the direct link (themuse is the ATS entry). Note: prior log excluded a *Thomson Reuters (Applied Scientist Toronto)* row as non-US — this Materia US role is net-new and in-scope.
- **HN "Ask HN: Who is hiring? (August 2026)" (`49156683`):** not queried this run — last-run yield was zero on-target (Bucket Robotics CV / senior Ruby / Sitewire construction-finance). Kept off the cadence.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Defense / clearance / federal:** Ian, Evan & Alexander (AI/ML Junior — Annapolis Junction, MD; also Fort Meade DS rows), Skookum (DA I — Fort Stewart GA Army base), SMX (Assessments Junior DA — Aiea HI, part-time), Voyager Technologies (MLE Associate — El Segundo, aerospace; also Supply-Chain DA San Diego), MANTECH (Associate BI Analytics Engineer — Herndon VA; DS Ashburn VA), Technomics (Cyber Risk DE — Arlington VA), Nyla Technology Solutions (DE — Arlington VA), Guidehouse (DE — San Antonio TX consulting/federal), NSA (Data Scientist Development Program — Fort Meade MD), Cherokee Nation (DS — Atlanta GA, federal contractor), Knowesis (DS I — Alexandria VA), B4Corp (DS — McLean VA), VTG (DS — Chantilly VA), Steampunk (MLOps — McLean VA), SpaceX (AI Engineer Special Programs, ITAR ×3 rows).
- **Trading-floor / prop-quant / buy-side:** Bridgewater Associates (Research Assoc — Equities DE, 20d), D. E. Shaw Group (Human Capital Analytics Developer — NY), Voleon Group (DS — US), Citadel (Sector DS Central Team — NY).
- **FAANG-tier / semis-FAANG-tier (referral-handled or excluded):** all TikTok/ByteDance/NVIDIA/Qualcomm rows in trackers, Amazon (BI Engineer I SCOT — Toronto and also implicitly Amazon rows), X The Moonshot Factory (MLE Tapestry — Alphabet).
- **Non-US (F-1 OPT is US-only):** BMO (BI Analyst — Toronto), Canadian Tire (Analytics Eng — Toronto), Manulife (Assoc DS GenAI — Toronto), PartnerRe (BDA ×2 — Toronto), Miovision (DS I — ON), CASA Mental Health (Evaluation DA — Edmonton), Bending Spoons (Graduate DS — London/Oxford, Data Scientist — London), Home Group (Assistant Property DA — Newcastle UK), Women in Tech (DE Level I ×3 — Newcastle/Blackpool/Sheffield UK), Lewisham Council (Public Health DA — London), Belfast Health & Social Care (DA — Belfast), Publicis Canada (DA — Toronto), PVIA Digital Marketing (DA — London), Accenture (AI Engineer @ The Dock — Dublin), ACC New Zealand (Fraud DS — Wellington), Achieve (DS AHL — Tempe AZ — kept in scope actually) etc.
- **Consulting client-staffing / staffing / bench-model (verified pattern from prior runs):** Tata Consultancy Services (AI Engineer ×2 — Minneapolis / Woodland Hills), Capgemini + Capgemini Engineering (Junior AI Engineer ×3 — SF), Cognizant (Data Engineer ×5 — Plano/Mesa), OmegaHires (Big Data Eng GCP — Phoenix), Syncreon Consulting (DE Snowflake — "US Citizens ONLY" explicit).
- **Mid-level / II+ / experienced (seniority excludes):** PwC (DE Experienced Associate — Las Vegas/Phoenix), P&G (DE Fabric Care — Cincinnati), Deeter Analytics (MLE — US), Tennant Company (MLE ×2 — Golden Valley MN), Traba (SWE Applied AI — NY), MetLife DE (Cary NC — no marker), CVS Health (DE — Illinois, no marker; DS — NY, no marker), Rivian (Durability Analytics Eng — Irvine, no marker), Hasbro (DE — Boston, no marker), Mass General Brigham (DA/Programmer, Statistical Prog — Boston/Somerville, no marker), Milliman (Healthcare DA — Chicago), WebMD (DA — Newark), Medscape (DA — Newark), Publicis Sapient / Publicis Digital Experience / Publicis Groupe (DA multi-post spam — West Chicago), Qualus (BI Specialist — Washington), Fanatics (DS I — same-req echo of Jul lead), Achieve (DS AHL — Tempe/San Mateo, seniority unread), Thatch (DS Analytics — Austin), Kearney (Activate DS — DC), UST / UST HealthProof (DE / MLOps ×several — all echo prior UST-family logs).
- **Spam / opaque / obviously-fake jobright "travel-agency" cluster** (all "Junior DA / Entry-Level DA" @ tiny LLC "travel" / "events" / "logistics" shells surfaced Aug 20 — pattern-matched spam, not real employers): JAK Travel Agency, Destiny Healthcare Services, TK Travel and Events, Urban Park Services, Hallford Travels, Swift7 Consultants, Sparkbit 360, Fabventure Travel, Luxury Escape by Jaclyn Vehlewald, Strive Global Events, Novra Corp, Elevare Branding, CincyConnect Services, FF Inc, Nexxaworks, Travoom, Park 6 Logistics, PerLuxe Travels, Beth's Beautiful Destinations, The Travel Experts, Harvest Advertising, Billingsley Travel, Blueberry Hill LitCon, Certerra RMA Group, BiyaheKo.ph, Mayersohn Law Group AI Automation Assistant, Sevan Multi-Site Solutions Help-Desk AI. **Do not re-surface this cluster in future runs — the pattern is durable.**
- **Effective-duplicate against prior log (same company+role already logged, dropped this run):** UST Associate DE (Frisco TX / Atlanta — 3 fresh jobright IDs, but same role logged Aug 12), UST DE (Bellevue WA), UST MLOps (Chicago), UST HealthProof MLOps ×2 (all echoes), Bertelsmann/Penguin Random House ×3 rows (same Junior AI Eng — kept 1), BCG X ×20 rows (same "Campus" posting — consolidated), Fortinet AI Automation Eng, Rivian Durability, Bosch Vehicle DA (Aug 15 — logged prior run), American Electric Power TFS DA Associate (Aug 17 — same role appeared this run under jobright DATA), Lynker Marine Sensor AI/ML, Home Depot Data Analyst BI, Corning Data Analyst, Cervélo Master DA, Loop 2026 New Grad SE (job ID 5780582004 is companion of already-logged 5780584004 AI-SE — same role/company).
- **Effective-duplicate YC (same company+role already logged):** Cotera FDE, AssemblyAI FDE, FurtherAI FDE, HackerRank FDE, Quindar FDE, Bild AI Founding AI Eng, Paragon Founding FDE, Crustdata FDE Intern (timing mismatch — student intern, candidate grads May 2026).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal titles this run:** "**Agentic Engineer**" (Noom — direct LangGraph/agent-stack overlap, grep as a standalone title going forward), "**AI Automation Engineer**" (Applied Systems — agent-automation adjacent), "**Forward Deployed AI Engineer, Campus**" (BCG X — "Campus" reliably signals BCG X's new-grad rung; grep `"Campus"` when the company is BCG-adjacent), "**Engineer 1: AI Agentic Solutions**" (Nordstrom — "Agentic Solutions" is a productizable phrase), "**BI Enablement**" (PNC — Business Intelligence Enablement is a stable BI-Eng target title).
- **Entry-rung qualifiers that keep paying off** (grep these prefixes, not the free words "entry-level"): "New Grad / University Grad / Associate / Junior / I / 1 / Campus" on AI Engineer, MLE, DE, DA, BI — this run: Nordstrom (Engineer 1), Noom (New Grad Agentic), Applied Systems (Associate AI Automation), PNC (SE Associate BI Enablement), Pangram Labs (MLE Junior), BCG X (Campus FDE ×20), Penguin Random House / Bertelsmann (Junior AI Eng), Great American (Junior DS), Bluesight (Associate DA), Exelixis (Associate AI/Agentic), CliftonLarsonAllen (DA Associate), Hayden AI (Associate DS), CrowdStrike (Engineer I DS New Grad), Modern Woodmen (DA I), NYCM (Associate DS), Security Mutual (Associate DA), Hyperdrive Bio (Associate DE), Oscar (Analytics Engineer I).
- **BCG X "Campus" is a bulk-refill signal** — 20 duplicate jobright IDs for the same JD across 10 US cities. Whenever BCG X surfaces, consolidate immediately; don't chase every city-row separately.
- **TX in-state hits this run** (closest-to-home): **BCG X Forward Deployed AI Engineer, Campus — Dallas (Tier 1 bullseye)**; UST Associate DE — Frisco (already logged, effective dupe). Nothing else in TX net-new this run.
- **The jobright "travel agency" spam cluster is now a durable pattern** — ~25 obvious shell-company junior-DA posts pushed via jobright on Aug 20. All dropped and listed above; future daily runs should pattern-match on the LLC names + `"travel"`/`"events"`/`"logistics"` + `"Junior Data Analyst"`/`"Entry-Level Data Analyst"`/`"Data Entry - Data Analyst"` combo and skip on sight.

### TODO / notes for next (daily) run
- **SPINE UNCHANGED & CONFIRMED (fourth consecutive backfill):** `raw.githubusercontent.com/speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` (best; real ATS links — now on 2027 cycle, age-stamps still valid) + `speedyapply/2026-SWE-College-Jobs/main/NEW_GRAD_USA.md` + `jobright-ai/2026-*-New-Grad` (**master**). Only `raw.githubusercontent.com` and `WebSearch` are reachable. No new path found in 8+ runs.
- **STRUCTURAL BLOCKER PERSISTS:** every JD/ATS host still egress-blocked (`curl`=000): jobright.ai, ashbyhq.com, greenhouse.io, ycombinator.com, workday, workable, icims, lever, oracle, smartrecruiters, optnation, hnhiring, themuse. ⇒ all visa buckets inferred; candidate must open each link manually.
- **BCG X Campus rung** is a rare bullseye — new-grad rung of the exact target title (FDE AI Engineer) at a very large non-FAANG in-scope employer, with a **Dallas TX** location. Verify sponsorship policy for BCG's new-grad program on the ATS.
- **Materia at Thomson Reuters** (via themuse) is worth verifying — the muse listing is unreachable here but the ATS-through-URL should be findable from TR's careers site directly; if confirmed US + new-grad, promote to Tier 1 in a future run.
- **jobright "travel-agency" spam cluster** — see the durable pattern documented in the exclusions block; do not re-surface these in future runs.
- **CADENCE:** fourth 30-day backfill in ~4 days — near-total overlap expected next run. Net-new was still ~30 rows this run because BCG X's Campus fan-out + Nordstrom Engineer 1 + Applied Systems Assoc AI Automation + PNC BI Enablement + several fresh insurance-Associate DA/DS rows landed after 2026-08-16. Keep the daily pass short — dedup will drop most rows outright.

---

## Run: 2026-08-25 17:15 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Jul 26 – Aug 25 2026)**. Fifth consecutive 30-day backfill; overlaps the 2026-08-20 backfill by ~28 days. Every lead below is cross-checked against the **FULL** prior log (601 URLs / 266 jobright-IDs / 456 company keys) by exact apply-link, jobright-ID, and company+role; exact/effective repeats dropped and listed at the bottom.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse of 5,789 table rows):**
  - `speedyapply/2026-AI-College-Jobs/main/NEW_GRAD_USA.md` — header now **"2027 USA AI New Graduate Positions"** (rolled to 2027 cycle). **This tracker is now almost entirely FAANG-tier** (TikTok/Google/Amazon dominate the in-window rows): 122 rows → 46 on-target non-senior → **all 46 were FAANG-tier or already-logged**. Net-new non-FAANG from this file this run = **0**. Age-stamps still valid; 30-day filter still holds. The non-FAANG new-grad AI rows this tracker used to surface (Nordstrom, Applied Systems, PNC…) are now already in our log and also mirror into jobright.
  - `speedyapply/2026-SWE-College-Jobs/main/NEW_GRAD_USA.md` — 118 rows, only 1 on-target non-senior (Amazon, FAANG, 69d out-of-window). Net-new = 0.
  - `jobright-ai/2026-Engineering-New-Grad` (**master**), `jobright-ai/2026-Data-Analysis-New-Grad` (**master**), `jobright-ai/2026-Business-Analyst-New-Grad` (**master**). jobright rows carry calendar dates; depth this pull reaches Aug 18–25 (all in window). **jobright was the ONLY net-new tracker source this run.**
- **WebSearch (works):** used for (a) verifying Lightfield → found a **direct stable Ashby apply link** (better than jobright); (b) YC `site:ycombinator.com "Forward Deployed Engineer"` sweep; (c) HN "Ask HN: Who is hiring? (August 2026)" (`49156683`) snippet sweep → surfaced **Confido** (net-new roles) as a remote applied-AI employer; (d) DataVisor/Confido verification. WebSearch snippets are the ONLY window into JD text this run.
- **JD VERIFICATION STILL IMPOSSIBLE ON EVERY PATH (re-confirmed live this run):** `curl` on `jobright.ai`, `jobs.ashbyhq.com`, `ycombinator.com` = **HTTP 000** (all tested live this run). By prior-run record: workday/greenhouse/workable/icims/lever/oracle/smartrecruiters/optnation/themuse all egress-blocked too. **Could not read a single JD body via curl.** ⇒ **EVERY visa bucket below is INFERRED from company type + role, NOT from JD text; every seniority marker comes from the title string only** (except where a WebSearch snippet added color, noted inline). Candidate must open each link manually to confirm sponsorship/YoE/clearance.
- **Only `raw.githubusercontent.com` + `WebSearch` are reachable.** No new readable path found this run (ninth+ run confirming this).
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In / OPTnation:** **NOT crawlable** — only reachable as WebSearch snippets, not full pages. HN thread covered via WebSearch snippet only (not the full thread body).
- **Recency:** all jobright leads carry Aug 18–25 calendar dates → all inside the Jul 26–Aug 25 window. speedyapply age-stamps confirmed ≤30d for kept rows (none kept). YC/community leads have NO verifiable post date (ycombinator.com egress-blocked) → confined to the community section, recency-unverified. No dated lead falls outside 30 days.

### Tier 1 — Hot & strong fit (net-new)
_Explicit entry marker + strong applied-AI/target title + commercial (non-defense, non-FAANG) + in-window + real link. Visa INFERRED._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Lightfield | AI-native CRM that assembles itself from email/calendar/meetings (LLM-driven); early-stage startup (Greylock/Lightspeed/Coatue-backed, ex-Tome founders) | **Software Engineer, Applied AI — New Grad / Early Career** | https://jobs.ashbyhq.com/lightfield/fc93a467-773d-4805-b342-bf470950732d | Aug 24 (jobright cal; Ashby live) | Silent, startup — likely OK | **Bullseye:** explicit **New Grad** + **Applied AI** at an LLM-native product co; stack (TypeScript/React/Node/Postgres + LLM CRM features) directly overlaps candidate's TS/React + RAG/LLM work; SF; ~$100–130k; gap: tiny-startup H-1B constraint *after* the 3-yr OPT window | jobright ENG + WebSearch (Ashby direct) |

### Tier 2 — Worth a look (net-new)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Garner Health | Healthcare-navigation / provider-quality data platform; growth-stage | **Data Analyst I** | https://jobright.ai/jobs/info/6a8c7373581f2d7bfdfe3a3e | Aug 24 (jobright cal) | Silent, growth co — likely OK, **verify** | **Explicit "I" DA**; SQL/BI fit; NYC; health-data domain; gap: no applied-AI angle, link unverifiable | jobright DATA |
| C2Q Health Solutions | Healthcare-services data/analytics; small–mid | **Data Engineer I** | https://jobright.ai/jobs/info/6a8d1e41a5639a4810325426 | Aug 24 (jobright cal) | Silent, small/mid — likely OK | **Explicit "I" DE**; dbt/SQL/pipeline fit; Queens NY; gap: healthcare-reporting skew, link unverifiable | jobright ENG |
| R3 Continuum | Behavioral-health / workplace-crisis analytics; mid-size | **Data Analyst I** | https://jobright.ai/jobs/info/6a74df2f7b3417772ade2165 | Aug 21 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Explicit "I" DA**; SQL/BI fit; Bloomington MN; behavioral-health analytics domain; gap: link unverifiable | jobright DATA |
| iHeartMedia | Broadcast radio / digital audio media; large public (non-FAANG) | **Analytics Engineer** (Virtual/Remote) | https://jobright.ai/jobs/info/6a07914ba203b1052e43c54e | Aug 21 (jobright cal) | Silent, larger co — **verify** | **Analytics Engineer target + remote**; dbt/SQL fit; (iHeartMedia logged before only with *Digital Data Analyst* — this Analytics-Eng req is net-new by role); gap: no entry marker → seniority unverified, media domain, link unverifiable | jobright DATA |
| Confido | AI infrastructure for CPG brands (finance/deduction → production, LLM document processing over messy multi-source docs); YC S21, 200+ brands / $20B+ rev | **Applied AI / ML Engineer** | https://jobs.ashbyhq.com/confido/3a95d866-2e8f-432a-927d-8679386cefe2 | Active Aug 2026 (HN "Who is hiring? Aug 2026" + Ashby live) | Silent, startup — likely OK | **Applied-AI target title** + LLM document-processing / eval-of-probabilistic-systems maps directly onto candidate's RAG/LLM production work; Python/Rails/TS/Postgres/AWS/K8s stack; remote-friendly; (Confido *New Grad SWE* already logged — this Applied-AI/ML req is net-new); gap: seniority unread | WebSearch (HN + Ashby direct) |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Confido | CPG-AI infra startup (see Tier 2) | **Forward Deployed Engineer** | https://jobs.ashbyhq.com/confido/e3d42ff2-4ab4-4469-9091-d249b2c7519d | Active Aug 2026 (HN + Ashby) | Silent, startup — likely OK | **FDE target title** BUT customer-facing/enterprise-integration lean (GTM-adjacent) + no entry marker → seniority unverified; remote-friendly | WebSearch (HN + Ashby direct) |
| Smartly Technologies | Ad-creative / social-advertising automation SaaS; mid-large | **Data Analyst** (US remote) | https://jobright.ai/jobs/info/6a8d5982581f2d7bfdfe7235 | Aug 25 (jobright cal) | Silent, larger co — **verify** | DA + remote-US BUT **no entry marker → seniority unverified**; adtech-analytics skew; link unverifiable | jobright DATA |
| Communications & Power Industries (CPI) | RF/microwave & power electronics (defense-adjacent); large | **AI Automation Analyst** | https://jobright.ai/jobs/info/6a877513cde3717f9e9b23d4 | Aug 20 (jobright cal) | **Unclear/conflicting** — RF/microwave co is often ITAR/US-person-required | **Plano TX (in-state, ~30 min)** + AI-automation title BUT CPI's defense-electronics domain frequently carries ITAR/US-person or clearance gates → **verify eligibility before applying**; also "Analyst" not "Engineer"; link unverifiable | jobright ENG |
| KLA | Semiconductor process-control / inspection; very large public | **AI Engineer (Computer Vision / Signal Processing)** | https://jobright.ai/jobs/info/6a8cfaf31d96e6541c8c3aac | Aug 24 (jobright cal) | Silent, larger co — **verify** | AI Engineer target BUT **no entry marker → seniority unverified** + CV/signal-processing (vs candidate's LLM/RAG) skew; Milpitas CA; link unverifiable | jobright ENG |
| XPO | LTL freight / logistics; large public | **Machine Learning Engineer (Hybrid)** | https://jobright.ai/jobs/info/6a88a7aed34f700f87fc9c31 | Aug 21 (jobright cal) | Silent, larger co — **verify** | MLE target BUT **no entry marker → seniority unverified**; Boston MA hybrid; logistics-ML domain; link unverifiable | jobright ENG |
| August | Applied-AI startup (enterprise deploy); early-stage | **Forward Deployed Engineer** | https://jobright.ai/jobs/info/6a87121de8b6601d1290174c | Aug 20 (jobright cal) | Silent, startup — likely OK | **FDE target** BUT **no entry marker → seniority unverified**; NYC; link unverifiable | jobright ENG |
| Raydar | Applied-AI startup; early-stage | **Forward Deployed Engineer** (US) | https://jobright.ai/jobs/info/6a87f13ce8b6601d129055ed | Aug 20 (jobright cal) | Silent, startup — likely OK | **FDE target** BUT **no entry marker → seniority unverified**; US; link unverifiable | jobright ENG |
| Johnson & Johnson MedTech | Medical-device / health tech; very large public | **Clinical DS — Automation and Analytics Engineer** | https://jobright.ai/jobs/info/6a8cba93cde3717f9e9bef94 | Aug 24 (jobright cal) | Silent, larger co — **verify** | Analytics-Engineer-adjacent BUT **no entry marker → seniority unverified**; Irvine CA; medtech/clinical-data domain; link unverifiable | jobright ENG |
| Freddie Mac | Mortgage-finance GSE; very large | **Single Family Data Analyst** | https://jobright.ai/jobs/info/6a84ac5a2f4f0014cae221a8 | Aug 25 (jobright cal) | **Unclear** — GSE/quasi-federal may impose US-person/residency gates | DA BUT **no entry marker** + GSE eligibility risk; McLean VA; mortgage-reporting skew; link unverifiable | jobright DATA |
| Voya Financial | Retirement / asset-management; large public | **CLO Data Analyst (BLGC)** | https://jobright.ai/jobs/info/6a8890364afae74a0834c5d0 | Aug 21 (jobright cal) | Silent, larger co — **verify** | DA BUT **no entry marker → seniority unverified**; Scottsdale AZ; CLO/structured-credit-reporting niche; link unverifiable | jobright DATA |
| City of Tucson | Municipal government | **Data Analyst I** | https://jobright.ai/jobs/info/6a8bf204680f314a29d42276 | Aug 23 (jobright cal) | **Unclear/conflicting** — govt roles often require citizenship/residency | Explicit "I" DA BUT public-sector eligibility gate likely; Tucson AZ; link unverifiable | jobright DATA |
| Stanford University | Research university | **Research Data Analyst 1** | https://jobright.ai/jobs/info/69a0e5c45218a81676721ce6 | Aug 20 (jobright cal) | Silent (university, OPT-common) — **verify** | Explicit "1" DA BUT academic research-analyst / fixed-term (not applied-AI eng); Stanford CA; link unverifiable | jobright DATA |
| CGI | Large IT-services / consulting; very large public | **Data Analyst – Entry Level** | https://jobright.ai/jobs/info/6a8ca9861d96e6541c8c23b2 | Aug 24 (jobright cal) | **Unclear** — IT-services bench model, some reqs US-person-only | **Explicit "Entry Level" + Houston TX** BUT CGI's consulting/bench-staffing pattern (some govt contracts US-person-gated) → verify; link unverifiable | jobright DATA |
| Welocalize | Localization / language-services + AI-data; large | **Generative AI Analyst / Spanish (US)** | https://jobright.ai/jobs/info/6a865a852f4f0014cae297cf | Aug 19 (jobright cal) | Silent, larger co — likely OK | GenAI-adjacent BUT language-annotation/localization QA (not core eng) + **requires Spanish**; US remote; link unverifiable | jobright ENG |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All YC startups → visa: silent, small startup (OPT needs no sponsorship, generally OK for the 3-yr window; tiny startups often can't sponsor H-1B post-OPT — verify). **Net-new only** vs prior runs — the recurring YC FDE cluster (Variance, Aravolta, Luminai, Synthio Labs, HappyRobot, JustAI, Zymbly, FurtherAI, Crustdata) was re-checked and dropped as already-logged._
- **Artifact (artifact-2)** — Forward-Deployed Software Engineer. https://www.ycombinator.com/companies/artifact-2/jobs/8j2BXI0-forward-deployed-software-engineer — FDE target; applied-AI startup; seniority/visa unverified. **Best net-new YC find this run.**
- **Dayjob** — Founding Forward Deployed Engineer (US), **Austin TX**. https://www.ycombinator.com/companies/dayjob/jobs/BHdVVNM-founding-forward-deployed-engineer-us — AI agents for short-haul trucking; **TX in-state** + FDE target BUT **"Founding" → high-ownership/likely-senior**, verify entry fit. Seniority/visa unverified.
- **TrueMile (F26)** — Founding Forward Deployed Engineer / Integrations (AI agents that run trucking ops). Company jobs page: https://www.ycombinator.com/companies/truemile — **exact job slug not captured (JD egress-blocked)**; "Founding" → senior-lean. Open the company page to find the live req.
- **Halluminate (S25)** — Member of Technical Staff — Forward Deployed Engineer (data + RL environments to automate knowledge work). Company jobs page: https://www.ycombinator.com/companies/halluminate — **exact job slug not captured (JD egress-blocked)**; MTS title → seniority unverified.

### Community / informal leads — other sources
- **Confido (YC S21) via HN "Ask HN: Who is hiring? (August 2026)" (`49156683`):** remote applied-AI employer for CPG (OLIPOP/Tropicana/Simple Mills/Dr. Squatch/200+ brands); HN post lists **Applied AI Engineers, MLOps Engineers, Forward Deployed Engineers, Backend/Full-Stack** on Python/Rails/TS/Postgres/AWS/K8s/LLMs. Direct Ashby apply links captured above (Applied AI/ML Eng → Tier 2; FDE → Tier 3; New-Grad-SWE already logged). **Only genuinely on-target HN employer surfaced this run.**
- HN thread otherwise low-yield on entry-level (ML6 senior EU, Seeq staff/principal, Detections.ai full-stack senior) — not padded in.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Defense / clearance / federal / ITAR:** A-TEK (Federal AI Solutions Engineer ×2 — McLean VA), AMERICAN SYSTEMS (Data Engineer Junior — Quantico VA), Dark Wolf (Junior Data Engineer — Chantilly VA), Redhorse Corporation (Junior Graph Data Engineer **with Security Clearance** — Arlington VA), Targeted Approach LLC (Data Analyst Junior — **Active Secret Clearance Required** — DC), Chenega Corporation / Chenega Defense & Aerospace / Chenega Professional Services (Data Analyst ×3 — Alexandria VA), Constellis (Data Analyst ×2 — Philadelphia PA / Lakewood CO), Nyla Technology Solutions (Data Engineer ×2 — Arlington VA), Guidehouse (Public Health DE / DE ×2 — San Antonio TX), GRVTY (Data Engineer — Chantilly VA), INDUS Technology (Power Platform DA — Newport RI), Hunter Strategy (Data Analyst), Dhaka Technologies (Data Analyst PSH FSAOPS — DC), Naval Nuclear Laboratory (Associate Data Engineer — Niskayuna NY), Avalore.ai (AI/ML Engineer ×2 — Arlington VA, intel-adjacent), SpaceX (ML Engineer Surrogate Modeling / Data Engineer Starlink / Application SWE Applied AI ×3 — ITAR).
- **FAANG-tier (referral-handled or excluded):** Alphabet Inc. (Machine Learning Engineer — Mountain View), all TikTok/Google/Amazon rows in NEW_GRAD_USA (now the bulk of that tracker).
- **Non-US (F-1 OPT is US-only):** Applied Systems Canada (Associate AI Engineer — Toronto), Manulife (Associate DS GenAI — Toronto), Yelp (Entry-Level MLE — Remote Canada/Toronto), BMO (Applied AI Scientist GenAI — Toronto), Connor, Clark & Lunn Infrastructure (Quantitative Equity DA — Vancouver), Rodan Energy (AI Solutions Specialist Co-op — Mississauga ON).
- **PhD / postdoc / research-only or non-data false-positive:** Johnson & Johnson Innovative Medicine (Translational Post Doctoral Researcher — Agentic AI ×5 cities), BioSpace (Postdoctoral Fellow AI/ML Cell-Culture — Indianapolis), KPMG US (Tax Associate — JD/**LLM** law-degree false-positive, not an ML role).
- **Consulting bench / staffing / prop-quant / master-data / co-op-timing:** Procter & Gamble (DE Fabric Care — Cincinnati, prior-logged mid-level), Deeter Analytics (MLE — prior-logged mid-level), Tennant Company (MLE ×2 — Golden Valley MN, prior-logged mid-level), Traba (SWE Applied AI — NYC, prior-logged), UST (Data Engineer — Bellevue WA, prior-logged), Publicis Groupe (Data Analyst — West Chicago, prior spam pattern), Cawley & Bergmann (**Mid-Level** Data Analyst — Newark), Sevan Multi-Site Solutions (Help-Desk & AI Solutions — Downers Grove, prior spam-adjacent), Perdue Farms (Customer/Vendor **Master** Data Analyst — Salisbury MD), Tekmerion Capital Management (Data Analyst — NYC, prop-quant buy-side), Audax Group / Audax Private Equity (Data Engineer / Data Analyst **CO-OP** ×2 — Boston, student co-op timing mismatch), Touro University (Data Analyst — NYC), Prolific (survey-participant listing miscategorized).
- **Effective-duplicate against prior log (same company+role already logged, dropped this run):** Nordstrom (Engineer 1: AI Agentic Solutions — logged 08-20 via Workday), Applied Systems (Associate AI Automation Engineer — logged 08-20 via iCIMS), OneStream Software (Associate AI Engineer — logged 06-23; AI Forward Deployed Engineer — logged 08-20), Upstart (Applied Scientist — de-duped out prior run), Innodata (Generative AI Associate ×9 states — prior "multistate repost spam"), Guidehouse/Nyla/UST/P&G/Traba/Tennant/Deeter (all prior exclusions above), Freddie Mac-adjacent none.
- **Effective-duplicate YC (same company+role/link already logged):** Variance (FDE AI Engineer), Aravolta (FDE), Luminai (FDE), Synthio Labs (FDE Tech + Product), HappyRobot (FDE), JustAI (FDE), Zymbly (FDE), FurtherAI (FDE), Crustdata (Founding FDE), Confido (New Grad SWE — YC-hosted link already logged; only the Ashby Applied-AI/ML + FDE reqs kept as net-new), DataVisor (Data Scientist AI Solutions — logged twice), Astrana Health (FDE).
- **Spam / non-fit:** the recurring jobright "travel-agency / logistics shell" Junior-DA cluster documented 08-20 (not re-surfaced this run — depth didn't reach it).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal net-new titles this run:** "**Software Engineer, Applied AI (New Grad / Early Career)**" (Lightfield — the single cleanest bullseye; "Applied AI" + "New Grad/Early Career" as a paired grep), "**Applied AI / ML Engineer**" (Confido), "**Analytics Engineer**" standalone (iHeartMedia — remote), "**AI Automation Analyst**" (CPI — the *analyst* side of AI-automation, adjacent to the "AI Automation Engineer" title that keeps appearing), "**Clinical DS — Automation and Analytics Engineer**" (J&J MedTech — hybrid DS/AnalyticsEng title).
- **Entry-rung qualifiers that keep paying off** (grep these prefixes, not the free words "entry-level"): New Grad / Early Career / Associate / Junior / I / 1 / Entry Level — this run: Lightfield (New Grad Applied AI), Garner Health (DA I), C2Q (DE I), R3 Continuum (DA I), City of Tucson (DA I), Stanford (Research DA 1), CGI (DA Entry Level).
- **TX in-state hits this run** (closest-to-home): **CPI AI Automation Analyst — Plano TX** (verify ITAR), **CGI Data Analyst Entry Level — Houston TX** (verify bench/US-person), **Dayjob Founding FDE — Austin TX** (verify "Founding" seniority). None is a clean bullseye; all carry an eligibility or seniority caveat.
- **YC FDE cluster is now ~90% already-logged** — this run only Artifact + Dayjob + TrueMile + Halluminate were net-new; the previously-productive names (Variance/Aravolta/Luminai/Synthio/HappyRobot/JustAI/Zymbly) are all in the log. The `site:ycombinator.com "Forward Deployed Engineer"` query is hitting diminishing returns; pair it with the **Applied AI Engineer** and **New Grad Software Engineer** YC variants going forward.
- **speedyapply AI tracker has gone FAANG-heavy** — after the 2027-cycle rollover its in-window rows are dominated by TikTok/Google/Amazon. It is no longer a reliable net-new non-FAANG source; **jobright masters are now the primary net-new tracker.** Keep pulling speedyapply for the occasional non-FAANG new-grad ATS link, but expect near-zero net-new from it.

### TODO / notes for next (daily) run
- **SPINE UNCHANGED & CONFIRMED (fifth consecutive backfill):** `raw.githubusercontent.com/jobright-ai/2026-{Engineering,Data-Analysis,Business-Analyst}-New-Grad/master/README.md` are now the **primary** net-new source; speedyapply AI/SWE NEW_GRAD_USA files have gone FAANG-heavy (keep pulling but expect ~0 net-new non-FAANG). Only `raw.githubusercontent.com` + `WebSearch` reachable.
- **STRUCTURAL BLOCKER PERSISTS:** every JD/ATS host still egress-blocked (`curl`=000): jobright.ai, jobs.ashbyhq.com, ycombinator.com, workday, greenhouse, workable, icims, lever, oracle, smartrecruiters, optnation, themuse. ⇒ all visa buckets inferred; candidate must open each link manually. **WebSearch snippets are the only JD-text window** — use them to verify the top 2–3 leads per run (worked for Lightfield → Ashby direct link this run).
- **Lightfield (SWE Applied AI, New Grad, SF)** is this run's bullseye — verify sponsorship-after-OPT posture; Ashby link is stable and direct.
- **Confido (YC S21)** is worth a full look — multiple on-target remote reqs (Applied AI/ML Eng, FDE, New Grad SWE) with direct Ashby links; surfaced via HN. Good recurring employer to re-check.
- **CPI (Plano TX) + CGI (Houston TX) + Dayjob (Austin TX)** are the in-state hits but ALL carry an eligibility/seniority caveat — none is a clean apply.
- **CADENCE:** fifth 30-day backfill in ~5 days — near-total overlap. Net-new this run was smaller (~20 rows) because BCG X's Aug-19 fan-out and the insurance-Associate wave were already captured 08-20; jobright depth only advanced to Aug 25. Keep the daily pass short — dedup will drop most rows outright.

---

## Run: 2026-08-31 17:11 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Aug 1 – Aug 31 2026)**. Sixth consecutive 30-day backfill; overlaps the 2026-08-25 backfill by ~24 days. Every lead below cross-checked against the **FULL** prior log (625 URLs / 283 jobright-IDs) by exact apply-link + jobright-ID + company+role; exact/effective repeats dropped and listed at the bottom.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `raw.githubusercontent.com/jobright-ai/2026-Engineering-New-Grad/master/README.md` (7,999 rows), `.../2026-Data-Analysis-New-Grad/...` (377 rows), `.../2026-Business-Analyst-New-Grad/...` (108 rows). All rows carry calendar post-dates; parsed, filtered to Aug 1–31, on-target titles, non-senior, non-FAANG, and deduped against the full prior log. **jobright masters were again the primary net-new tracker source.** BA tracker yielded 0 net-new on-target in-window.
- **`speedyapply/2026-AI-College-Jobs` NOT re-pulled this run** — five prior consecutive backfills confirmed it rolled to the 2027 cycle and went FAANG-heavy (TikTok/Google/Amazon dominate; net-new non-FAANG ≈ 0). Deprioritized to save budget for jobright + WebSearch verification. **This is a partial-coverage gap, stated honestly** — a future run could re-pull it for the occasional non-FAANG ATS link.
- **WebSearch (works):** used to (a) VERIFY the top leads — confirmed **UnitedHealth Associate AI/ML Engineer** is real ($77k–$137.6k, Optum, hybrid Eden Prairie) and **New York Life Associate Full-Stack AI Engineer** is real (stack = multi-agent/RAG/MLOps/LLMOps on AWS/GCP — a bullseye); (b) find direct ATS links (**Together AI GTM Engineer** → real greenhouse link); (c) rule out a false lead (**Gradial "Applied AI Engineer"** = **4+ yrs / $130–220k = mid-level, EXCLUDED**); (d) sweep YC `site:ycombinator.com "forward deployed engineer"` and HN. WebSearch snippets are the ONLY JD-text window.
- **STRUCTURAL EGRESS BLOCK PERSISTS (re-confirmed live this run via proxy status):** the agent proxy returns **403 CONNECT** for jobright.ai, jobs.ashbyhq.com, ycombinator.com, greenhouse.io (and by prior record workday/lever/icims/workable). `curl` = HTTP 000 on all of them. ⇒ **Could not read a single JD body directly.** Every visa bucket is **INFERRED from company type + role**, and every seniority marker (except where a WebSearch snippet added color, noted inline) comes from the **title string only**. Candidate MUST open each link manually to confirm sponsorship / YoE / clearance.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In: NOT crawlable** — reachable only as WebSearch snippets, never full pages/threads. **HN "Ask HN: Who is hiring? (September 2026)" is NOT posted yet** (checked — only through August 2026, thread `49156683`, already mined last run). So **no net-new HN thread this run.**
- **Recency:** every tracker lead carries an Aug 1–31 calendar date → all inside window. YC/HN community leads have NO verifiable post date (YC pages egress-blocked) → confined to the community section, recency-unverified. No dated lead falls outside 30 days.

### Tier 1 — Hot & strong fit (net-new)
_Entry/early marker + on-target AI/ML title + commercial (non-defense, non-FAANG) + in-window + real link. Top two JD-verified via WebSearch. Visa still INFERRED._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| UnitedHealth Group (Optum) | Health insurance + health-services/data (Optum); very large public (non-FAANG) | **Associate AI/ML Engineer** (Hybrid, Eden Prairie MN) | https://jobright.ai/jobs/info/6a91f1a18e596854533786dd | Aug 27 (jobright cal) | Silent, larger co — **verify** | **Bullseye entry AI/ML role**; WebSearch-confirmed real ($77k–$137.6k, Optum). Python/ML production fit; gap: large co has real immigration policy → confirm sponsorship posture. Careers site also lists it under careers.unitedhealthgroup.com | jobright ENG + WebSearch (careers/mntech confirm) |
| New York Life | Mutual life insurer; very large (non-FAANG) | **Associate - Full-Stack AI Engineer** (Hybrid, NYC) | https://jobright.ai/jobs/info/6a90a904a19886486676284b | Aug 27 (jobright cal) | Silent, larger co — **verify** | **Bullseye:** JD (WebSearch) = build multi-agent systems, **RAG/knowledge platforms, orchestration, MLOps/LLMOps on AWS/GCP** + full-stack — maps directly onto candidate's RAG/LangGraph + TS/React work. NOTE: a **Senior Associate** variant also exists — target the plain **Associate** req. Gap: sponsorship at a large insurer | jobright ENG + WebSearch (careers.newyorklife.com / Built In confirm) |
| Ahold Delhaize USA | Grocery retail group (Stop & Shop / Food Lion / Giant); very large (non-FAANG) | **Spring AI/ML Engineer Co-op** (Hybrid, Quincy MA) | https://jobright.ai/jobs/info/6a958ceff28891320e85c56f | Aug 31 (jobright cal) | Silent, larger co — **verify** | **Internship/co-op** on the target list; AI/ML Engineer title; clean applied-ML fit; gaps: co-op (not FTE), MA relocation, large-co sponsorship policy | jobright ENG |

### Tier 2 — Worth a look (net-new)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Morgan Stanley | Global bank / wealth & investment mgmt; very large public | **Junior Data Analyst** (On Site, **Dallas TX**) | https://jobright.ai/jobs/info/6a7f4daaad9ff00c26bad70a | Aug 30 (jobright cal) | Silent, larger co — **verify** | **IN-STATE (Dallas, ~15 min from Richardson)** + explicit **Junior** marker; clean entry DA; gap: DA not applied-AI, and a large bank has firm immigration policy → verify sponsorship | jobright DATA |
| AAA Auto Club Enterprises | Auto club / insurance & member services; large | **Associate Data Engineer** (Hybrid, Costa Mesa CA) | https://jobright.ai/jobs/info/6a91b945a27a2d3c9848979f | Aug 27 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** + Data Engineer; dbt/SQL/pipeline fit; gap: no applied-AI angle, CA relocation | jobright ENG |
| UST | Global IT services / digital engineering; large | **Associate Data Engineer** (On Site, **Frisco TX**) | https://jobright.ai/jobs/info/6a8dff92581f2d7bfdfea709 | Aug 25 (jobright cal) | Silent, larger co — **verify** (bench/consulting model) | **IN-STATE (Frisco TX)** + **Associate** marker; DE fit; (UST logged before only via other reqs — this Frisco Associate DE is net-new); gap: IT-services bench model, some reqs US-person-gated | jobright ENG |
| Together AI | Open-model AI cloud / LLM training & inference infra; growth-stage startup ($ well-funded) | **GTM Engineer** (jobright title: "GTM Data Analytics Engineer") (SF) | https://job-boards.greenhouse.io/togetherai/jobs/5178712007 | Aug 28 (jobright cal; greenhouse live) | Silent, startup/growth — likely OK, **verify** | AI-native company + analytics/data-eng-for-GTM (SQL/warehouse/pipelines) — domain is a strong pull; **real direct greenhouse link**; gaps: GTM/revops flavor (not core ML), no entry marker → seniority unverified | jobright DATA + WebSearch (greenhouse direct) |
| Fieldguide | Applied-AI platform for audit/advisory firms; funded startup | **AI Engineer** (Hybrid, SF) | https://jobright.ai/jobs/info/6a1dca783e538a28c204bdab | Aug 27 (jobright cal) | Silent, startup — likely OK | Applied-AI product startup + **AI Engineer** target; LLM-over-documents domain overlaps candidate's RAG work; gap: no entry marker → seniority unverified, SF relocation | jobright ENG |
| Invenergy | Private renewable-energy developer/operator; large | **Analyst, Applied AI** (Hybrid, Chicago IL) | https://jobright.ai/jobs/info/6a8f5c48d7c91d0cf446eec1 | Aug 25 (jobright cal) | Silent, larger co — **verify** | **"Applied AI"** in title (analyst side) — applied-AI + analytics blend fits the profile's dual skew; gap: "Analyst" not "Engineer", energy domain, seniority unverified | jobright ENG |
| Aflac | Supplemental insurance; large public | **Data Analyst** (Remote) | https://jobright.ai/jobs/info/6a8ef64ea10ee661e24d5a33 | Aug 26 (jobright cal) | Silent, larger co — **verify** | **Remote** + large insurer DA; SQL/BI fit; gaps: no entry marker → seniority unverified, no applied-AI angle | jobright DATA |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted (basis) | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Thumbtack | Home-services marketplace; growth-stage | **Software Engineer, AI/ML Infrastructure** (Remote US) | https://jobright.ai/jobs/info/6a5adca04da96a42cfd97998 | Aug 31 (jobright cal) | Silent, larger co — **verify** | AI/ML + **remote US** BUT no entry marker → seniority unverified + infra (not applied-product) skew | jobright ENG |
| Target | Big-box retail; very large public (non-FAANG) | **Data Engineer - Finance AI Solutions** (Hybrid, Brooklyn Park MN) | https://jobright.ai/jobs/info/6a91cbfcc12c90443efc849f | Aug 29 (jobright cal) | Silent, larger co — **verify** | DE + AI-solutions domain BUT no entry marker → seniority unverified | jobright ENG |
| The D. E. Shaw Group | Quant hedge fund (this req is **non-trading / Human Capital**) | **AI Engineer – Human Capital** (On Site, NYC) | https://jobright.ai/jobs/info/6a5484dcc8eb0843027b029e | Aug 29 (jobright cal) | Silent, larger co — **verify** | **People-analytics-adjacent AI eng** (matches the "People Analytics / HR Data" target) BUT DES is highly selective + no entry marker → seniority unverified | jobright ENG |
| CoreWeave | GPU/AI cloud; large public | **Software Engineer, Inference AI/ML** (Hybrid, Bellevue WA) | https://jobright.ai/jobs/info/6a06fad74a0a6a7e7d81d873 | Aug 29 (jobright cal) | Silent, larger co — **verify** | AI/ML title BUT inference-infra skew + no entry marker → seniority unverified | jobright ENG |
| Aircall | Cloud phone / call-center SaaS; mid-large | **Forward Deployed Engineer (AI Solutions) – NA West** (Hybrid, SF) | https://jobright.ai/jobs/info/6a8fc4c92e254e06fb9ee2ce | Aug 26 (jobright cal) | Silent, larger co — **verify** | **FDE + AI Solutions** target titles BUT customer-facing lean + no entry marker → seniority unverified | jobright ENG |
| Nextpower | Applied-AI startup; early-stage | **Forward Deployed Engineer (AI)** (On Site, Fremont CA) | https://jobright.ai/jobs/info/6a5e3ebdf3674a0545d27c8b | Aug 28 (jobright cal) | Silent, startup — likely OK | **FDE** target BUT no entry marker → seniority unverified; on-site CA | jobright ENG |
| Slalom | Commercial management/tech consulting; large | **Associate Consultant - AI Engineering** (Hybrid, Atlanta/Chicago/DC) | https://jobright.ai/jobs/info/6a8f0e9df841e649a71905ec | Aug 26 (jobright cal) | Silent, larger co — **verify** | **Associate** + AI Engineering BUT consulting-bench staffing model (utilization risk); commercial (not defense) | jobright ENG |
| University of Central Florida | Public university | **AI Automation Designer I** (On Site, Orlando FL) | https://jobright.ai/jobs/info/6a919c199864261ccd29dc7c | Aug 28 (jobright cal) | Silent (university, OPT-common) — **verify** | Explicit **"I"** entry marker + AI-automation BUT "Designer" (RPA/workflow-automation) is adjacent, not core ML eng; public-university role | jobright ENG |
| Fortegra | Specialty insurance (Tiptree); mid-large | **Applied AI Engineer** (Iselin NJ) | https://www.linkedin.com/jobs/view/applied-ai-engineer-at-fortegra-4402810009 | ~Aug 2026 (LinkedIn, exact date unread) | Silent, larger co — **verify** | **Applied AI Engineer** target title at an insurer BUT no entry marker → seniority unverified; LinkedIn link (JD egress-blocked, unverified) | WebSearch (LinkedIn) |
| Crew | Data/analytics services; mid-size | **Data/Analytics Engineer** (Hybrid, Oak Park Heights MN) | https://jobright.ai/jobs/info/6a90a6f2d96ad228f12628fa | Aug 27 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Analytics Engineer** target BUT no entry marker → seniority unverified | jobright ENG |
| TheGuarantors | Insurtech / fintech for renters & landlords; growth-stage | **Data Engineer** (Hybrid, NYC) | https://jobright.ai/jobs/info/6a8dc84525fc4e7ae3dbdc87 | Aug 25 (jobright cal) | Silent, growth co — likely OK, **verify** | DE fit BUT no entry marker → seniority unverified | jobright DATA |
| Skyworks Solutions | RF/analog semiconductors; large public | **Data Engineering Co-Op (Jun–Dec '27)** (On Site, Irvine CA) | https://jobright.ai/jobs/info/6a918866c12c90443efc68d5 | Aug 28 (jobright cal) | Silent, larger co — **verify** (semis may carry export-control) | **Co-op/internship** + DE fit BUT '27 co-op timing + semis export-control risk; CA on-site | jobright ENG |
| GRAIL | Cancer-detection biotech; large | **Data Engineer 1, Operational Technology** (On Site, Durham NC) | https://jobright.ai/jobs/info/6a90cab00bd89e205d24c5a8 | Aug 27 (jobright cal) | Silent, larger co — **verify** | Explicit **"1"** entry marker BUT OT/manufacturing-ops data (not applied-AI); NC on-site | jobright ENG |
| Legend Biotech | Cell-therapy biotech; large | **Associate CMC Process Data Analyst** (On Site, Raritan NJ) | https://jobright.ai/jobs/info/6a904f007c32860d14cf8936 | Aug 27 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** BUT CMC/process-data niche (bio-manufacturing), not applied-AI; NJ on-site | jobright DATA |
| Novobi | NetSuite/ERP + analytics consultancy; small–mid | **AI Solutions Consultant** (Remote) | https://jobright.ai/jobs/info/6a9065707c32860d14cf912a | Aug 27 (jobright cal) | Silent, small/mid — likely OK | **AI Solutions** adjacent + remote BUT consultant (client-facing/ERP) skew, not core eng | jobright ENG |
| Tax Relief Advocates | Consumer tax-relief services; mid-size | **Junior AI Data Engineer (Marketing)** (On Site, Irvine CA) | https://jobright.ai/jobs/info/6a7e131be2030208f27677ae | Aug 27 (jobright cal) | Silent, mid-size — likely OK | Explicit **Junior** + AI Data Engineer BUT marketing-data focus at a tax-relief firm (verify legitimacy/quality); CA on-site | jobright ENG |

### Community / informal leads — YC Forward-Deployed-Engineer cluster (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_All net-new vs prior log (prior YC FDE names — Variance/Aravolta/Luminai/Synthio/HappyRobot/JustAI/Zymbly/FurtherAI/Crustdata/Artifact/Dayjob — re-checked and NOT re-listed). Visa: silent small startup → OPT generally OK for the 3-yr window; tiny startups often can't sponsor H-1B after → verify. **US-only ones kept; Peakflo (India) & Leeroo (London) excluded.**_
- **Truss** — Forward-Deployed AI Engineer. https://www.ycombinator.com/companies/truss/jobs/WbT3z0n-forward-deployed-ai-engineer — **US remote + Austin TX in-person option** ($125–175k US per snippet); **TX angle**; seniority unverified. Best net-new YC find this run.
- **Speedy Labs** — Forward Deployed Engineer (Remote – US time zones). https://www.ycombinator.com/companies/speedy-labs/jobs/O9XWRyK-forward-deployed-engineer-remote-us-time-zones — remote US; seniority unverified.
- **loopfour** — Forward Deployed Engineer (Remote, Central Time). https://www.ycombinator.com/companies/loopfour/jobs/Adu5RRb-forward-deployed-engineer — remote; seniority unverified.
- **JustPaid** — Forward Deployed Engineer (work anywhere). https://www.ycombinator.com/companies/justpaid/jobs/Adu5RRb-forward-deployed-engineer-work-anywhere — remote; AI finance-ops; seniority unverified.
- **gaiia** — Forward Deployed Engineers (100% remote). https://www.ycombinator.com/companies/gaiia/jobs/cMh7LTQ-forward-deployed-engineers — remote; telecom-AI; seniority unverified.
- **screenpipe** — Forward Deployed Engineer (Enterprise). https://www.ycombinator.com/companies/screenpipe/jobs/EudBGQb-forward-deployed-engineer-enterprise — seniority unverified.

### Community / informal leads — HN "Who is hiring? (August 2026)" (thread `49156683`; snippet-only, no stable per-post link captured → recency/seniority UNVERIFIED)
- **U.S. Bank** — AI engineer building production LLM systems incl. a **RAG assistant** (per HN snippet). No stable direct link captured (bank careers site egress-blocked); flagged for manual follow-up. Fit: production RAG = bullseye; large bank → verify sponsorship.
- **Ojin** — Product Engineer building infra for real-time AI agents; **LangGraph/LangChain/MCP/RAG/vector DBs a strong plus** (per HN snippet). No stable direct link captured; flagged. Fit: stack overlaps candidate exactly; seniority/visa unverified.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Non-US (F-1 OPT is US-only):** Affinda (AI Solutions Engineer — Australia), Accenture New Zealand (AI/ML Computational Science — Auckland), Later (AI Automation Co-op — Vancouver), Dentalcorp (Associate DE — Toronto), Spaceium YC S24 (Robotic AI Engineer — Ottawa), Mark Anthony Group / Mission Hill Family Estate (AI Solutions Specialist — West Kelowna BC), Netcom Training (Trainee DA — Liverpool UK), Koch Engineered Solutions (DA In-line Inspection — North Vancouver BC), Starcom Canada (Applied DS/ML Coordinator — Toronto), GRAYCE (Graduate DA — London), College of Nurses of Ontario (Data Analyst-1 — Toronto), Peakflo (FDE — India), Leeroo (FDE — London), Graphcore (Graduate MLE Applied AI — Bristol UK).
- **Defense / clearance / federal / ITAR:** Avalore.ai (DE + DA ×2 — Arlington VA, intel-adjacent), The Aerospace Corporation (Real-time Launch Ops SW & DE — El Segundo), SpaceX (Applied AI Starlink / Inference AI Data Eng / AI Engineer Special Programs **TS clearance** — ITAR ×3+), AMERICAN SYSTEMS (DE Junior — Quantico), Military Spouse Jobs (Cleared ETL DE **TS/SCI w/ poly** — Chantilly), BAE Systems (AI/ML Solutions Engineer — Rockville), Booz Allen Hamilton (DE / Agentic AI Engineer / **AI Engineer Junior** — Arlington/Annapolis Jct/San Antonio ×3+), EY Government & Public Sector (GenAI Developer — McLean), GRVTY (DE — Chantilly), Nyla Technology Solutions (DE — Arlington), MetroStar (Associate DE — federal), Amivero (DA — federal), Blu Omega (Junior DA — Ashburn, federal), Steampunk (DA — McLean, federal), 2ndWave LLC (DA I — DC), Henry M. Jackson Foundation (DA I — military medicine, Bethesda), Analytical Mechanics Associates (AI/ML Research Associate — NASA-adjacent).
- **FAANG-tier / ByteDance-TikTok (referral-handled or excluded):** ByteDance (Visual Generation MLE / Video-Image AI/ML SWE / E-Commerce Risk MLE / AI-LLM Network SWE — all "2027 Start", mostly PhD ×5+), Ecommerce Guide (MLE Graduate 2027 — ByteDance repost).
- **PhD / research-only / non-applied:** CHEManager (Computational Chemist & MLOps — research), Stanford University (Research DA 12-mo fixed-term — academic), National Radio Astronomy Observatory (Scientific DA I/II — radio-astronomy research), Qualcomm (ML Compiler — NY, compiler-not-applied + seniority unclear).
- **Verified NOT entry-level (WebSearch JD check):** **Gradial (Applied AI Engineer — Seattle) = 4+ yrs experience, $130–220k → mid-level. Dropped despite matching title.**
- **Effective-duplicate vs prior log (same company+role already logged):** OneStream Software (Associate AI Engineer ×3 IDs — logged 06-23; AI Engineer Birmingham MI counted effective-dup by company+role), Upstart (Applied Scientist — de-duped prior runs), XPO (ML Engineer — logged 08-25), UST (Data Engineer/MLOps other reqs prior-logged; only Frisco **Associate** DE kept net-new), True Anomaly (Data Engineer I — space/defense, prior excluded), Tata Consultancy Services (AI Engineer Minneapolis / Junior DE Plano TX — bench, prior pattern), Publicis Groupe (DA West Chicago — prior spam pattern), Capgemini / Cognizant / ICF (Junior DE / Mapping DA / DA-UAT — consulting bench).
- **Niche / non-fit / trading-floor:** Pace Analytical (Chromatography DA), Lockton (Pharmacy DA), DaVita (Clinical DA — remote), Children's Hospital of Philadelphia (DA I — clinical/neurocritical), DHL Supply Chain (Business DA **II** — level 2), Bracebridge Capital (Machine Learning **Analyst** — hedge-fund/prop, trading-adjacent), A.P. Moller-Maersk / Performance Team (DA — logistics ops ×3), Eviction Defense Collaborative (DA — small legal-aid nonprofit), iTradeNetwork (AI/ML SWE — Bay Area, seniority unverified), Jacobs (AI Developer ×4 — engineering/govt-services, Reston VA clearance-adjacent).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal net-new titles this run:** "**Associate AI/ML Engineer**" (UnitedHealth — cleanest entry-marker + AI/ML pairing), "**Associate - Full-Stack AI Engineer**" (New York Life — the RAG/agentic bullseye), "**AI/ML Engineer Co-op**" (Ahold Delhaize — internship variant of the AI/ML title), "**AI Engineer – Human Capital**" (D.E. Shaw — the People-Analytics × AI-eng crossover, worth grepping as an HR-data-AI adjacency), "**Analyst, Applied AI**" (Invenergy — the *analyst* side of Applied AI), "**GTM Data Analytics Engineer / GTM Engineer**" (Together AI — analytics-eng at an AI-infra company), "**AI Automation Designer I**" (UCF — RPA-adjacent entry title).
- **Entry-rung qualifiers that keep paying off** (grep these prefixes, not free-text "entry-level"): Associate / Junior / New Grad / Co-op / I / 1. This run: UnitedHealth (Associate), New York Life (Associate), AAA (Associate), UST (Associate), Legend Biotech (Associate), Slalom (Associate Consultant), Morgan Stanley (Junior DA), Tax Relief Advocates (Junior), UCF (Designer **I**), GRAIL (DE **1**), Ahold Delhaize / Skyworks (Co-op).
- **TX in-state hits this run** (closest-to-home): **Morgan Stanley Junior DA — Dallas TX** (cleanest in-state entry role, verify bank sponsorship), **UST Associate DE — Frisco TX** (verify bench/US-person), **Truss FDE — Austin TX in-person option** (YC, verify seniority). Also excluded-but-in-state: TCS Junior DE — Plano TX (bench).
- **YC FDE cluster keeps regenerating** — 6 net-new US FDE names this run (Truss/Speedy Labs/loopfour/JustPaid/gaiia/screenpipe) on top of the ~14 already logged. The `site:ycombinator.com "forward deployed engineer"` query still yields net-new; JD egress-block means all stay seniority-unverified. Pair with "Applied AI Engineer" + "New Grad" YC variants (both low-yield this run).

### TODO / notes for next (daily) run
- **SPINE CONFIRMED (sixth consecutive backfill):** `raw.githubusercontent.com/jobright-ai/2026-{Engineering,Data-Analysis,Business-Analyst}-New-Grad/master/README.md` remain the **primary net-new source**. Only `raw.githubusercontent.com` + `WebSearch` reachable; **proxy 403s every ATS/JD host** (jobright.ai, ashbyhq, ycombinator, greenhouse, workday…) — re-confirmed live via proxy status this run.
- **speedyapply AI tracker deprioritized** (2027-cycle FAANG-heavy, ~0 net-new non-FAANG for 5 runs) — a future run may re-pull it once to confirm, but expect near-zero. **Stated as a partial-coverage gap this run.**
- **WebSearch is the ONLY JD-text window** — use it to verify the top 2–3 leads per run. Worked twice this run: confirmed UnitedHealth + New York Life are real bullseyes, and killed Gradial (mid-level, not entry). Keep doing this — it prevents padding.
- **Top verified leads to action:** UnitedHealth **Associate AI/ML Engineer** + New York Life **Associate Full-Stack AI Engineer** (both JD-verified, both large insurers → confirm sponsorship posture). In-state: Morgan Stanley **Junior DA — Dallas** + UST **Associate DE — Frisco**.
- **HN September 2026 "Who is hiring?" was not yet posted** (Aug 31) — the daily run in early Sept should mine it fresh (thread will be a new item id, ~Sept 1–2).
- **CADENCE:** sixth 30-day backfill in ~6 days → heavy overlap; net-new this run ≈ 25 tracker rows + 6 YC FDE + 2 HN informal, because jobright depth advanced ~Aug 25→31 and the rest of the window was already captured. Keep the daily pass short — dedup will drop most rows.

---

## Run: 2026-09-01 17:12 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Aug 2 – Sep 1 2026)**. Seventh consecutive 30-day backfill; overlaps the 2026-08-31 backfill by ~29 days. Every lead below cross-checked against the **FULL** prior log (657 URLs / 307 jobright-IDs) by exact apply-link + jobright-ID + company+role; exact/effective repeats dropped and listed at the bottom. Net-new this run is small by design — sixth+ near-total-overlap backfill; jobright depth only advanced ~Aug 31 → Sep 1.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `raw.githubusercontent.com/jobright-ai/2026-Engineering-New-Grad/master/README.md` (**7,989 rows**), `.../2026-Data-Analysis-New-Grad/...` (**390 rows**), `.../2026-Business-Analyst-New-Grad/...` (**113 rows**). All rows carry calendar post-dates; parsed, filtered to Aug 2–Sep 1, on-target titles, non-senior, non-FAANG, US/remote, and deduped against the full prior log. **jobright masters were again the primary (only) net-new tracker source.** BA tracker yielded **0** net-new on-target in-window.
- **`speedyapply/2026-AI-College-Jobs` + `2026-SWE-College-Jobs` NOT re-pulled this run** — six prior consecutive backfills confirmed they rolled to the 2027 cycle and went FAANG-heavy (TikTok/Google/Amazon dominate; net-new non-FAANG ≈ 0). Deprioritized to spend budget on jobright + WebSearch verification. **Stated partial-coverage gap** — a future run may re-pull once for the occasional non-FAANG ATS link.
- **WebSearch (works) — used to VERIFY/KILL the top leads (the only JD-text window):**
  - **VERIFIED real & on-target:** Commonfund AI/ML Development Analyst (explicit "immediate hire, 2026 grads" + Agentic AI/Python/SQL/web-apps, ~$72–108k), Unity **Machine Learning Engineer New Grad** (real; ~$112.7–169.1k; note PhD vs non-PhD variants — see below), American Express **Data Engineer I** (real, ~$78–125k, RESTful APIs/microservices + BI), Reynolds Consumer Products **AI Solutions Analyst** (real, ~$86–121k, direct iCIMS link), Boston Scientific **Forward Deployment AI Engineer** (real, supply-chain embedded, TS/Node/React + pipelines/ontology).
  - **KILLED (verified NOT entry-level):** **Commure Forward Deployed Engineer = 4–6+ yrs / $120–180k → mid/senior, EXCLUDED**; **Retell AI Forward Deployed Engineer = all variants "Senior", EXCLUDED** (a separate Retell New-Grad SWE does exist — see community).
  - **Recency-killed:** **Providence Data Engineer I IS-Remote** — jobright dated Aug 31 but Providence's own careers site shows the original post **~July 25 2026** (before the Aug 2 window start) → moved to **Recency-unverified**.
- **HN "Ask HN: Who is hiring? (September 2026)" IS LIVE** (item `49522897`, posted ~Sep 1) **BUT COULD NOT BE MINED THIS RUN** — `ycombinator.com` **and** `hnhiring.com` both egress-blocked (403), and the thread is too fresh to be in WebSearch's snippet index (search returned "no such item"). **Stated coverage gap** — the next daily run (a few days out) should retry once the snippet index catches up. (Last month's Aug thread `49156683` was mined 08-31; nothing new to add.)
- **STRUCTURAL EGRESS BLOCK PERSISTS (re-confirmed live via proxy status this run):** proxy returns **403/000** for jobright.ai, jobs.ashbyhq.com, ycombinator.com, hnhiring.com, greenhouse.io, and (by prior record) workday/lever/icims/workable. **Could not read a single JD body directly.** ⇒ **Every visa bucket is INFERRED from company type + role; every seniority marker (except where a WebSearch snippet added color, noted inline) comes from the title string only.** Candidate MUST open each link manually to confirm sponsorship / YoE / clearance.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In: NOT crawlable** — reachable only as WebSearch snippets, never full pages/threads.
- **Recency:** every tracker lead below carries an Aug 2–Sep 1 calendar date → all inside window (except Providence, moved to Recency-unverified). YC community leads have NO verifiable post date (YC egress-blocked) → confined to the community section.

### Tier 1 — Hot & strong fit (net-new)
_Entry/early marker + on-target AI/ML title + commercial (non-defense, non-FAANG) + in-window + real link. Both JD-verified via WebSearch. Visa still INFERRED._

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Commonfund | Asset manager for endowments/foundations/nonprofits; mid-size (Norwalk CT HQ) | **AI/ML Development Analyst (Immediate Hire, 2026 Grads)** (Hybrid, East Norwalk CT) | https://jobright.ai/jobs/info/6a93b4109864261ccd2a3240 (careers: commonfund.org/careers) | Aug 31 (jobright cal) | Silent, mid-size — likely OK, **verify** | **Bullseye entry AI/ML build role:** WebSearch-confirmed "immediate hire, **2026 grads**" + **Agentic AI systems / Python / SQL / web-app development** (~$72–108k) — maps directly onto candidate's LangGraph/RAG/FastAPI/Python work; gap: finance-domain, mid-size firm's sponsorship posture unread. **No direct ATS link exposed — jobright ID + careers page only.** | jobright ENG + WebSearch (verified) |
| Unity Technologies | Real-time 3D / game-engine + AI/ML platform; large public (non-FAANG) | **Machine Learning Engineer, New Grad (Entry-Level)** (Bellevue WA) | https://unity.com/careers/positions/7906593 (also jobright.ai/jobs/info/6a9047f48ffa38557e6cbe65) | Aug 27 (jobright cal; Unity careers live) | Silent, larger co — **verify** | **"Machine Learning Engineer, New Grad"** on the target list at a well-known non-FAANG tech co (~$112.7–169.1k); Unity Vector offline-ML platform — data pipelines / distributed training / feature generation → strong Python/ML-infra fit. **CAUTION: the "Offline Infrastructure" variant is New-Grad-*PhD*; target the plain "Entry-Level / New Grad" (non-PhD) req** (candidate is MS). A "User Understanding" variant exists in Mountain View CA too. Gap: large-co sponsorship policy, WA relocation | jobright ENG + WebSearch (Unity careers direct) |

### Tier 2 — Worth a look (net-new)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| American Express | Payments / financial services; very large public (non-FAANG) | **Data Engineer I – Global Servicing Technology** (Hybrid, Phoenix AZ) | https://jobright.ai/jobs/info/6a95f134f28891320e85f2fe | Sep 01 (jobright cal) | Silent, larger co — **verify** | **Explicit "I" entry** DE at a major fintech; WebSearch-confirmed real (~$78–125k) — RESTful APIs / microservices / clean-code + "eager to learn modern **BI** technologies" → clean DE/BI fit; gap: no applied-AI angle, large financial-co immigration policy → confirm sponsorship | jobright ENG + WebSearch (verified) |
| Reynolds Consumer Products | Consumer packaged goods (Reynolds Wrap / Hefty); large public (non-FAANG) | **AI Solutions Analyst** (Lake Forest IL) | https://careers-reynoldsconsumerproducts.icims.com/jobs/3729/ai-solutions-analyst/job | Aug 31 (jobright cal; iCIMS live) | Silent, larger co — **verify** | **"AI Solutions"** target-adjacent title; WebSearch-confirmed real (~$86–121k) with a **clean direct iCIMS link**; partner cross-functional teams to identify/define/deliver AI tech solutions; gap: reads business-analyst/requirements-flavored (not core ML eng) + no entry marker → seniority unverified | jobright ENG + WebSearch (iCIMS direct) |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted (basis) | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Boston Scientific | Medical devices; very large public | **Forward Deployment AI Engineer** (Arden Hills MN) | https://jobright.ai/jobs/info/6a90b0168ffa38557e6ce6e6 (careers: jobs.bostonscientific.com) | Aug 27 (jobright cal) | Silent, larger co — **verify** | **FDE/AI-Engineer** target title, WebSearch-confirmed real (embedded AI for supply-chain; TS/Node/React + pipelines/ontology — Palantir-Foundry-style) BUT "embedded expert" → likely mid; **no entry marker → seniority unverified**; medtech domain | jobright ENG + WebSearch |
| MetLife | Life & benefits insurer; very large public | **Data Engineer** (Cary NC) | https://jobright.ai/jobs/info/6a865d7fcc81eb647e9f2a49 | Aug 29 (jobright cal) | Silent, larger co — **verify** | DE fit BUT **no entry marker → seniority unverified**; large-insurer sponsorship policy | jobright ENG |
| Keysight Technologies | Electronic test & measurement; large public | **Machine Learning Engineer** (Santa Rosa CA) | https://jobright.ai/jobs/info/6a95ee6cf28891320e85f1a4 | Aug 31 (jobright cal) | Silent, larger co — **verify** (electronics may carry export-control) | MLE target BUT **no entry marker → seniority unverified** + possible export-control gate; CA on-site | jobright ENG |
| Consumer Cellular | MVNO / wireless carrier; mid-large private | **AI Engineer** (Scottsdale AZ) | https://jobright.ai/jobs/info/6a95ff76f28891320e85f8db | Aug 31 (jobright cal) | Silent, larger co — **verify** | AI Engineer target BUT **no entry marker → seniority unverified**; AZ on-site | jobright ENG |
| fairlife, LLC | Dairy / CPG (Coca-Cola-owned); large | **AI Automation Engineer** (Chicago IL) | https://jobright.ai/jobs/info/6a95f0d0c8763a3a87ffd575 | Aug 31 (jobright cal) | Silent, larger co — **verify** | **AI-automation** adjacency BUT no entry marker → seniority unverified + RPA/automation (not core ML) skew | jobright ENG |
| ETAP Software | Electrical-power-systems modeling software; mid-size | **Power Systems AI/ML Engineer** (Irvine CA) | https://jobright.ai/jobs/info/6a2376c3dedf78312c7ac4d7 | Aug 30 (jobright cal) | Silent, mid-size — likely OK, **verify** | AI/ML Engineer title BUT niche **power-systems** domain (EE-heavy, not LLM/RAG) + no entry marker → seniority unverified; CA on-site | jobright ENG |
| Resonetics | Laser micro-manufacturing for medical devices; mid-large | **Spring AI Automation Engineering Co-Op** (Dayton OH) | https://jobright.ai/jobs/info/6a95f0d0c8763a3a87ffd575 → see careers.resonetics.com | Aug 31 (jobright cal) | Silent, larger co — **verify** | **Co-op/internship** + AI-automation BUT automation/manufacturing-ops flavor (not applied-ML product); OH on-site; (jobright ID overlaps fairlife scrape — verify on Resonetics careers) | jobright ENG |
| Clera | Early-stage AI startup | **Founding AI Engineer** (San Francisco CA) | https://jobright.ai/jobs/info/6a7bbe4b77e6b569c61c24f5 | Aug 29 (jobright cal) | Silent, startup — likely OK | **AI Engineer** at an LLM-native startup BUT **"Founding" → high-ownership/likely-senior**; SF on-site; seniority unverified | jobright ENG |
| Mizuho | Global bank; very large public | **Data Engineer** (Metropark / Iselin NJ) | https://jobright.ai/jobs/info/6a7375dc32ebbc14ffb4f177 | Aug 27 (jobright cal) | Silent, larger co — **verify** | DE fit BUT **no entry marker → seniority unverified**; large-bank sponsorship policy | jobright ENG |
| Tactile Medical | Medical devices (at-home therapy); mid-size public | **Data Analyst** (New Brighton MN) | https://jobright.ai/jobs/info/6a5a60f4c8e3a473cb8ab71c | Aug 30 (jobright cal) | Silent, mid-size — likely OK, **verify** | DA fit BUT **no entry marker → seniority unverified**; medtech-reporting skew; MN | jobright DATA |
| CNH | Ag & construction equipment (CNH Industrial); very large public | **Purchasing Data Analyst** (Oak Brook IL) | https://jobright.ai/jobs/info/6a967852455eaf6a08c179ab | Sep 01 (jobright cal) | Silent, larger co — **verify** | DA BUT **procurement/purchasing** niche + no entry marker → seniority unverified; IL | jobright DATA |
| JBS USA | Meat/food processing; very large | **Business Intelligence Analyst** (Greeley CO) | https://jobright.ai/jobs/info/6a722a34e2b7476e7b2119f6 | Aug 26 (jobright cal) | Silent, larger co — **verify** | **BI Analyst** target BUT no entry marker → seniority unverified; food-processing reporting domain; CO | jobright DATA |
| WebFX | Digital-marketing agency; mid-size | **Jr. Business Data Analyst** (Harrisburg PA) | https://jobright.ai/jobs/info/68974d2373b3a600fe8967eb | Aug 31 (jobright cal) | Silent, mid-size — likely OK | Explicit **Jr.** entry marker BUT marketing-agency BA/reporting flavor (not applied-AI/eng); PA | jobright DATA |

### Recency-unverified (falls or likely-falls outside the 30-day window)

| Company | Role | Direct link | Post-date evidence | Note |
|---|---|---|---|---|
| Providence | **Data Engineer I IS – Remote** (Seattle/Renton/Portland/multi-state remote) | https://providence.jobs/seattle-wa/data-engineer-i-is-remote/8A99ED2667724AF0A301BD08822B04B7/job/ | jobright cal = Aug 31, BUT Providence careers (req 449314) = **~Jul 25 2026** | Attractive on paper (**explicit "I" entry + fully remote** healthcare-system DE) but best evidence puts the original post **~1 week before the Aug 2 window start** → held out of the main tiers per the recency rule. Worth a manual look regardless; large health system → verify sponsorship |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_Net-new vs prior log only. Prior YC FDE names (Variance/Aravolta/Luminai/Synthio/HappyRobot/JustAI/Zymbly/FurtherAI/Crustdata/Artifact/Dayjob/Truss/Speedy Labs/loopfour/JustPaid/gaiia/screenpipe) re-checked and NOT re-listed. Visa: silent small startup → OPT generally OK for the 3-yr window; tiny startups often can't sponsor H-1B after → verify._
- **AssemblyAI** — Forward Deployed Engineer (fully remote; competitive equity + 100% employer-paid benefits per snippet). https://www.ycombinator.com/companies/assemblyai/jobs/m0Ng8am-forward-deployed-engineer — speech-to-text / audio-AI API co; FDE target; **remote**; seniority unverified. **Best net-new YC find this run.**
- **Retell AI** — **Software Engineer, New Grad** (AI agents / production AI workflows & automations; SF / Redwood City, **on-site**, ~0% remote). Aggregator: https://www.theladders.com/job/software-engineer-new-grad-retell-ai-san-francisco-ca_88152185 (company: https://www.ycombinator.com/companies/retell-ai) — YC voice-AI co; **explicit New Grad** + AI-agent build work overlaps candidate's LLM/agent work. NOTE: Retell's *Forward Deployed Engineer* reqs are all **Senior** (excluded); this **New-Grad SWE** is the entry door. SF on-site is the main gap. Seniority/visa on the exact req unverified.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Verified NOT entry-level (WebSearch JD check):** **Commure — Forward Deployed Engineer (Mountain View CA) = 4–6+ yrs / $120–180k → mid/senior. Dropped despite matching title.** **Retell AI — Forward Deployed Engineer (all variants "Senior"). Dropped.**
- **PhD-gated:** SentiLink (Applied Scientist, **PhD** New Grad — candidate is MS), Unity "Offline Infrastructure" MLE **PhD** variant (the non-PhD Entry-Level variant is kept in Tier 1).
- **Defense / clearance / federal / ITAR:** Mission Technologies/HII (Software ML Engineer 1 — Newport News VA), Lockheed Martin (A/AI Research Engineer Asc — Orlando FL), Anduril Industries (Agentic AI Engineer, Automation — Costa Mesa CA), SpaceX (Applied AI Starlink — Redmond WA; AI Engineer Special Programs **TS clearance** — Palo Alto CA), Booz Allen Hamilton (Data Engineer ×2 — San Diego/Arlington; University-Data Engineer ×2 — Huntsville/Atlanta; Agentic AI Engineer — Annapolis Jct; AI Engineer Junior — San Antonio; University-Applied AI SW Developer — McLean; University-BI Analyst — Atlanta; Data Analyst Junior — DC), Avalore.ai (Data Engineer ×2 / Data Analyst ×2 / BI Analyst — Arlington VA, intel-adjacent), GRVTY (Data Engineer — Chantilly VA), Nyla Technology Solutions (Data Engineer — Arlington VA), AMERICAN SYSTEMS (Data Engineer Junior — Quantico VA), BAE Systems (AI/ML Solutions Engineer — Rockville MD), Military Spouse Jobs (Cleared ETL Data Engineer **TS/SCI w/ poly** — Chantilly VA), EY Government & Public Sector (GenAI Developer — McLean VA), Jacobs (AI Developer ×6 — Reston/San Diego/Denver/Gainesville/St Paul/MO), MetroStar (Associate Data Engineer — federal), Amivero (Data Analyst — federal), Blu Omega (Junior Data Analyst — Ashburn VA, federal), The Aerospace Corporation (Real-time Launch Ops SW & DE — El Segundo CA), Analytical Mechanics Associates (AI/ML Research Associate — NASA-adjacent, CA), True Anomaly (Data Engineer I — space/defense, Denver CO), The Henry M. Jackson Foundation (Data Analyst I — military medicine, Bethesda MD).
- **Non-US (F-1 OPT is US-only):** Accenture New Zealand (AI/ML Computational Science Specialist — Auckland).
- **Consulting bench / staffing:** Tata Consultancy Services (AI Engineer ×2 — Minnetonka/Minneapolis MN), Infosys (Python AWS AI Engineer — Hartford CT), UST (MLOps Engineer — US), Capgemini (Junior Data Engineer ETL ×2 — Bridgewater NJ/Smithfield RI), Cognizant (Mapping Data Analyst — Bothell WA), ICF (Data Analyst / Embedded UAT Tester — US).
- **Effective-duplicate vs prior log (same company+role already logged/excluded, dropped this run):** OneStream Software (AI Engineer — Birmingham MI + Associate AI Engineer ×2 — Chicago/Ft Lauderdale), Ahold Delhaize USA / Food Lion (Spring AI/ML Engineer Co-op — Quincy MA, logged 08-31), UnitedHealth Group (Associate AI/ML Engineer — logged 08-31), New York Life (Associate Full-Stack AI Engineer — logged 08-31), Thumbtack (SWE AI/ML Infrastructure — logged 08-31), CoreWeave (SWE Inference AI/ML — logged 08-31), Target (Data Engineer Finance AI Solutions — logged 08-31), The D. E. Shaw Group (AI Engineer Human Capital — logged 08-31), University of Central Florida (AI Automation Designer I — logged 08-31), Fieldguide (AI Engineer — logged 08-31), Aircall (FDE AI Solutions — logged 08-31), Nextpower (FDE AI — logged 08-31), Novobi (AI Solutions Consultant — logged 08-31), Tax Relief Advocates (Junior AI Data Engineer — logged 08-31), Crew (Data/Analytics Engineer — logged 08-31), Upstart (Applied Scientist — de-duped prior), XPO (ML Engineer + Applied AI Scientist — logged 08-25/08-31), Morgan Stanley (Junior Data Analyst — Dallas TX, logged 08-31), Aflac (Data Analyst — logged 08-31), Legend Biotech (Associate CMC Process Data Analyst — logged 08-31), GRAIL / BioSpace (Data Engineer 1 Operational Technology — logged 08-31), Stanford University (Research Data Analyst — logged 08-31), iHeartMedia (Digital Data Analyst — prior-logged), Qualcomm (Edge AI / Gen AI SWE — logged 08-31), iTradeNetwork (AI/ML Software Engineer — logged 08-31), Ecommerce Guide (MLE Graduate — ByteDance repost, logged 08-31).
- **Govt / academic (citizenship/residency risk):** Commonwealth of Massachusetts / Mass Executive Office of Technology (IT Data Analyst I — Boston), North Carolina Dept of Agriculture (Data Analyst Co-Op — govt), Indiana University Bloomington (Data Analyst, Admissions Ops — academic).
- **Niche / non-fit:** Cosm (Data Engineer — immersive-venue, El Segundo, no entry marker), Axos Bank (JBATA Data Engineer — San Diego, unclear title), Scale AI (ML Research Engineer, Agents — SF, research + no entry marker + gov-adjacent), BerryDunn (Claims Data Analyst — accounting/consulting), Blueberry Hill LitCon (Data Analyst — legal-consulting, legitimacy unclear), AAA-The Auto Club Group (BI Support Analyst — support skew), Verdantas (Data Analyst — environmental consulting), DaVita (Data Analyst Clinical — remote), Lockton (Pharmacy Data Analyst), Pace Analytical (Chromatography Data Analyst), Children's Hospital of Philadelphia (Data Analyst I — clinical), A.P. Moller-Maersk / Performance Team (Data Analyst — logistics ops ×3).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal net-new titles this run:** "**AI/ML Development Analyst**" (Commonfund — the "development analyst" framing of an applied-AI build role; grep "Development Analyst" alongside AI/ML — it hides an eng role behind an analyst title), "**Machine Learning Engineer, New Grad**" (Unity — clean New-Grad MLE; watch the **PhD vs non-PhD** variant split), "**AI Solutions Analyst**" (Reynolds — the analyst side of the AI-Solutions-Engineer family, real direct iCIMS link), "**Forward Deployment AI Engineer**" (Boston Scientific — note "**Deployment**" not "Deployed"; grep BOTH spellings going forward).
- **Entry-rung qualifiers that keep paying off** (grep prefixes, not free-text "entry-level"): New Grad / Associate / Junior / Jr. / Co-op / I / 1 / "2026 Grads". This run: Commonfund ("2026 Grads"), Unity (New Grad), Amex (DE **I**), WebFX (**Jr.**), Providence (DE **I**, recency-out), Retell (New Grad SWE).
- **TX in-state hits this run:** **NONE net-new.** (Morgan Stanley Junior DA — Dallas + UST Associate DE — Frisco already logged 08-31; no new Texas entry role surfaced in the Aug 2–Sep 1 depth.)
- **YC FDE cluster is now ~90%+ already-logged** — only AssemblyAI (FDE, remote) + Retell (New-Grad SWE) were net-new; the `site:ycombinator.com "forward deployed engineer"` query is deep into diminishing returns. Pair with "Applied AI Engineer" + "New Grad Software Engineer" YC variants next.

### TODO / notes for next (daily) run
- **SPINE CONFIRMED (seventh consecutive backfill):** `raw.githubusercontent.com/jobright-ai/2026-{Engineering,Data-Analysis,Business-Analyst}-New-Grad/master/README.md` remain the **primary (only) net-new source**. Only `raw.githubusercontent.com` + `WebSearch` reachable; **proxy 403s every ATS/JD host + hnhiring.com** — re-confirmed live this run.
- **MINE HN "Who is hiring? (September 2026)" (item `49522897`)** on the next run — it went live ~Sep 1 but was un-mineable this run (YC + hnhiring egress-blocked; too fresh for WebSearch snippet index). Retry via `WebSearch "who is hiring September 2026 <keyword>"` once the index catches up (usually a few days).
- **Top verified leads to action this run:** **Commonfund AI/ML Development Analyst** (2026-grad + Agentic AI — cleanest bullseye; no direct ATS link, use commonfund.org/careers) and **Unity ML Engineer New Grad** (real direct Unity link; pick the **non-PhD** Entry-Level variant). In fintech: **Amex Data Engineer I — Phoenix** (verified real, entry). **Reynolds AI Solutions Analyst** has the cleanest direct iCIMS link.
- **KILLS to remember:** Commure FDE (4–6+ yrs, mid/senior) and Retell FDE (Senior) — both look on-title but are NOT entry; don't re-surface. Providence DE I is real + remote but ~Jul 25 (out of window) — re-check if it reposts inside a future window.
- **speedyapply AI/SWE trackers still deprioritized** (2027-cycle FAANG-heavy, ~0 net-new non-FAANG for 6 runs) — stated partial-coverage gap; a future run may re-pull once.
- **CADENCE:** seventh 30-day backfill in ~7 days → ~29-day overlap; net-new was small (~2 Tier-1 + 2 Tier-2 + ~12 Tier-3 + 2 YC), because jobright depth only advanced Aug 31 → Sep 1 and the rest of the window was already captured. Keep the daily pass short — dedup drops nearly everything.

---

## Run: 2026-09-08 17:15 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Aug 9 – Sep 8 2026)**. Eighth 30-day backfill; overlaps the 2026-09-01 backfill by ~29 days, so net-new is essentially the **Sep 1 → Sep 8** depth that opened since the last run. Every lead below cross-checked against the **FULL** prior log (**672 URLs / 318 jobright-IDs**) by exact apply-link + jobright-ID + company+role; exact/effective repeats dropped and listed at the bottom.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `raw.githubusercontent.com/jobright-ai/2026-Engineering-New-Grad/master/README.md` (**7,510 on-target-scan rows**), `.../2026-Data-Analysis-New-Grad/...` (**~400 rows**), `.../2026-Business-Analyst-New-Grad/...` (**~110 rows**). All rows carry calendar post-dates; parsed, filtered to **Aug 9–Sep 8**, on-target titles, non-senior (dropped Senior/Sr/Staff/Lead/Principal/Mgr/Dir/II+/III/IV/Architect/Expert), non-FAANG (incl. Alphabet/X-Moonshot, ByteDance, Amazon-subsidiaries like Zappos), US/remote only, deduped against the full prior log. **jobright masters were again the primary (only) net-new tracker source.** 141 rows survived the machine filter; after manual noise-stripping (gig "AI Training", defense/federal, consulting bench, 2027-campus far-dated, academic, legitimacy-risk spam) the real leads are below.
- **`speedyapply/2026-AI-College-Jobs` + `2026-SWE-College-Jobs` NOT re-pulled** — seven prior consecutive backfills confirmed 2027-cycle FAANG-heavy, ~0 net-new non-FAANG. **Stated partial-coverage gap** (deprioritized to spend budget on WebSearch verification).
- **WebSearch (works) — used to VERIFY / KILL the top leads (the only JD-text window this run):**
  - **VERIFIED real & genuinely ENTRY:** **Cleary Gottlieb — Junior Generative AI Engineer** (NYC; JD = "up to 2 yrs SWE/solutions eng, strong internship/project experience OK" → real entry door; **direct iCIMS link captured**); **Cisco — Software Engineer, Data/AI/Intelligent Systems I (Full-Time, US)** (real entry "I" new-grad full-time; **direct careers link captured**); **Mayo Clinic — Associate AI/ML Engineer** (real; AI Program base variant ~$60k).
  - **KILLED (verified NOT entry-level):** **Oscar Health — "Analytics Engineer I" (NYC/LA) = 2+ yrs Analytics Eng + 1+ yr dbt/Airflow required → NOT entry despite the "I". Dropped despite a perfect dbt/Airflow stack match.**
  - **Blackstone AI Engineer/Analyst** = BXDS campus analyst track ("genAI-app experience preferred, no finance experience required") → entry-friendly but highly selective; kept Tier 2.
- **HN "Ask HN: Who is hiring? (September 2026)" (item `49522897`) IS LIVE and now partially in WebSearch's snippet index**, BUT **`hnhiring.com` remains egress-blocked** (403 via both `curl` and `WebFetch`, re-confirmed live this run) so I could only mine it through WebSearch snippets, not the full thread. **What surfaced this month skews Senior/Staff/Principal/Founding** (Akkio FDE = Senior; Seeq = Staff/Principal; Republic Services = Staff; Duets Network = Founding) — **thin on clean entry-level roles this month**; the one unspecified-level fit was Steg.AI (MLE, Irvine CA). **Stated coverage gap: the HN thread was NOT fully crawled.**
- **STRUCTURAL EGRESS BLOCK PERSISTS (re-confirmed live this run):** `curl`/`WebFetch` return **HTTP 000 / EGRESS_BLOCKED** for jobright.ai, jobs.ashbyhq.com, ycombinator.com, hnhiring.com, greenhouse.io, and (by prior record) workday/lever/icims/workable. ⇒ **Could not read a single JD body directly.** Every visa bucket is **INFERRED from company type + role**; every seniority marker (except where a WebSearch snippet added color, noted inline) comes from the **title string only**. Candidate MUST open each link manually to confirm sponsorship / YoE / clearance.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In: NOT crawlable** — reachable only as WebSearch snippets, never full pages/threads. No active community board was newly crawlable this run beyond the HN snippet window + YC search.
- **Recency:** every tracker lead below carries an Aug 9–Sep 8 calendar date → all inside window. All net-new fell in **Sep 1–8** (the Aug 9–31 depth was already captured by the 08-31 / 09-01 backfills and deduped out). YC community leads have NO verifiable post date (YC egress-blocked) → confined to the community section, recency-unverified.

### Tier 1 — Hot & strong fit (net-new; top 3 JD-verified via WebSearch, visa still INFERRED)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Cleary Gottlieb Steen & Hamilton LLP | Global law firm building in-house GenAI tooling; large | **Junior Generative AI Engineer** (NYC; jobright tagged "Remote" — verify) | https://careers-clearygottlieb.icims.com/jobs/1843/junior-generative-ai-engineer/job (also jobright.ai/jobs/info/6a9b3c1b2cdc5958f53eb94f) | Sep 04 (jobright cal; iCIMS live) | Silent, larger co — **verify** | **Bullseye entry GenAI role:** WebSearch-confirmed real + **"up to 2 yrs, strong internship/project experience OK"** = a genuine new-grad door; build LLM/GenAI apps in-house → maps onto candidate's RAG/LangGraph/FastAPI work. **Cleanest direct ATS link this run.** Gap: large firm sponsorship posture unread; confirm NYC-vs-remote | jobright ENG + WebSearch (iCIMS direct) |
| Cisco | Networking / enterprise infra & software; very large public (non-FAANG) | **Software Engineer, Data/AI/Intelligent Systems I (Full-Time – United States)** (San Jose CA) | https://careers.cisco.com/global/en/job/CISCISGLOBAL2000073EXTERNALENGLOBAL/Software-Engineer-Data-AI-Intelligent-Systems-I-Full-Time-United-States (jobright tagged "Data Engineer I"; also jobright.ai/jobs/info/6a9aefac90a313642c656c89) | Sep 07 (jobright cal; Cisco careers live) | Silent, larger co — **verify** (Cisco does sponsor new grads) | **Explicit "I" entry full-time new-grad** at a major non-FAANG tech co; Data/AI/Intelligent-Systems scope → Python/data-pipeline/ML fit; **real direct careers link**. Gap: no applied-LLM angle stated; CA relocation | jobright ENG + WebSearch (Cisco careers direct) |
| Mayo Clinic | Nonprofit academic health system; very large | **Associate AI/ML Engineer – Post Deployment Governance** (Rochester MN, Hybrid) | https://jobright.ai/jobs/info/6aa027e4a2266b538d22e6ff (careers: jobs.mayoclinic.org; Dice mirror exists) | Sep 08 (jobright cal) | Silent, larger co — **verify** | **"Associate AI/ML Engineer"** on the target list; WebSearch-confirmed Mayo runs a real Associate AI/ML Engineer AI Program (~$60k base variant); "Post-Deployment Governance" = MLOps/model-monitoring flavor → strong MLOps/production-ML fit. Gaps: healthcare domain, large-system sponsorship policy, MN relocation. (jobright lists 3 near-identical IDs — 6aa027e4 / 6aa0257d / 6aa02579 — same req) | jobright ENG + WebSearch |

### Tier 2 — Worth a look (net-new)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| American Express | Payments / financial services; very large public (non-FAANG) | **Campus Graduate Masters Full-Time — AI Engineer I, Enterprise Technology Services (2027 start)** (Sunrise FL / NYC / Phoenix, Hybrid) | https://jobright.ai/jobs/info/6a976550455eaf6a08c1c6d2 (Masters/Sunrise; other IDs: 6a97654e NYC, 6a970f04 Phoenix) | Sep 01 (jobright cal) | Silent, larger co — **verify** (Amex commonly sponsors) | **"AI Engineer I"** entry + explicit **Masters campus FTE** track (candidate is MS) at a major fintech; Amex is historically OPT/sponsorship-friendly. Gap: **2027 start date** (far out — confirm timing fits a May-2026 grad / July-2026 OPT start) | jobright ENG |
| Blackstone | Alternative-asset manager (PE/credit/RE); very large | **AI Engineer, Analyst – Data Analytics & AI** (NYC, On Site) | https://jobright.ai/jobs/info/6a99cfba13883870605908d9 | Sep 01 (jobright cal) | Silent, larger co — **verify** | **Analyst-level AI Engineer** in BXDS; WebSearch: "genAI-app experience preferred, **no finance experience required**" → entry-friendly. Bullseye stack (AI/genAI apps). Gaps: extremely selective, on-site NYC, large-firm sponsorship policy | jobright ENG + WebSearch |
| Mayo Clinic | Nonprofit academic health system; very large | **Associate Data Science Analyst – Artificial Intelligence & Informatics** (Jacksonville FL, Hybrid) | https://jobright.ai/jobs/info/6a9b1216d5ff1f3f1c39d83e | Sep 04 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** + AI/Informatics DS-analyst; SQL/Python/BI + applied-AI blend fits the dual skew. Gaps: analyst (not core eng), healthcare domain, FL | jobright DATA |
| Audax Group | Middle-market PE / private-debt firm; mid-large | **AI Engineer Co-Op** (also **Data Engineer Co-Op**) (Boston MA, Hybrid) | https://jobright.ai/jobs/info/6a8c1988d34f700f87fcf0b1 (DE Co-Op: 6a8c198be8b6601d1290d3bc) | Sep 07 (jobright cal) | Silent, larger co — **verify** | **Internship/co-op** on the target list (both AI-Eng and DE variants); clean applied fit at a finance firm. Gaps: co-op (not FTE), MA relocation | jobright ENG |
| The Mutual Group | Insurance services / carrier support; mid-large | **Associate Data Engineer** (Iowa / Remote) | https://jobright.ai/jobs/info/6a9b076e2cdc5958f53ea817 | Sep 04 (jobright cal) | Silent, larger co — likely OK, **verify** | Explicit **Associate** + **Remote** DE; dbt/SQL/pipeline fit. Gap: no applied-AI angle; insurance-ops domain | jobright ENG |
| Torc Robotics | Autonomous-trucking software (Daimler Truck); large | **Software Engineer I, Data Engineering** (Ann Arbor MI / Remote) | https://jobright.ai/jobs/info/6a99c95213883870605905c9 | Sep 03 (jobright cal) | Silent, larger co — **verify** | Explicit **"I"** entry + **Remote** + Data-Engineering scope; Python/pipeline fit; AV domain is a plus for applied-systems story. Gap: no LLM angle | jobright ENG |
| Greystar | Global real-estate investment/management; very large | **Junior Data Engineer** (Michigan – Remote; also on-site Charleston/Arlington/Charlotte) | https://jobright.ai/jobs/info/6a9ecb20dacf777321a9349c | Sep 02 (jobright cal) | Silent, larger co — **verify** | Explicit **Junior** + a **Remote** variant; SQL/DE fit. Gap: no applied-AI angle; real-estate domain | jobright ENG |
| WisdomTree | ETF / asset-management fintech; mid-large public | **AI Solutions Analyst** (NYC; On Site + Hybrid variants) | https://jobright.ai/jobs/info/6a99290bf6de551aa0aae6b5 (also 6a992d1e On Site) | Sep 01–02 (jobright cal) | Silent, larger co — **verify** | **"AI Solutions"** target-adjacent title at an AI-forward asset manager; applied-AI + analytics blend. Gap: reads analyst/requirements-flavored (not core ML); no entry marker → seniority unverified | jobright ENG |
| Aramark | Food & facilities services; very large public | **Jr. Data Engineer** (Rockville MD, On Site) | https://jobright.ai/jobs/info/6a988dc5af954907d65740c8 | Sep 02 (jobright cal) | Silent, larger co — **verify** | Explicit **Jr.** entry DE; SQL/pipeline fit. Gap: no applied-AI angle; MD on-site | jobright ENG |
| Rocket Companies (Quicken Loans) | Fintech / mortgage lending; large public | **MLOps Engineer** (Detroit MI, On Site) | https://jobright.ai/jobs/info/6a9b0a3a2cdc5958f53ea8f5 (Rocket-branded dup: 6a9eb160) | Sep 03 (jobright cal) | Silent, larger co — **verify** | **MLOps Engineer** on the target list; Docker/Airflow/pipeline fit + Rocket runs entry programs. Gap: no explicit entry marker → seniority unverified; MI on-site | jobright ENG |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted (basis) | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| CoreWeave | GPU/AI cloud; large public | **Software Engineer, Inference AI/ML** (Sunnyvale CA, On Site) | https://jobright.ai/jobs/info/6a9fee1036c44a0fd09b8ed1 | Sep 08 (jobright cal) | Silent, larger co — **verify** | AI/ML title BUT inference-infra skew + no entry marker → seniority unverified (prior CoreWeave Bellevue req logged 08-31; this Sunnyvale one net-new) | jobright ENG |
| Aircall | Cloud phone / call-center SaaS; mid-large | **Forward Deployed Engineer (AI Solutions) – NA East** (NYC, Hybrid) | https://jobright.ai/jobs/info/6a7a562967a1ad0bc53d302e | Sep 07 (jobright cal) | Silent, larger co — **verify** | **FDE + AI Solutions** target titles (NA-West variant logged 08-31; this NA-East net-new) BUT customer-facing lean + no entry marker → seniority unverified | jobright ENG |
| Parafin | Embedded-finance / SMB-lending fintech; growth startup | **Data Analytics Engineer** (SF, Hybrid) | https://jobright.ai/jobs/info/6a591ac3686b4755d1e0e609 | Sep 04 (jobright cal) | Silent, growth startup — likely OK | **Analytics Engineer** target at an AI-forward fintech BUT no entry marker → seniority unverified (a separate Parafin "Finance Data Lead" = 4–7 yrs, NOT this role); SF | jobright ENG |
| Baselayer | Business-identity/KYB fintech; early-stage startup | **Data Engineer** (SF, Hybrid) | https://jobright.ai/jobs/info/6a99e39e040e5c3d07599965 | Sep 03 (jobright cal) | Silent, startup — likely OK | DE at an AI-native fintech BUT no entry marker → seniority unverified; SF | jobright ENG |
| Zest AI | AI-driven credit-underwriting; growth-stage | **Data Analysts** (Burbank CA, Hybrid) | https://jobright.ai/jobs/info/6a88e6a425fc4e7ae3db2cce | Sep 04 (jobright cal) | Silent, growth co — likely OK, **verify** | AI-lending domain is a strong pull + DA fit BUT no entry marker → seniority unverified; CA | jobright DATA |
| UJET (ujet.cx) | CX / contact-center SaaS; growth-stage | **AI Data Engineer** (Santa Monica CA, Hybrid) | https://jobright.ai/jobs/info/6a3c53e1882f121f56a34599 | Sep 04 (jobright cal) | Silent, growth co — likely OK | **AI Data Engineer** target title BUT no entry marker → seniority unverified; CA | jobright ENG |
| Cantor Fitzgerald | Financial services / capital markets; large | **Machine Learning Engineer** (NYC, On Site) | https://jobright.ai/jobs/info/6a98255dc8ed473c5c7624d8 | Sep 02 (jobright cal) | Silent, larger co — **verify** | MLE target BUT no entry marker → seniority unverified; finance domain; NYC | jobright ENG |
| Adobe | Creative/marketing software; very large public (non-FAANG) | **Machine Learning Engineer** (San Jose CA, On Site) | https://jobright.ai/jobs/info/6a9a209913883870605928bd | Sep 02 (jobright cal) | Silent, larger co — **verify** | MLE at a major non-FAANG tech co BUT no entry marker → seniority unverified (a co-listed Adobe "Applied Scientist" is likely PhD/senior — excluded); CA | jobright ENG |
| IBM | Enterprise tech/consulting; very large public | **Associate Data Engineer – AI & Analytics (2027)** (Baton Rouge LA / Monroe LA / Lansing MI, Hybrid) | https://jobright.ai/jobs/info/6a9e23692c964816f65ebcab | Sep 06–07 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** + AI/Analytics DE BUT **2027 start** (far-dated) + client-services delivery model | jobright ENG |
| The Nuclear Company | Nuclear-plant developer; growth-stage | **AI Engineer 1 – Compliance, Quality & Testing** (Washington DC, On Site) | https://jobright.ai/jobs/info/6a42cfc6a5e15b106837a3d6 | Sep 03 (jobright cal) | Silent — **verify** (nuclear may gate on citizenship) | Explicit **"1"** entry + AI Engineer BUT compliance/QA-testing flavor + nuclear domain may carry US-person/clearance gates; DC on-site | jobright ENG |
| DHL Supply Chain | Logistics / supply-chain; very large | **Business Data Analyst I** (**Northlake TX** – DFW, On Site) | https://jobright.ai/jobs/info/6a6da29066158d7ef887e55c | Sep 03 (jobright cal) | Silent, larger co — **verify** | **IN-STATE (Northlake TX, ~30 min from Richardson)** + explicit **"I"** entry BUT logistics-reporting BA (not applied-AI) | jobright DATA |
| Lance | AI-native fintech (bookkeeping/finance automation); startup | **Forward Deployment Engineer** (SF, On Site) | https://jobright.ai/jobs/info/6a985f0dc8ed473c5c763b17 | Sep 02 (jobright cal) | Silent, startup — likely OK | **FDE** target at an AI-native fintech BUT no entry marker → seniority unverified; SF on-site | jobright ENG |
| Raydar | Early-stage AI startup | **AI Product Engineer / Forward Deployed Engineer** (Remote, US) | https://jobright.ai/jobs/info/6a97a7f11e082875c173e3c1 | Sep 01 (jobright cal) | Silent, startup — likely OK | **AI Product / FDE** target + **Remote** BUT no entry marker → seniority unverified; tiny startup (H-1B-later risk) | jobright ENG |
| Innodata | AI data-engineering / annotation services; mid-large public | **Generative AI Associate – Flexible Hours** (Louisiana / Remote) | https://jobright.ai/jobs/info/6a522b918ef95364ead8d274 | Sep 05 (jobright cal) | Silent — likely OK, **verify** | **Associate** + GenAI + **Remote** BUT "flexible-hours" framing reads gig/contract-ish (annotation-adjacent, not core product eng) → verify legitimacy/level | jobright ENG |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_Net-new vs prior log only. Prior YC FDE names (Variance/Aravolta/Luminai/Synthio/HappyRobot/JustAI/Zymbly/FurtherAI/Crustdata/Artifact/Dayjob/Truss/Speedy Labs/loopfour/JustPaid/gaiia/screenpipe/AssemblyAI/Fieldguide) re-checked and NOT re-listed. Visa: silent small startup → OPT generally OK for the 3-yr window; tiny startups often can't sponsor H-1B after → verify._
- **Prox** — Founding Forward Deployed Engineer. https://www.ycombinator.com/companies/prox/jobs/nFsTemY-founding-forward-deployed-engineer — deploys AI agents for logistics cos; **JD explicitly welcomes "recent grad or early in your career"** (best entry signal of the YC cluster this run) BUT requires **US travel on short notice + in-person SF**; seniority-of-title ("Founding") vs recent-grad framing → verify. **Best net-new YC find this run.**
- **Rebolt** — Founding Forward Deployed Engineer. https://www.ycombinator.com/companies/rebolt/jobs/G4aLyQv-founding-forward-deployed-engineer — remote options; "Founding" → high-ownership/likely-senior; seniority unverified.
- **Paragon (deployparagon)** — Founding Engineer. https://www.ycombinator.com/companies/deployparagon/jobs/MqAO0SV-founding-engineer — "Founding" → likely-senior; seniority unverified.

### Community / informal leads — HN "Who is hiring? (September 2026)" (item `49522897`; **snippet-only, thread NOT fully crawled — hnhiring.com egress-blocked**)
- **Steg.AI** — Machine Learning Engineer (Irvine CA). AI watermarking / steganography / media-provenance. Level unspecified in snippet → seniority unverified; the only entry-plausible HN fit this month. No stable direct link captured (company careers page egress-blocked) → flagged for manual follow-up.
- **HONESTY NOTE:** the rest of the Sep-2026 HN roles that surfaced were **Senior/Staff/Principal/Founding** (Akkio FDE = Senior; Seeq = Staff/Principal; Republic Services = Staff Agentic-AI; Duets Network = Founding) or **non-US** (Attendi — Amsterdam) → **excluded**. The full HN thread was **not** crawlable this run.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Verified NOT entry-level (WebSearch JD check):** **Oscar Health — "Analytics Engineer I" (NYC/LA) = 2+ yrs Analytics Eng + 1+ yr dbt/Airflow. Dropped despite perfect stack match.**
- **False-positive title match:** **Deloitte — "Tax Consultant – LLM" (Summer 2027) ×2** — "LLM" here = **Master of Laws**, NOT large-language-model. Excluded.
- **FAANG-tier / subsidiaries (referral-handled or excluded):** Alphabet / **X, The Moonshot Factory** (Machine Learning Engineer, Tapestry — Mountain View), **Zappos** (Data Engineer I, Zappos Analytics — Amazon subsidiary).
- **Research / PhD-leaning / non-applied:** NVIDIA (Research Scientist Efficient Deep Learning NCG 2026 / Research Scientist Fundamental GenAI NCG 2026 / Applied MLE Circuit Design NCG 2026 — semis + research), Scale AI (ML Research Scientist & ML Research Engineer, Agents – Enterprise GenAI ×2 — research + gov-adjacent), Micron (NCG AI Innovation **Research** Engineer — semis export-control risk), SentiLink (Applied ML Scientist — prior noted PhD-gated), Adobe (Applied Scientist — likely PhD/senior; the plain Adobe MLE kept in Tier 3), HPE (HPC & AI Performance Engineer — infra, no entry marker).
- **Defense / clearance / federal / ITAR:** SpaceX (Operations Engineer Applied AI + Application SW Engineer Applied AI + ML Engineer Surrogate Modeling — Vandenberg/Hawthorne, ITAR ×3), Booz Allen Hamilton (AI Engineer Junior — San Antonio TX), CACI International (AI Prompt Engineer — Ashburn VA), SAIC (AI/ML Engineer — Chantilly VA), Peraton (Cyber Sys Admin AI/ML **TS/SCI w/ poly** — Laurel MD), Accenture Federal Services (AI/ML Engineer — Tampa FL), Credence (Entry-Level AI SW Engineer — McLean VA ×3), Steampunk (Junior Data Analyst — El Paso TX, federal), Constellis (Data Analyst — Philadelphia/Lakewood, security services ×2), Technomics (Cyber Risk Data Engineer/Analyst — Arlington VA), Noblis (Data Analyst Multiple Levels — McLean VA), Lockheed Martin (Operations Data Analyst Associate — Chelmsford MA), Hunter Strategy (Data Analyst — remote, gov-services), The Henry M. Jackson Foundation (Data Analyst I — military medicine, Bethesda MD).
- **Consulting bench / staffing:** Capgemini (Junior AI & Metadata Engineer — Columbia SC; Associate AI-ML/GenAI Engineer – Data Scientist — Houston TX ×3), Cognizant (Quality Engineer AI Automation — Teaneck NJ ×2), Tata Consultancy Services (AI Engineer — Minnetonka MN; Analytics/Data Engineer — NYC), Infosys (Talend & Snowflake Data Engineer — Atlanta ×2), CGI (Junior GenAI Developer — Reston VA ×2), UST (MLOps Engineer — Remote; UST HealthProof Data Engineer — Sunnyvale; CyberProof Data Engineer — Sunnyvale), RSM US (CATT Technical Delivery AI SW Engineer Fall 2027 — Atlanta), RLink Solutions (LLM – AI Quality Analyst — Remote, QA/staffing).
- **Gig / task-based / not-FTE:** Prolific (AI Training – Material Sciences/UX/Finance-Data-Contributor ×several — task-based micro-work), Toloka ("Record Your Daily Routine & Get Paid – AI Training" — gig), MetLife (Estagiário Business Intelligence — Portuguese-language intern, Brazil role mis-tagged SF).
- **Non-US (F-1 OPT is US-only):** Navitas (Junior BI Analyst — UK), Attendi (MLE — Amsterdam, via HN).
- **Legitimacy-risk / repetitive-spam pattern:** **A Helping Hand Renovation LLC** + **A Full Renovation LLC** — "Data Analyst (Remote)" posted **~9 near-identical times** across Sep 4–7 by home-renovation LLCs → treated as low-quality/legitimacy-risk, excluded. Publicis Digital Experience (Data Analyst — Atlanta/Chicago/West Chicago ×4, prior marketing-agency spam pattern).
- **Effective-duplicate vs prior log (same company+role already logged/excluded):** OneStream Software (Associate AI Engineer — Ft Lauderdale, logged 06/09-01), Aflac (Data Analyst — Remote, logged 08-31), CNH (Purchasing Data Analyst — Oak Brook IL, logged 09-01), Clera (Founding AI Engineer — SF, logged 09-01), DaVita Kidney Care (Data Analyst Clinical — Remote, prior-logged), Stanford University (Research Data Analyst 12-mo — logged 09-03 prior), DHL Supply Chain (Data Analyst — Olive Branch MS, prior pattern), Lam Research (Process Engineer AI/Data Science — Fremont ×2, semis/process-eng).
- **Academic / niche / non-fit:** University of Massachusetts (Data Analyst Admin & Finance — Shrewsbury), University of Rochester (Data Analyst I), University of Maryland Baltimore (Anesthesiology Data Science Research faculty), Virginia Commonwealth Univ SoM (Data Analyst – Radiation Oncology), Northeast Kingdom Human Services (IS Data Analyst — VT nonprofit), Tekmerion Capital (Data Analyst — NYC quant/trading-adjacent), Apex Fintech (Data Analyst Tax & Cost Basis — niche), UtiliSave (Forensic Regulatory Data Analyst — niche utility-audit), PACCAR (Aftermarket Purchasing Data Analyst — procurement niche), Petite Plume (Merchandising Data Analyst — retail niche), Forum Mobility (Growth Data Analyst — EV-charging growth-analyst skew), Zefr (Data Engineer — adtech), Abbott (Analytics Engineer — Sylmar, no entry marker), Cisco/CyberProof/UST-HealthProof Sunnyvale DE (bench, see consulting), PRIME Education (Data Engineer — med-ed, Remote), Bobcat Company (Data Science Student Experience Spring 2027 — far-dated intern), Rivian (Early Career Durability Analytics Engineer — reliability-eng, not data/AI).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal net-new titles this run:** "**Junior Generative AI Engineer**" (Cleary Gottlieb — a *law firm* building GenAI in-house; grep "Junior Generative AI Engineer" — hides a real entry LLM-app role outside tech), "**Software Engineer, Data/AI/Intelligent Systems I**" (Cisco — the "Intelligent Systems I" framing of an entry data/AI SWE), "**AI Engineer, Analyst**" (Blackstone — the finance-*analyst* framing of an AI-eng role, entry-friendly campus track), "**Associate AI/ML Engineer – Post Deployment Governance**" (Mayo — MLOps/model-governance flavor of the Associate AI/ML title; grep "Post Deployment" + "Governance" for MLOps-adjacent entry roles).
- **Entry-rung qualifiers that keep paying off** (grep prefixes, not free-text "entry-level"): New Grad / Associate / Junior / Jr. / Co-op / I / 1 / Analyst / "Masters campus FTE". This run: Cleary (**Junior**), Cisco (**I**), Mayo (**Associate** ×2), Amex (**AI Engineer I**, Masters campus), Blackstone (**Analyst**), Audax (**Co-Op** ×2), The Mutual Group (**Associate**), Torc (**I**), Greystar (**Junior**), Aramark (**Jr.**), IBM (**Associate**, 2027), The Nuclear Company (**1**), DHL (**I**), Innodata (**Associate**).
- **CAUTION — "I" and "Associate" do NOT guarantee entry:** **Oscar Health "Analytics Engineer I" was verified at 2+ yrs.** Always confirm YoE in the JD; the roman-numeral/Associate prefix is a *search signal*, not proof of entry.
- **TX in-state hits this run** (closest-to-home): **DHL Supply Chain Business Data Analyst I — Northlake TX** (DFW, cleanest in-state net-new, but logistics-BA not applied-AI); Capgemini Associate AI-ML/GenAI Engineer — Houston TX (excluded, bench); Booz Allen AI Engineer Junior — San Antonio TX (excluded, defense); Steampunk Junior DA — El Paso TX (excluded, federal). **No clean in-state applied-AI FTE net-new this run.**
- **YC FDE cluster is ~90%+ already-logged** — only Prox / Rebolt / Paragon net-new, and all three are "Founding" (senior-skewed) except Prox's recent-grad framing. Diminishing returns on `site:ycombinator.com "forward deployed engineer"`; pair with "founding forward deployed engineer" + "recent grad" next.

### TODO / notes for next (daily) run
- **SPINE CONFIRMED (eighth consecutive backfill):** `raw.githubusercontent.com/jobright-ai/2026-{Engineering,Data-Analysis,Business-Analyst}-New-Grad/master/README.md` remain the **primary (only) net-new tracker source**. Only `raw.githubusercontent.com` + `WebSearch` reachable; **`curl`/`WebFetch` 403/000 every ATS/JD host + hnhiring.com** — re-confirmed live this run (WebFetch also blocked, not just curl).
- **Top verified leads to action this run:** **Cleary Gottlieb Junior Generative AI Engineer** (real entry, cleanest direct iCIMS link — apply here first) and **Cisco Software Engineer Data/AI I** (real entry, direct careers link). **Mayo Associate AI/ML Engineer** (MLOps-flavored, verify sponsorship). In fintech-campus: **Amex AI Engineer I Masters FTE** (verify 2027 timing) + **Blackstone AI Engineer Analyst** (selective).
- **KILL to remember:** **Oscar Health "Analytics Engineer I" = 2+ yrs, NOT entry** — don't re-surface despite the perfect dbt/Airflow match. Deloitte "Tax Consultant LLM" = Master-of-Laws, not an AI role.
- **HN Sept-2026 (item `49522897`) still needs a fuller crawl** — this run only reached it via WebSearch snippets (hnhiring.com egress-blocked). The entry-level yield looked thin this month (mostly Senior/Staff/Founding); a future run with hnhiring reachable, or more targeted snippet queries, could confirm.
- **speedyapply AI/SWE trackers still deprioritized** (2027-cycle FAANG-heavy, ~0 net-new non-FAANG for 7 runs) — stated partial-coverage gap.
- **CADENCE:** eighth 30-day backfill; ~29-day overlap with 09-01 → net-new was small by design (3 Tier-1 + ~10 Tier-2 + ~14 Tier-3 + 3 YC + 1 HN), all in the Sep 1–8 depth. Daily pass can stay short — dedup drops nearly everything before Sep 1.

---

## Run: 2026-09-11 17:14 (DEEP BACKFILL — 30 day window)

**ONE-TIME DEEP BACKFILL, not the daily 24h pass** — window = last **30 days (≈Aug 12 – Sep 11 2026)**. Ninth 30-day backfill; overlaps the 2026-09-08 backfill by ~27 days, so net-new is essentially the **Sep 8 → Sep 11** depth that opened since the last run. Every lead below cross-checked against the **FULL** prior log (**702 URLs / 345 jobright-IDs** parsed out of the 500 KB log) by exact jobright-ID + company+role; exact/effective repeats dropped and listed at the bottom.

### Coverage & honesty notes (READ before trusting anything below)
- **Sources covered FULLY (machine-read, HTTP 200 via `curl` + local Python parse):**
  - `raw.githubusercontent.com/jobright-ai/2026-Engineering-New-Grad/master/README.md` (**8,114 rows**), `.../2026-Data-Analysis-New-Grad/...` (**475 rows**), `.../2026-Business-Analyst-New-Grad/...` (**65 rows**). All rows carry calendar post-dates; parsed, filtered to **Aug 12–Sep 11**, on-target titles, non-senior (dropped Senior/Sr/Staff/Lead/Principal/Mgr/Dir/II+/III/IV/Architect/Expert), non-FAANG (incl. TikTok/ByteDance/Alphabet-X-Moonshot/Amazon subs), US/remote only, deduped against the full prior log. **jobright masters were again the primary (only) net-new tracker source.** 368 in-window on-target rows survived the machine filter; after stripping the renovation-LLC spam cluster (**122 rows** — "A Full Renovation LLC" / "A Helping Hand Renovation LLC", same pattern flagged 09-08), defense/federal (Booz Allen, SpaceX ITAR, American Systems, Amivero, Steampunk, CyberProof, Goldbelt…), consulting bench, and non-US (UK/Canada), **76 US net-new rows** remained; of those **23 were at companies whose name appears nowhere in the prior log**. Real leads below.
- **`speedyapply/2026-AI-College-Jobs` + `2026-SWE-College-Jobs` NOT re-pulled** — eight prior consecutive backfills confirmed 2027-cycle FAANG-heavy, ~0 net-new non-FAANG. **Stated partial-coverage gap** (deprioritized to spend budget on WebSearch verification).
- **WebSearch (works) — used to VERIFY / KILL the top leads (the only JD-text window this run):**
  - **VERIFIED real & genuinely ENTRY / early-career applied-AI:** **Campana & Schott — AI Solutions Analyst** (NYC; JD = "developing backend services, AI-powered applications and internal tools using **Python + cloud infrastructure**", full-time, small team, ~$84–96k → bullseye applied-AI build role; **direct softgarden ATS link captured**); **StepStone Group — Junior Analyst, AI Initiatives / AI Solutions** (La Jolla/San Diego; JD = "**early-career**… support development/testing/operationalization of **AI-driven data pipelines**… run/analyze/improve **AI/ML pipelines**, SQL + data transformation across heterogeneous inputs" → genuine entry, full-time); **Dominion Energy — Associate Business Intelligence Analyst** (Richmond; Associate track = **0–2 yrs**, ~$65.5–85k → genuine entry BI).
  - **Level-flagged (real, but slightly above 0–1 yr):** **Hive — Machine Learning Engineer** (Seattle/SF; JD = "**1–2 yrs** industry ML", ~$120–180k; direct lever link) — kept Tier 2 with the note.
  - **KILLED / downgraded (verified likely NOT entry):** **Gatik — ML Engineer (Santa Clara)** = visible Gatik SWE/ML listings are **Senior/Staff (5–7 yrs)**, no entry marker → moved to Tier 3 seniority-risk. **DraftWise — Forward Deployed AI Engineer, Backend** = real (legal-AI, Cohere/Azure) but FDE-backend roles trend senior (Stripe/OpenAI FDE = 5+ yrs) and DraftWise's YoE was **not** confirmable → Tier 2 with explicit seniority-unverified flag.
- **HN "Ask HN: Who is hiring? (September 2026)" (item `49522897`) IS LIVE but STILL NOT FULLY CRAWLABLE** — `hnhiring.com` **and** `nchelluri.github.io` (the HN-jobs aggregator) both returned **EGRESS_BLOCKED** via WebFetch this run (re-confirmed live). Reached only through WebSearch snippets, which again surfaced **mostly Senior/Staff** (Akkio = **Senior** SWE $160–240k remote; Renaissance Philanthropy = Research Engineer Speech AI/ML, remote-worldwide, level unclear). **Stated coverage gap: the HN thread was NOT fully mined — entry-level yield could not be confirmed either way this month.**
- **STRUCTURAL EGRESS BLOCK PERSISTS (re-confirmed live this run):** `curl`/`WebFetch` return **HTTP 000 / EGRESS_BLOCKED** for jobright.ai, ycombinator.com, hnhiring.com, nchelluri.github.io, and (by prior record) ashby/greenhouse/lever/workday/icims/workable. ⇒ **Could not read a single JD body directly.** Every visa bucket is **INFERRED from company type + role**; every seniority marker (except where a WebSearch snippet added color, noted inline) comes from the **title string / snippet only**. Candidate MUST open each link manually to confirm sponsorship / YoE / clearance.
- **Reddit / Discord / Slack / LinkedIn / Indeed / Glassdoor / Wellfound / Built In: NOT crawlable** — reachable only as WebSearch snippets, never full pages/threads. No community board was newly *crawlable* this run beyond the HN snippet window + YC search.
- **Recency:** every tracker lead below carries an Aug 12–Sep 11 calendar date → all inside window. All net-new fell in the **Sep 7–11** depth (Aug 12–Sep 7 was already captured by the 08-31 / 09-01 / 09-08 backfills and deduped out). YC community leads have NO verifiable post date (YC egress-blocked) → confined to the community section, recency-unverified.

### Tier 1 — Hot & strong fit (net-new; all three JD-verified via WebSearch, visa still INFERRED)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| Campana & Schott | 30-yr mgmt/tech consulting firm (~600 staff EU+US); NYC innovation hub, healthcare/pharma focus in US; mid-size | **AI Solutions Analyst** (New York, NY; On Site) | https://campana-schott.softgarden.io/job/63121234/ai-solutions-analyst?l=en (also jobright.ai/jobs/info/6aa3ed11f7baf881567cc23f; LinkedIn 4410558870) | Sep 11 (jobright cal; softgarden ATS live) | Silent, mid-size — likely OK, **verify** | **Bullseye applied-AI build role:** WebSearch-confirmed real + full-time — "develop **backend services, AI-powered applications & internal tools using Python + cloud infrastructure**" + client consulting (~$84–96k, entry salary band) → maps directly onto candidate's RAG/LangGraph/FastAPI/GCP/Python work. **Cleanest direct ATS link this run.** Gaps: no explicit YoE marker (salary band reads entry); consulting-delivery lean; NYC on-site | jobright ENG + WebSearch (softgarden direct) |
| StepStone Group | Global private-markets investment/advisory firm ($100B+ AUM); large | **Junior Analyst — AI Initiatives / AI Solutions** (La Jolla / San Diego, CA; Hybrid) | https://jobright.ai/jobs/info/6aa0360fea127c3794695824 (R&D & Coding); AI Initiatives variant jobright.ai/jobs/info/695d9232f1f8465b79f3d71d; Glassdoor JV_IC1147311 | Sep 08 (jobright cal) | Silent, larger co — **verify** | **Verified genuine entry:** JD = "**early-career** role… support development/testing/operationalization of **AI-driven data pipelines**… run/analyze/improve **AI/ML pipelines**, SQL + data cleaning/transformation across heterogeneous inputs for private-markets analytics." Strong applied-AI-in-finance fit (Python/SQL/ML pipelines). Multiple variants (AI Initiatives, AI Solutions R&D & Coding, AI Solutions L&D, RFP AI). Gaps: finance-domain knowledge "preferred"; one source lists ~$26.94/hr → **confirm FTE vs hourly**; CA | jobright ENG + WebSearch (verified entry) |
| Dominion Energy | Investor-owned electric/gas utility; very large public | **Associate Business Intelligence Analyst** (Richmond, VA; Hybrid) | https://jobright.ai/jobs/info/6aa3a1d5c5a856ac7e33a91a (careers: careers.dominionenergy.com) | Sep 10 (jobright cal) | Silent, larger co — **verify** | **Verified genuine entry BI:** Dominion "Associate" track = **0–2 yrs relevant experience**, ~$65.5–85k. Clean SQL/BI/reporting fit. Gaps: no applied-AI angle; utility-reporting domain; large-co sponsorship policy unread; VA hybrid | jobright DATA + WebSearch (verified 0–2 yr) |

### Tier 2 — Worth a look (net-new)

| Company | What they do / size | Role | Direct link | Posted (basis) | Visa posture | Fit note | Source |
|---|---|---|---|---|---|---|---|
| DraftWise | Legal-AI startup (contract drafting/review; uses Cohere + Azure AI Foundry); growth-stage | **Forward Deployed AI Engineer, Backend** (New York, NY + West Palm Beach, FL; On Site) | https://www.linkedin.com/jobs/view/forward-deployed-ai-engineer-backend-new-york-at-draftwise-4462081203 (also jobright.ai/jobs/info/6a9a2d0890a313642c654a5c NY / 6a9a2d1a90a313642c654a60 WPB) | Sep 10 (jobright cal) | Silent, growth startup — likely OK | **FDE + AI Engineer** target titles at an LLM-native legal-AI co → maps onto candidate's RAG/LLM/backend work. Gaps: **FDE-backend roles trend senior (Stripe/OpenAI FDE = 5+ yrs) and DraftWise's YoE was NOT confirmable → seniority-unverified**; on-site NY/FL | jobright ENG + WebSearch (real, YoE unconfirmed) |
| Hive | AI content-understanding APIs (image/video/text/audio moderation); $120M+ raised; mid-size | **Machine Learning Engineer** (Seattle, WA / San Francisco; On Site) | https://jobs.lever.co/hive/a06ede4e-46e3-40c8-b2e6-69af1658ab50 (also jobright.ai/jobs/info/6a5269a78ef95364ead8e36f) | Sep 10 (jobright cal) | Silent, mid-size — likely OK, **verify** | Real MLE at an applied-AI product co; JD = "**1–2 yrs** industry ML" (~$120–180k) → slightly above the 0–1 filter but reachable for a strong MS grad w/ shipped ML. Deep-learning/production-deploy fit. Gaps: 1–2 yr ask; on-site | jobright ENG + WebSearch (real, 1–2 yr) |
| Optum / UnitedHealth Group | Health insurer / health-services & data (Optum); very large public (non-FAANG) | **Associate Data Engineer** (Eden Prairie, MN; Remote) | https://jobright.ai/jobs/info/6aa3b791c5a856ac7e33b2a5 (Optum) / 6aa3e7118275e3a21175dd3a (UHG-branded dup) | Sep 09 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** + **Remote** DE (dbt/SQL/pipeline fit). NOTE: UnitedHealth/Optum is **heavily prior-logged** (plain DE Jun-29, Associate AI/ML Aug-27) — this **Associate Data Engineer** is a distinct new req; kept for the remote + entry marker. Gap: no applied-AI angle; healthcare domain | jobright ENG |
| Weill Cornell Medicine | Academic medical center; large | **Business Intelligence Developer I — Power BI (CEMI)** (New York, NY; On Site) | https://jobright.ai/jobs/info/6aa07807a2266b538d230972 (careers: jobs.weill.cornell.edu) | Sep 07 (jobright cal) | Silent, larger co — **verify** (academic med center) | Explicit **"I"** entry + BI Developer (Power BI/SQL fit). Gaps: no applied-AI angle; healthcare-reporting domain; NYC on-site; academic-institution residency posture unread | jobright DATA |
| ZincFive, Inc. | Nickel-zinc battery power systems (data centers/backup); growth-stage | **Data Engineer I** (Tualatin, OR; On Site) | https://jobright.ai/jobs/info/6aa1e6d7ef23570cae246c48 | Sep 09 (jobright cal) | Silent, growth co — likely OK, **verify** | Explicit **"I"** entry DE; Python/SQL/pipeline fit. Gaps: no applied-AI angle; cleantech-hardware domain; OR on-site | jobright ENG |
| EAB | Education-technology / research & advisory for schools & universities; large | **Associate Data Analyst, Financial Aid Optimization** (Richmond, VA; On Site) | https://jobright.ai/jobs/info/6aa40eb2f7baf881567cd00a | Sep 11 (jobright cal) | Silent, larger co — **verify** | Explicit **Associate** entry DA; SQL/analytics fit. Gaps: no applied-AI angle; edtech financial-aid-modeling niche; VA on-site | jobright DATA |
| Navitus Health Solutions | Pharmacy-benefit manager (PBM); large | **Business Intelligence Developer** (United States; Remote) | https://jobright.ai/jobs/info/6aa3b9544238ea18d430dba7 | Sep 10 (jobright cal) | Silent, larger co — likely OK, **verify** | BI Developer + **Remote** (SQL/BI fit). Gaps: **no entry marker → seniority unverified**; no applied-AI angle; healthcare/PBM domain | jobright DATA |

### Tier 3 — Long shots / needs verification / seniority, domain, or legitimacy risk (net-new)

| Company | What they do | Role | Direct link | Posted (basis) | Visa posture | Why Tier 3 | Source |
|---|---|---|---|---|---|---|---|
| Gatik | Autonomous middle-mile B2B trucking (Walmart driverless); growth-stage | **Machine Learning Engineer** (Santa Clara, CA; On Site) | https://jobright.ai/jobs/info/6aa3c623959a10d7230d3ebf | Sep 10 (jobright cal) | Silent, growth co — likely OK | MLE target BUT **WebSearch shows Gatik ML/SWE listings are Senior/Staff (5–7 yrs)** + no entry marker → likely NOT entry; AV domain; CA on-site | jobright ENG + WebSearch |
| GE Vernova | Energy / power & grid technology (GE spinout); very large public | **AI Engineer** (Greenville, SC; On Site) | https://jobright.ai/jobs/info/6aa37be56b9ea4538f928bea | Sep 10 (jobright cal) | Silent, larger co — **verify** (energy/grid may carry export gates) | AI Engineer target BUT snippet describes an "embed AI tools into engineering workflows / technical design docs & implementation playbooks" role → reads mid-level; **no entry marker → seniority unverified**; SC on-site | jobright ENG + WebSearch |
| CBIZ | Middle-market accounting/tax/advisory + tech services; large public | **AI Developer** (Chicago, IL; Remote) | https://jobright.ai/jobs/info/6aa37d906b9ea4538f928ce0 | Sep 10 (jobright cal) | Silent, larger co — **verify** | **AI Developer** + **Remote** at a firm with an AI Advisory & Transformation practice BUT specific JD/seniority **not confirmable via WebSearch** → seniority-unverified; advisory-services domain | jobright ENG |
| Burlington Stores, Inc. | Off-price retail chain; large public | **Real Estate Strategy Data Analyst** (Burlington, VT; Hybrid) | https://jobright.ai/jobs/info/6aa1d23c0ffb3d4fea6b750c | Sep 09 (jobright cal) | Silent, larger co — **verify** | DA fit BUT **real-estate-strategy niche** + no entry marker → seniority unverified (distinct from the prior Burlington "AI Data Scientist" logged Jul) | jobright DATA |
| Wize Solutions | IT/managed-services provider; small-mid | **Associate Data Analyst** (Sandy, UT; Hybrid) | https://jobright.ai/jobs/info/6aa069cc3b5aa83237b08ea3 | Sep 08 (jobright cal) | Silent, small co — likely OK | Explicit **Associate** entry DA BUT small IT-services firm (reporting flavor, not applied-AI); UT hybrid; legitimacy/level worth a manual check | jobright DATA |
| BusinessLoans.com | Online small-business-lending marketplace; small-mid | **Data Analyst** (Charleston, SC; Hybrid) | https://jobright.ai/jobs/info/6aa389174233a2201a2b1e8d | Sep 10 (jobright cal) | Silent, small co — likely OK | DA fit BUT no entry marker → seniority unverified; lead-gen/lending-marketing domain; SC | jobright DATA |

### Community / informal leads — YC (real ycombinator.com URLs via WebSearch; JD pages EGRESS-BLOCKED → seniority / visa / post-date UNVERIFIED)
_Net-new vs prior log only. Prior YC FDE names (Variance/Aravolta/Luminai/Synthio/HappyRobot/JustAI/Zymbly/FurtherAI/Crustdata/Artifact/Dayjob/Truss/Speedy Labs/loopfour/JustPaid/gaiia/screenpipe/AssemblyAI/Fieldguide/Prox/Rebolt/Paragon) re-checked and NOT re-listed. Visa: silent small startup → OPT generally OK for the 3-yr window; tiny startups often can't sponsor H-1B after → verify._
- **Stardex** — Forward Deploy Engineer (FDE). https://www.ycombinator.com/companies/stardex/jobs/MHHdoC9-forward-deploy-engineer-fde — building an AI-native ATS; **snippet says open to recent grads** → best entry signal of the YC net-new this run.
- **Leadbay** — Forward Deployed Engineer, **SF-based intern**. https://www.ycombinator.com/companies/leadbay/jobs/8ZADsye-forward-deployed-engineer-sf-based-intern — explicit **intern/early-career**; SF on-site (not remote).
- **telli** — Forward Deployed Engineer (AI). https://www.ycombinator.com/companies/telli/jobs/zdqC5C2-forward-deployed-engineer-ai — snippet says suited to **recent CS grads / bootcamp grads**; AI-agent/voice co.
- **VectorShift** — Forward Deployed Engineer. https://www.ycombinator.com/companies/vectorshift/jobs/3LTY4Dj-forward-deployed-engineer — no-code AI-workflow-automation platform; seniority unverified.
- **PointOne** — Founding Forward Deployed Engineer. https://www.ycombinator.com/companies/pointone/jobs/uQkeOXj-founding-forward-deployed-engineer — "Founding" → high-ownership/likely-senior; seniority unverified.

### Community / informal leads — HN "Who is hiring? (September 2026)" (item `49522897`; **snippet-only, thread NOT fully crawled — hnhiring.com + nchelluri.github.io both egress-blocked**)
- **HONESTY NOTE:** the HN Sept thread could NOT be mined in full this run (both aggregators egress-blocked, re-confirmed live). WebSearch snippets surfaced **mostly Senior/Staff** — **Akkio** (Senior Software Engineer, US-remote, $160–240k), **Renaissance Philanthropy** (Research Engineer, Speech AI/ML, remote-worldwide; level unclear). **No clean entry-level HN fit could be confirmed this month** — coverage gap, not an all-clear.

### Excluded by hard filter this run (logged so future runs don't re-surface)
- **Verified likely NOT entry (WebSearch):** **Gatik ML Engineer** (Senior/Staff listings — kept in Tier 3 as caution rather than dropped), **DraftWise FDE-Backend** (FDE trends senior — kept Tier 2 flagged).
- **FAANG-tier / subsidiaries (referral-handled or excluded):** overwhelming **TikTok / ByteDance** cluster (dozens of "ML Engineer Graduate … 2027 Start", many **(PhD)**, San Jose/Seattle — all excluded), **X, The Moonshot Factory** (MLE, Tapestry — Mountain View).
- **2027-far-dated (out of near-term interest; noted only):** IBM Associate Data Engineer – AI & Analytics 2027 (SF / Monroe LA / Buffalo NY / Chicago / Lansing MI ×5), Volvo Group Data Analyst Co-op Spring 2027 (Greensboro NC), Definity BI Co-op Winter 2027 (Canada), Canadian Tire Data Analyst Student Winter 2027 (Canada), Capital One Associate Data Analyst New-Grad 2027 (Toronto).
- **Research / PhD-leaning / non-applied:** NVIDIA (Research Scientist Efficient Deep Learning NCG 2026 + Applied MLE Circuit Design NCG 2026 — semis + research), Scale AI (ML Research Scientist Agents – Enterprise GenAI — research + gov-adjacent), Jump Trading (Campus AI Research Engineer Deep Learning — prop-quant/trading-floor + research), Qualcomm (MLE College Graduate — semis export-control risk), Rivian (Early-Career Durability Analytics Engineer — reliability-eng, not data/AI).
- **Defense / clearance / federal / ITAR:** SpaceX (Operations Engineer Applied AI — Hawthorne/Redmond/Vandenberg + Application SW Engineer Applied AI + ML Engineer Surrogate Modeling — ITAR ×several), AMERICAN SYSTEMS (Data Engineer Junior — Quantico VA), Amivero (Data Analyst / Business Data Analyst — Crystal City VA + remote ×2), Steampunk (Junior Data Analyst UTEP — El Paso TX, federal), Goldbelt Professional Services (Data Analyst I — MPSB Antibiotics, federal), Guidehouse (Data Analyst / Dashboard Developer — Arlington VA, gov-services), Sitreps 2 Steercos (Forward Deployed Engineer — Logistics Programs, DC, defense-adjacent).
- **Consulting bench / staffing / captive:** iSoftStone (Associate AI Developer — White Plains NY), CyberProof (Associate Data Engineer — Frisco TX), plus the standing Tata/Infosys/Cognizant/Capgemini/Accenture/UST bench (filtered pre-list).
- **Effective-duplicate vs prior log (same company+role already logged/excluded):** OneStream Software (Associate AI Engineer — Ft Lauderdale/Chicago + AI Engineer — Birmingham MI + AI Forward Deployed Engineer — Remote, all prior-logged), Mayo Clinic (Associate AI/ML Engineer + Post-Deployment-Governance — Rochester MN, logged 09-08; "Mayo Clinic Rochester" / "Mayo Clinic Healthcare London" are the same reqs re-labeled), Aircall (FDE AI Solutions NA-West — logged 09-08 as NA-East counterpart), Clera (Founding AI Engineer — SF, logged 09-01), Audax Group (Data Engineer Co-Op — Boston, logged 09-08), UnitedHealth/Optum (plain roles prior-logged; the new Associate DE kept Tier 2), AAA Auto Club Enterprises (Associate Data Engineer — Costa Mesa, prior pattern), GRAIL (Data Engineer 1 Operational Technology — logged 08-31), Hasbro (Data Engineer — Boston, prior-logged no-marker/mid), Procter & Gamble (Data Engineer Fabric Care — Cincinnati, prior-logged mid-level), Stanford University (Research Data Analyst 12-Month — prior-logged), Axos Bank (JBATA Data Analyst — San Diego, prior-logged), DHL Supply Chain (Business Data Analyst I — Olive Branch MS, prior pattern), AEG (Data Analyst — LA, prior pattern), DaVita Kidney Care (Data Analyst Clinical — Remote, prior-logged), Publicis Digital Experience (Data Analyst — Atlanta/Chicago, prior spam pattern), University of Massachusetts (Data Analyst Admin & Finance — Shrewsbury, logged 09-08).
- **Legitimacy-risk / repetitive-spam pattern (unchanged from 09-08):** **A Full Renovation LLC** + **A Helping Hand Renovation LLC** — **~122 near-identical "Machine Learning Engineer / Data Engineer / Data Analyst / Applied AI Engineer / BI (Engineer|Analyst) / Analytics Engineer (Remote)" rows** posted across Aug 12–Sep 11 by home-renovation LLCs → treated as low-quality/legitimacy-risk, excluded en masse.
- **Non-US (F-1 OPT is US-only):** Codi Group / Pobl Group / Roma Finance / Accora (Junior DE / Graduate AI Eng — UK), Netrolynx AI / IPRS Health (DE / DA — UK-remote), Drug Intelligence (DA — Toronto), OMERS (DE 12-mo contract — Toronto).

### Bonus — adjacent titles & search-vocabulary notes
- **High-signal net-new titles this run:** "**AI Solutions Analyst**" (Campana & Schott — a *consulting firm's* framing of a Python/cloud applied-AI build role; the "Analyst" label hides a real backend/AI-app eng job — grep it), "**Junior Analyst — AI Initiatives / AI Solutions**" (StepStone — a *private-markets investment firm's* framing of an entry AI/ML-pipeline role; grep "AI Initiatives" + "AI Solutions" alongside "Junior Analyst"), "**Associate Business Intelligence Analyst**" (Dominion — the "Associate" prefix = genuine 0–2 yr entry at a big utility), "**Forward Deploy Engineer**" (Stardex — note the "**Deploy**" not "Deployed" spelling; grep all three: Deployed / Deployment / Deploy).
- **Entry-rung qualifiers that keep paying off** (grep prefixes, not free-text "entry-level"): Junior / Associate / Analyst / Co-op / Intern / I / 1 / "recent grad". This run: Campana (**Analyst**, entry band), StepStone (**Junior Analyst**), Dominion (**Associate**), Optum (**Associate**), Weill Cornell (**I**), ZincFive (**I**), EAB (**Associate**), Wize (**Associate**), Stardex/Leadbay/telli (**recent grad / intern**).
- **CAUTION — "Analyst" / "Associate" / "I" do NOT guarantee entry:** verify YoE in the JD (recall 09-08's Oscar Health "Analytics Engineer I" = 2+ yrs). This run Gatik "ML Engineer" (no prefix) verified Senior; GE Vernova "AI Engineer" (no prefix) reads mid.
- **TX in-state hits this run** (closest-to-home): **NONE clean net-new** — the only in-state rows were CyberProof (Frisco TX, consulting-bench, excluded) and Steampunk (El Paso TX, federal, excluded). No Texas applied-AI/data entry FTE surfaced in the Sep 8–11 depth.
- **YC FDE cluster still productive at the margin:** Stardex (recent-grad), Leadbay (intern), telli (recent-grad) are the entry-friendliest net-new; VectorShift + PointOne round it out. `site:ycombinator.com "forward deploy* engineer"` remains worth one sweep/run but is ~85%+ already-logged.

### TODO / notes for next (daily) run
- **SPINE CONFIRMED (ninth consecutive backfill):** `raw.githubusercontent.com/jobright-ai/2026-{Engineering,Data-Analysis,Business-Analyst}-New-Grad/master/README.md` remain the **primary (only) net-new tracker source**. Only `raw.githubusercontent.com` + `WebSearch` reachable; **`curl`/`WebFetch` 403/000 every ATS/JD host + hnhiring.com + nchelluri.github.io** — re-confirmed live this run.
- **Top verified leads to action this run:** **Campana & Schott AI Solutions Analyst** (real entry Python/cloud/AI-app build role — cleanest direct ATS link, apply here first) and **StepStone Junior Analyst AI Initiatives/AI Solutions** (verified early-career AI/ML-pipeline role — confirm FTE vs hourly). Entry BI: **Dominion Energy Associate BI Analyst** (verified 0–2 yr). Slightly-above-entry but real: **Hive MLE** (1–2 yr). Remote entry DE: **Optum/UHG Associate Data Engineer**.
- **KILLS/CAUTIONS to remember:** **Gatik "ML Engineer" = Senior/Staff (5–7 yr)**; **GE Vernova "AI Engineer"** reads mid; **DraftWise FDE-Backend** likely senior (YoE unconfirmed). Don't re-surface as entry.
- **HN Sept-2026 (item `49522897`) STILL needs a fuller crawl** — hnhiring.com + nchelluri.github.io both egress-blocked again; only WebSearch snippets reached, entry yield unconfirmed (looked Senior-heavy). Retry both aggregators next run in case egress changes.
- **speedyapply AI/SWE trackers still deprioritized** (2027-cycle FAANG-heavy, ~0 net-new non-FAANG for 8 runs) — stated partial-coverage gap.
- **CADENCE:** ninth 30-day backfill; ~27-day overlap with 09-08 → net-new small by design (3 Tier-1 + 7 Tier-2 + 6 Tier-3 + 5 YC), all in the Sep 8–11 depth. **jobright depth only advanced Sep 8 → Sep 11.** Daily pass can stay short — dedup drops nearly everything before Sep 8. The renovation-LLC spam cluster (now ~122 rows in-window) should be auto-filtered every run.

---
