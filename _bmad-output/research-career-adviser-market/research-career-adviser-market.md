---
title: 'Market research: AI Career Advisers & Living Career Path Planners'
type: 'market'
topic: 'AI Career Advisers & Living Career Path Planners'
decision: 'Validate market positioning, identify competitors and substitutes, and assess whitespace before developing the Career Path Planner'
source: 'AI Career Advisers & Living Path Planners Market Research.pdf — @Alfredo / Deep Research, 2026-11-13, 86 sources accessed 2026-11-13'
status: complete
preset: standard
validation: normal
created: '2026-11-13'
updated: '2026-11-13'
verified: 31
unverified: 4
---

# Market Research: AI Career Advisers & Living Career Path Planners

**Decision this research serves:** Validate market positioning, identify competitors and substitutes, and assess whitespace before developing the Career Path Planner — a local-first, living GPS-model planner with cost-scored non-job steps and anti-echo-chamber wildcards.

---

## 1. Executive Summary & Verdict

**Verdict: Build it — the whitespace is real, but it lies in the _combination_ of four pillars, not any single one.**

No tool found does all four things simultaneously [52][53][56][62][63][26]:

1. Keep a **persistent far target** (destination profile)
2. Show only the **next 1–3 near-term steps** (not a static multi-month roadmap)
3. **Recalculate** after each completed step or life change
4. Score **varied step types** (jobs, courses, events, relocations, networking) on gap-closed vs. cost (time, money, effort), plus add a **labeled wildcard** per refresh, all behind a **local-first open adapter**

Each pillar is now partly contested by existing tools — none is invalidated.

**Strongest wedge:** own the long-horizon plan-state as a _companion_ to `career-ops` (69k+ GitHub stars [48]), not a rival to it. `career-ops` holds no persistent destination or multi-step plan [26]. The planner adds what none of the ecosystem holds: the target, the step window, recalculation history, non-job steps, and the wildcard.

**Three headline risks:**
- Incumbents (LinkedIn, Indeed Career Scout) are absorbing career-pathway features fast [9][12] — but none demonstrate event-triggered recalculation.
- Use is episodic: users historically churn when hired [37][36]. Design must address the lifecycle, not just the search sprint.
- The "Career GPS" name is crowded: at least 4 live products use it and a USPTO filing is pending [69][52][53][54][55]. Name the product by its mechanism, not the metaphor.

---

## 2. Taxonomy & Landscape Matrix

No tool in any category keeps a far target and re-plans near-term steps. The closest — new roadmap apps — are listed as "B-roadmap" (between categories B and C).

**A = Resume & Application Accelerators · B = AI Coaches & Chatbots · C = Enterprise Internal Mobility · D = Open-Source Developer Agents**

| Tool | Cat. | Core Workflow | Pricing | Recency | Limitation vs GPS | Refs |
|------|------|--------------|---------|---------|-------------------|------|
| Teal | A | Resume builder, ATS keywords, job tracker | Free; Teal+ ~$9/7d, $28.80/30d, $78.30/90d | None found ≤6 mo | Application tracker; no goal or path feature | [1][2] |
| Careerflow | A | ATS resume, job-fit, Kanban, LinkedIn optimizer | Premium $23.99/mo or $8.99/wk; Plus $44.99/mo (Oct 2026) | Claims 1M+ users (single-source) | No career roadmap documented | [3][2] |
| Huntr | A | Tracker, tailoring, autofill, job metrics | Free; Pro $40/mo, $90/qtr, $160/6mo | None found ≤6 mo | Steps are job applications only | [4] |
| Kickresume | A | Resume builder + Career Map (one-off scan) | Free; $24/mo, $54/qtr, $96/yr | "23 new features" in 2026, not listed | Career Map is a one-off scan; no re-planning | [5][6] |
| Rezi | A | Resume, ATS score, AI interview | Free; Pro $29/mo; Lifetime $149; Enterprise $99/mo per 200 users | None found ≤6 mo | No path feature | [7] |
| LinkedIn | B | AI job search; Premium job match; Career Journey learning plan | No current Premium price found | Classic search retired Sept 2026 [9] | Plan generated once; tied to LinkedIn listings | [8][9][10] |
| Indeed Career Scout | B | Chat job search, "personalised career pathways", tracking | No pricing found | UK launch 2026-07-21 | Pathways single-source; re-planning not shown; routes to Indeed listings | [11][12] |
| Rocky.ai | B | White-label AI coaching for coaches and HR; roleplays, self-assessments | Business $49–$399/mo plus seats | None found | No career-planning features described | [14] |
| Final Round AI | B | Interview copilot; auto-apply | No 2026 pricing found | Last known: $6.88M seed Feb 2025 (stale) | Interview help only; no plan | [15][70] |
| Ladders | B | Apply4Me, AI job search, resume review | Premium $49.97/mo down to $24.97/mo | None found | No plan or roadmap | [13] |
| Modern Compass | B | Assessments, values, goals; coach remembers profile | Free; $5.99 kit; $119/yr | None found | Memory in chat, not a plan that recalculates (single-source) | [2] |
| CareerVillage Coach | B | Guided activities, "paths to investigate" | Free | None found | No formal roadmap or plan revision | [2][60] |
| ChatGPT (baseline) | B | General chat; drafts checklists | Go $8/mo; Plus $20/mo | n/a | No plan tracking; memory optional | [2] |
| Google Career Dreamer | B | Career identity statement, path exploration, transferable skills | Free experiment (US only) | Launched 2025-02-19 (stale) | No plan building, no recalculation | [43][44] |
| LifeWork | B-roadmap | "Career GPS"; "adaptive next steps"; "living profile" | Not found | Undated (© 2026) | How it recalculates never explained (single-source) | [52] |
| careergps.online | B-roadmap | One next step/week (free); 90-day and 3-year reports | $14.99/report; $69/session | v2.4 alpha | Static one-off report | [53] |
| Career Breakup (Path AI) | B-roadmap | Transition roadmap, phases unlock gradually, weekly voice check-ins | Not found | v1.7, 2026-07-03 | Job-search steps only; recompute not stated (single-source) | [56] |
| SmartRolePath | B-roadmap | Phased action steps, salary data | Pro $14.95/mo | Launched ~Jul 2026 | Static roadmap generator | [58] |
| Gloat | C | Agentic HR platform (Loomra), talent marketplace agents | Enterprise only | Launch 2026-03-31 (stale); ~20% layoffs 2026-03-02 | Internal opportunities only; serves employer goals | [17][18][62] |
| Fuel50 | C | Career Advisor Agent in Teams; gigs, mentors, Journeys | Enterprise only | Agent 2026-05-13; acquisition by Phoenix Education agreed 2026-09-17 | Employer catalog and frameworks only | [19][20] |
| Eightfold | C | Talent Agents 2.0 (hiring side); Career Hub | Enterprise only | Talent Agents 2.0, 2026-07-15; Career Hub 2021 (stale) | No 2026 internal-mobility update found | [21][22] |
| Workday | C | Talent Mobility Agent; Career Hub; Opportunity Marketplace | Enterprise only | 2026-10-09 (secondary blog) | Matches open roles; company must approve | [23] |
| SAP SuccessFactors | C | Career Development Agent | Enterprise only | 1H 2026 release, April 2026 (stale) | Details not retrieved | [24] |
| career-ops | D | Skill for AI coding CLIs: evaluate, tailor CV, scan portals, track | Free, MIT | 69.1k stars (2026-11-13) | No far target or multi-step plan | [26][48] |
| Resume-Matcher | D | Tailor resume to job description; ATS score in code | Free, Apache-2.0 | 28.9k stars | Single-job tailoring only | [27] |
| AIHawk | D | Now a stealth-browser MCP server | Free, AGPL-3.0 | 30.3k stars; appears to have pivoted | No planning | [28] |
| JobSpy | D | Multi-board job scraper to CSV or JSONL | Free, MIT | 4.6k stars | Data source only | [29] |

> [!NOTE] Official pricing pages were accessed 2026-11-13 and count as current. No Category C vendor publishes prices. GitHub last-commit dates for all repos are unverified because the GitHub API was blocked [26].

---

## 3. Feature Teardown vs the GPS Model

**No pillar is invalidated; no tool fully delivers any single pillar.** Category A has no planning. Category B plans once. Category C plans dynamically but inside one employer's walls. Category D is local but plans nothing.

| Pillar | Closest Tools | What They Do | What Is Missing | Verdict |
|--------|--------------|--------------|-----------------|---------|
| **GPS model:** far target, 1–3 near-term steps, recalculates after each step or life change | LifeWork [52]; Career Breakup [56]; careergps.online [53]; Grug [54]; Gap2Skill [55]; Fuel50 nudges [19]; Copilot Career Coach [59]; AdaptJobRec [33] | "Adaptive next steps" (claim only); phases that unlock; one next step/week; weekly goals; proactive nudges inside one employer; chat-only weekly goals with no stored data; replanning within a single query | Evidence of a recompute triggered by progress or life events; persistent destination plus a limited step window | **Partially contested.** The "GPS" framing is crowded. The mechanism is still open. LifeWork and Career Breakup are single-source. |
| **Broad step catalog scored on gap closed vs cost** | Gloat [62]; Fuel50 [19][64]; careergps.online [53]; Gap2Skill [55]; Traecta [57]; Microsoft People agent [79]; PathWise framework [80] | Gigs, stretch projects, mentors, job shadows (internal only); networking playbook; portfolio projects; courses; colleague finder; a written framework (not a tool) | Conferences or events, study trips, relocation as steps; scoring on time, money and effort | **Partially contested.** Varied step types exist only inside employers. Cost-aware scoring is open. |
| **Anti-echo-chamber:** 2 fit steps + 1 labeled wildcard | Fuel50 "wild card" moves [64]; Gloat growth weighting [62]; Career Dreamer adjacent paths [44]; career-gps what-if [61] | Non-linear moves in marketing copy; growth ranked above fit; switch-career simulation triggered by user | A fixed 2+1 slot on every refresh; a wildcard label shown to user; consumer scope | **Partially contested in enterprise** (both claims single-source). **Open for consumers and individuals.** |
| **Open adapter, local-first, single-user, learns trade-offs** | career-ops [26]; Resume-Matcher [27]; CareerPulse and other self-hosted job tools [82][83]; Career Dreamer browser storage [44]; CareerMind on Ollama [68]; Gloat preference learning [62] | Local files and BYO LLM for applications; client-side storage; offline one-shot roadmap; enterprise learning from preferences | A local path planner; an open plan or profile format; learning personal trade-off weights | **Partially contested for local-first job tools. Open for planning and trade-off learning.** |

**Explicit absence-of-evidence findings** (unverified through limited search, not proof of absence):
- No tool found recalculates near-term steps after each completed step, with evidence beyond marketing copy [52][56][2].
- No tool found recommends specific conferences, events, study trips or relocation as plan steps [53][55][44].
- No tool found shows per-step cost (time, money, effort) against gap closed [53][62].
- No consumer tool found adds a labeled wildcard or stretch step on each refresh [52][53][54][55][56][57][58][60].
- No consumer planning tool found offers an open adapter or plugin interface, or exports a user-owned plan format.
- No consumer tool found learns a user's personal trade-off weights from steps they accept or reject.
- No open-source career path planner was found [26][27][28][29]. *(Confidence lower — a GitHub-wide search was blocked.)*
- No 2025–2026 paper found models non-job steps or exploratory career-path recommendations [33][34].

---

## 4. User Sentiment & Failure Modes

### User Voice

| Theme | What the Evidence Says | Independent Sources | Refs |
|-------|----------------------|---------------------|------|
| Billing and cancellation complaints | Top 1–3★ review theme across AI career tools | 2 | [70][71][81] |
| Generic LLM advice fatigue | Referrals and networking outperform mass auto-applying; users want plan state, not better prompts | 2 | [77][73] |
| Privacy awareness | 72% concerned about how platforms use their resume/job data; concern is latent — not a purchase driver yet | 1 (single survey, vendor-sponsored) | [75] |
| AI application doom loop | 30% more applications but fewer recruiter responses; Greenhouse CEO called it a "doom loop" [85] | 2 | [73][74] |
| Workarounds | Power users build Notion trackers, n8n workflows, and GPT prompt vaults — supply-side evidence only | 3 | [78][86][72] |
| Stated want for career-change pathways | 71% say a tool showing career paths from their skills would help; only 15% have used a coach *(Indeed survey; incumbent has an interest)*. AI applicant volume data [76] is stale (2025-03) | 1 in-window + 1 stale | [12][76][84] |
| Echo chamber in LLM career advice | Across 11 LLMs, trades are ~40% of openings but ~6% of surfaced jobs; low-income profiles get degree-level guidance 8.3% vs 73.4% for wealthy profiles | 1 (research) | [65] |

> [!IMPORTANT] Two absences matter: **no dated user statement was found asking for "next 1–3 steps", recalculating plans, relocation guidance or wildcard steps** [72][77]. And **no direct user quotes on sycophantic or hallucinated career chatbots were found**. User demand for the GPS mechanism is inferred, not confirmed.

### Past Failures

| Company | What Happened | Date | Lesson |
|---------|--------------|------|--------|
| Fuel50 | Agreed to be acquired by Phoenix Education | 2026-09-17 | The enterprise category is consolidating |
| Gloat | ~20% layoffs; some customers did not renew; pivot to agents | 2026-03-02 | Standalone talent marketplaces are under pressure |
| Pathrise | Assets bought by Springshare; mentorship program ended | 2025-10-21 | High-touch consumer coaching ended up inside a B2B university product [37] |
| CareerBuilder + Monster | Chapter 11; core businesses sold; cited hiring slowdown and AI competition | Mid-2025 | Even incumbents tied to hiring volume failed [39][40] |
| Guild | Layoffs of 12% (May 2023) and ~25% (May 2024); Macy's ended its partnership Jan 2025 | 2023–2025 | Employer-paid career and education benefits are fragile [25] |
| Hired | Board failed to sell; restructuring adviser brought in to wind down | Unverified (believed mid-2024) | Marketplaces that depend on hiring volume die in a slowdown [35] |
| Triplebyte | Assessment product sold to Karat; candidate network wound down | 2023 | B2B buyers valued the IP; the candidate network had no value to them [36] |
| Shapr | Reportedly acquired, then closed | 2023 (dates inconsistent; single low-quality source) | Social career apps faded [38] |

### Structural Pitfalls

1. **Episodic use.** No public retention figures exist for career tools. Failures above all tracked hiring volume [35][36][37]. Weekly and quarterly billing (Teal, Careerflow, Huntr) shows vendors price for a short search, not a career [1][3][4].
2. **Incumbent absorption.** Indeed Career Scout (US Sept 2025, UK Jul 2026) [11][12] and Google Career Dreamer [43] already suggest pathways. Indeed cites 645M job-seeker profiles [16]. HR tech overall is about $94B (single-source) [47]. LinkedIn's Premium AI job-seeker coach dates to 2023 [42]. OpenAI announced a Jobs Platform for mid-2026 [45] — no launch confirmed.
3. **No revenue model.** A free local tool avoids server costs. It still needs a path to sustainability [50][51].
4. **Generic advice.** Plain LLM chat already gives career advice. The edge must be plan state and integrations, not the quality of the advice [77][2].
5. **Name confusion.** "Career GPS" is used by at least four live products. A USPTO "CAREERGPS" filing in Class 41 coaching services is pending (filed 2026-05-14) [69]. *(Not legal advice.)*
6. **Cold start.** `career-ops` itself warns that "first evaluations won't be great" and that skills may be hallucinated [26].

---

## 5. Technical Architectures & Open Source

### Two Camps: Wrappers vs Ontologies

Enterprise and research systems place a skills graph under the LLM. Fuel50 uses "expert-designed skills and career models … rather than speculative AI", with GenAI only as the interface [19]. Gloat's Loomra combines a knowledge graph, skills inference and trajectory modeling [17].

Open-source tools are mostly prompt-driven. `career-ops` scores by "holistic judgement … rather than an arithmetic formula" and names no taxonomy [26]. Resume-Matcher keeps its ATS score deterministic, in code [27].

**Research favors the structured approach for path prediction:**
- **AdaptJobRec** (Walmart, AAAI 2026): pairs an LLM planner that replans with shortest-path search over a 1.6M node / 83M edge knowledge graph. Hit rate 12.82% vs 8.12% baseline; conversation rounds cut from 7.1 to 3.3 [33]. *(High confidence — peer-reviewed.)*
- **STEP survey**: most benchmarks use ESCO; fine-tuned LLM underperformed MLP and BiLSTM models in one reproduction [34].

Neither paper models non-job steps or diversity [33][34]. No source showed that a named commercial consumer tool is a "thin GPT wrapper"; that remains an inference.

### Ontology Licensing

| Ontology | License | Offline / Local Use | Notes | Ref |
|----------|---------|---------------------|-------|-----|
| O*NET 31.0 Database | CC BY 4.0 (not public domain) | Yes, downloadable | Attribution must name "O*NET 31.0 Database" and USDOL/ETA; trademark rules apply; site updated 2026-10-06 | [30] |
| ESCO | API under EUPL 1.2 | Yes, ESCO Local API runs on your own machine | Data-download license and current version not confirmed | [31] |
| Lightcast Open Skills | Free API; terms not stated | No — online API only | 33,000+ skills and 75,000+ titles; rate limits and commercial terms not stated | [32] |

> [!WARNING] Lightcast's free tier is an online API with unclear terms — conflicts with offline-first design. O*NET and ESCO Local API are the confirmed offline-safe choices.

### Open-Source Repository Fit

| Repo | Stars / License | Function | Storage | Adapter Fit | Ref |
|------|----------------|----------|---------|-------------|-----|
| santifer/career-ops | 69.1k / MIT | Skill for AI coding CLIs: A–H evaluation, ATS PDFs, portal scans, tracking | Local markdown, YAML, TSV (`cv.md`, `data/applications.md`); no SQLite | **High**: plain files, AGENTS.md skill layout | [26][48] |
| feder-cr/AIHawk | 30.3k / AGPL-3.0 | Now a stealth-browser MCP server | n/a | **Low**: AGPL and project has pivoted | [28] |
| srbhr/Resume-Matcher | 28.9k / Apache-2.0 | Tailor resume to job description; ATS score in code | SQLite by default; Postgres optional | **High**: SQLite can be read directly | [27] |
| speedyapply/JobSpy | 4.6k / MIT | Scrapes LinkedIn, Indeed, Glassdoor and others | pandas to CSV or JSONL | **High**: natural feed into a local SQLite store | [29] |
| Poojasri06/career-gps | 1 star / not stated | Streamlit what-if simulation of skill gaps | No persistence | Demo only | [61] |

---

## 6. Cross-Dimension Insights

Three insights emerge only from the combination of dimensions:

1. **The career-ops installed-base is the distribution strategy.** `career-ops` reaches developers through installed CLI skills (Claude Code, Cursor, Windsurf) [49]. This is not a user acquisition funnel to replicate — it is a channel to plug into. A `career-ops`-compatible adapter interface turns 69k existing users into an addressable install base at zero CAC.

2. **The episodic-use problem and the wildcard are the same design problem.** Users stop when hired — but the GPS model only earns its keep by continuing after a hire: recalculating around the new job, adding it as a completed step, re-surfacing the far target. This is also when the wildcard is most useful: when the user has stable income and can consider a stretch move. The transition from "job search mode" to "career development mode" is not a retention trick — it is the core product proposition.

3. **Enterprise tools solve a structurally different problem.** Gloat, Fuel50, Workday, and SAP SuccessFactors serve employers, not employees. Their step catalogs (gigs, mentors, shadow roles) exist within one company's talent marketplace. The consumer gap they reveal — cost-scored non-job steps visible across all of life, not just one employer — is genuine. But their consolidation (Fuel50 acquired, Gloat restructuring) also shows the category is under financial stress.

---

## 7. Recommendations

Each recommendation is bound to the decision: "build a career path planner — does the market support it and where does it win?"

1. **Lead with the mechanism, not the metaphor.** *(Confidence: high [69][52][53][54][55])* Do not name the product "Career GPS". Define the product by three testable behaviors: a persistent destination; a window that shows only 1–3 steps; a recompute when a step is completed or life changes. Publish a visible recalculation log — no competitor shows one today.

2. **Ship as a plan-state companion to `career-ops`.** *(Confidence: high [48][49][26])* `career-ops` spreads through installed CLIs and has ~69k stars. Its plain-file data makes a simple adapter surface. Add adapters for Resume-Matcher's SQLite store and JobSpy's CSV output [27][29]. Forks of `career-ops` show that code alone is no moat [48]. The defensible assets are the plan format, the brand, and the community.

3. **Make the cost-scored, non-job step catalog the signature feature.** *(Confidence: high [53][62])* This is the clearest open gap: no tool found scores events, study trips, relocation or named networking targets against time, money and effort. Referrals and networking outperform mass applying [77]; the application arms race is devaluing "apply faster" [73][74]. Use O*NET or the ESCO Local API offline for gap measurement [30][31].

4. **Keep the wildcard, but frame it carefully.** *(Confidence: medium — user demand unconfirmed [72])* The research case is good: LLM advice narrows options [65]; skill-based recommendations helped mismatched job-seekers in an RCT [67]; a serendipity-aligned recommender improved hit rate and serendipity [66]. Do not claim "nobody recommends stretch moves" — Fuel50 and Gloat already market growth moves [64][62]. The difference is a **guaranteed 2+1 slot with a visible label, for individuals.** Validate demand through user interviews first.

5. **Use privacy as trust copy, not the headline.** *(Confidence: medium [75])* Privacy pain is latent. Pair "local, exportable, nothing sold" with no-lock-in pricing. Billing and cancellation are the top 1★ theme [70][71][81].

6. **Answer episodic use by design.** *(Confidence: medium — untested hypothesis [37][35])* Recalculate after a hire instead of ending the session. This turns a job-search tool into a career tool.

7. **Monetize like local-first precedents, if at all.** *(Confidence: high [50][51][7])* Keep the core free. Sell optional sync, backup or "publish my plan", or a supporter license. Obsidian and Home Assistant follow this model [50][51]. Rezi's $149 lifetime plan shows one-time pricing works in this market [7].

8. **Target the right market segment.** *(Confidence: high [48][41])* The target is developers already running local career tools — not the $5.34B coaching industry at large (that figure covers all coaching, not AI career guidance software [41]). No reputable sizing for the AI career guidance software market was found.

---

## 8. Open Questions

1. **Is event-triggered recalculation technically required, or is a "recalculate now" button sufficient?** The research found no user voice on this. User interviews needed.
2. **Can `career-ops` data alone bootstrap a step catalog, or does it need supplementary ontology (O*NET/ESCO) from day one?** Affects v1 scope.
3. **What is the ESCO data-download license?** The API license (EUPL 1.2) was confirmed; the data download was not [31].
4. **What are the GitHub last-commit dates for `career-ops`, Resume-Matcher, and JobSpy?** These were blocked during research [26][27][29].
5. **Does user demand exist for "next 1–3 steps" or wildcard steps?** No dated user statement found [72][77]. Needs primary research.
6. **What is the status of OpenAI's Jobs Platform and ChatGPT Jobs feature?** Both were announced but no launch confirmed [45][46].

---

## 9. Source Appendix

All 86 sources accessed 2026-11-13. `(stale)` marks items outside the brief's freshness window for their claim class.

| # | Source | Publisher | Published | Confidence |
|---|--------|-----------|-----------|------------|
| [1] | [Teal pricing](https://www.tealhq.com/pricing) | Teal | Undated | medium |
| [2] | [Best AI career coach tools](https://www.toolworthy.ai/blog/best-ai-career-coach-tools) | Toolworthy | 2026-09-15 | high |
| [3] | [Careerflow AI review](https://www.weekday.works/post/careerflow-ai-review) | Weekday | 2026-10-27 | high |
| [4] | [Huntr pricing](https://huntr.co/pricing) | Huntr | Undated | medium |
| [5] | [Kickresume pricing](https://www.kickresume.com/en/pricing/) | Kickresume | Undated | medium |
| [6] | [Online AI career coach](https://www.kickresume.com/en/online-ai-career-coach/) | Kickresume | Undated | medium |
| [7] | [Rezi pricing](https://www.rezi.ai/pricing) | Rezi | Undated | medium |
| [8] | [LinkedIn adds AI-powered job discovery tools](https://www.socialmediatoday.com/news/linkedin-adds-ai-powered-job-discovery-tools/747451/) | Social Media Today | 2025-05-07 (stale) | low |
| [9] | [LinkedIn 2026 AI changes](https://www.jobsistant.com/guides/linkedin-2026-ai-changes) | Jobsistant | 2026-09-18 | high |
| [10] | [With job applications up 30%, LinkedIn's new AI tool](https://www.forbes.com/sites/dougmelville/2026/10/22/with-job-applications-up-30-linkedins-new-ai-tool-may-unlock-your-next-chapter/) | Forbes | 2026-10-22 | high |
| [11] | [Indeed introduces Career Scout, Talent Scout](https://www.businesswire.com/news/home/20250910809034/en/Indeed-Introduces-New-Suite-of-Hiring-Products-Career-Scout-Talent-Scout-Premium-Sponsored-Jobs-and-Indeed-Connect) | Business Wire | 2025-09-10 (stale) | low |
| [12] | [Indeed launches Career Scout](https://workplacejournal.co.uk/2026/07/indeed-launches-career-scout-to-support-workers-seeking-career-change/) | Workplace Journal | 2026-07-21 | high |
| [13] | [Ladders homepage](https://www.theladders.com/) | Ladders | Undated | medium |
| [14] | [Business pricing packages](https://help.rocky.ai/rocky-for-creators/business-pricing-packages) | Rocky.ai | Undated | medium |
| [15] | [Final Round AI closes $6.88M seed](https://theaiinsider.tech/2025/02/03/final-round-ai-closes-6-88m-in-oversubscribed-seed-funding-to-transform-the-job-search-journey/) | The AI Insider | 2025-02-03 (stale) | low |
| [16] | [Indeed Sourcing Assistant release](https://www.businesswire.com/news/home/20260615884487/en/) | Business Wire | 2026-06-15 | high |
| [17] | [Gloat introduces Agentic HR](https://www.businesswire.com/news/home/20260331249744/en/Gloat-Introduces-Agentic-HR-The-End-of-Reactive-HR) | Business Wire | 2026-03-31 | high |
| [18] | [Gloat lays off 20% of workforce](https://en.globes.co.il/en/article-gloat-lays-off-20-of-workforce-1001536470) | Globes | 2026-03-02 | high |
| [19] | [Fuel50 launches Career Advisor Agent](https://natlawreview.com/press-releases/fuel50-launches-career-advisor-agent-bring-trusted-ai-career-guidance-flow) | NatLawReview (press release) | 2026-05-13 | high |
| [20] | [Phoenix Education Partners to acquire Fuel50](https://fuel50.com/press/phoenix-education-partners-to-acquire-fuel50-advancing-the-future-of-workforce-transformation) | Fuel50 | 2026-09-17 | high |
| [21] | [Multi-agent AI for talent acquisition](https://joshbersin.com/2026/07/multi-agent-ai-for-talent-acquisition-arrives-eightfold-paradox-maki-radancy-and-more/) | Josh Bersin | 2026-07-15 | high |
| [22] | [Eightfold transforms upskilling with Career Hub](https://trainingindustry.com/press-release/workforce-development/eightfold-transforms-upskilling-and-reskilling-with-career-hub-an-ai-powered-employee-centric-solution-that-aligns-employee-growth-with-business-strategy/) | Training Industry | 2021-02-10 (stale) | low |
| [23] | [Workday mobility agent](https://digidai.github.io/2026/10/09/workday-mobility-agent-internal-career-freeze/) | Gene Dai blog | 2026-10-09 | medium |
| [24] | [SAP SuccessFactors 1H 2026 release](https://www.sap.com/assetdetail/2026/04/ecd2572d-4b7f-0010-bca6-c68f7e60039b.html) | SAP | 2026-04 (stale) | low |
| [25] | [Guild Education](https://en.wikipedia.org/wiki/Guild_Education) | Wikipedia | Undated | medium |
| [26] | [santifer/career-ops](https://github.com/santifer/career-ops) | GitHub | Undated (last commit unverified) | medium |
| [27] | [srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) | GitHub | Undated | medium |
| [28] | [feder-cr/Jobs_Applier_AI_Agent_AIHawk](https://github.com/feder-cr/Jobs_Applier_AI_Agent_AIHawk) | GitHub | Undated | medium |
| [29] | [speedyapply/JobSpy](https://github.com/speedyapply/JobSpy) | GitHub | Undated | medium |
| [30] | [O*NET database license](https://www.onetcenter.org/license_db.html) | O*NET Resource Center | 2026-10-06 | high |
| [31] | [Use ESCO services: API](https://esco.ec.europa.eu/en/use-esco/use-esco-services-api) | European Commission | Undated | medium |
| [32] | [Lightcast Free API access](https://docs.lightcast.io/lightcast-api/docs/free-api-access) | Lightcast docs | Undated | medium |
| [33] | [AdaptJobRec / arXiv 2508.13423](https://arxiv.org/html/2508.13423) | arXiv (AAAI 2026) | ~2025-08 | high |
| [34] | [STEP: career path recommendation / arXiv 2607.11722](https://arxiv.org/html/2607.11722v1) | arXiv | ~2026-07 | high |
| [35] | [Job site Hired discusses winding down](https://feature.theinformation.com/articles/job-site-hired-once-valued-at-500-million-discusses-winding-down) | The Information | Unverified (paywalled) | low |
| [36] | [Karat acquires Triplebyte assessment product](https://www.businesswire.com/news/home/20230316005225/en) | Business Wire | 2023-03-16 | high |
| [37] | [Springshare acquires Pathrise](https://blog.springshare.com/springshare-newsroom/2025/10/springshare-acquires-pathrise) | Springshare | 2025-10-21 | high |
| [38] | [Shapr](https://en.wikipedia.org/wiki/Shapr) | Wikipedia | Undated | low |
| [39] | [CareerBuilder + Monster Chapter 11](https://www.ere.net/articles/careerbuilder-monster-initiates-chapter-11-is-selling-core-businesses) | ERE | Mid-2025 | high |
| [40] | [CareerBuilder + Monster cites AI competition](https://www.staffingindustry.com/news/global-daily-news/careerbuilder-monster-cites-hiring-slowdown-competition-from-ai) | Staffing Industry Analysts | Mid-2025 | high |
| [41] | [Coaching industry $5.34B revenue](https://coachingfederation.org/blog/coaching-industry-continues-global-growth-with-5-34-billion-usd-revenue-new-research-reveals/) | ICF | 2025-09-16 | high |
| [42] | [LinkedIn launched AI job coach](https://tech.yahoo.com/ai/articles/linkedin-just-launched-ai-job-153328000.html) | Yahoo Tech | 2023-11-02 (stale) | low |
| [43] | [Google's Career Dreamer](https://techcrunch.com/2025/02/19/googles-career-dreamer-uses-ai-to-help-you-explore-job-possibilities) | TechCrunch | 2025-02-19 (stale) | low |
| [44] | [Career Dreamer](https://grow.google/career-dreamer) | Grow with Google | Undated | medium |
| [45] | [OpenAI AI-powered hiring platform](https://techcrunch.com/2025/09/04/openai-announces-ai-powered-hiring-platform-to-take-on-linkedin) | TechCrunch | 2025-09-04 (stale) | low |
| [46] | [ChatGPT Jobs feature](https://www.careerflow.ai/blog/chatgpt-jobs-feature) | Careerflow blog | 2026-11-08 (competitor source) | low |
| [47] | [HR tech market 2025](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/02/hr-tech-market-2025) | S&P Global Market Intelligence | 2026-02-11 | high |
| [48] | [AI Pulse: job search agent crosses 69,000 stars](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-30-job-search-agent-crosses-69-000-stars) | Enterprise DNA | 2026-08-30 | high |
| [49] | [AI Pulse: career-ops rides installed CLI distribution](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-09-19-job-search-agent-rides-installed-cli-distribution) | Enterprise DNA | 2026-09-19 | high |
| [50] | [Obsidian commercial license discussion](https://news.ycombinator.com/item?id=43236879) | Hacker News | ~2025-02 | medium |
| [51] | [Big Tech ruined the cloud, so we're renaming ours](https://www.home-assistant.io/blog/2026/10/02/big-tech-ruined-the-cloud-so-were-renaming-ours/) | Home Assistant | 2026-10-02 | high |
| [52] | [LifeWork Career GPS](https://lifeworkgps.com/) | LifeWork | Undated (© 2026) | low (single-source) |
| [53] | [Career GPS: The Career Trajectory Engine](https://careergps.online/) | careergps.online | Undated (© 2026) | medium |
| [54] | [Grug: AI-powered Career GPS](https://apps.apple.com/app/id6743812745) | Apple App Store | Undated (© 2026) | medium |
| [55] | [Gap2Skill: AI-Powered Career GPS](https://www.gap2skill.com/) | Gap2Skill | Undated (© 2026) | medium |
| [56] | [Career Breakup – AI Job Coach (Path AI)](https://apps.apple.com/app/career-breakup-ai-job-coach/id6743049572) | Apple App Store | v1.7, 2026-07-03 | low (single-source) |
| [57] | [Traecta](https://peerlist.io/traecta) | Peerlist | Undated | low |
| [58] | [SmartRolePath AI career roadmaps](https://www.producthunt.com/posts/smartrolepath) | Product Hunt | ~2026-07 | medium |
| [59] | [Copilot Career Coach user guide](https://hr.uiowa.edu/sites/hr.uiowa.edu/files/2024-12/AICareerCoachUserGuide.pdf) | University of Iowa HR | ~2025-12 | medium |
| [60] | [CareerVillage AI Career Coach](https://aicareercoach.org/) | aicareercoach.org | Undated (© 2026) | medium |
| [61] | [Poojasri06/career-gps](https://github.com/Poojasri06/career-gps) | GitHub | Undated | low |
| [62] | [Talent Marketplace agent](https://gloat.com/product/talent-marketplace/) | Gloat | 2026-06-25 (updated) | medium |
| [63] | [Fuel50 Career Journeys PDF](https://fuel50.com/wp-content/uploads/2023/09/Career-Journeys.pdf) | Fuel50 | Undated | low |
| [64] | [Career pathing blog](https://fuel50.com/blog/career-pathing-why-leaders-need-ai-to-make-it-happen/) | Fuel50 | 2026-06-03 | low (single-source) |
| [65] | [What Should I Become? When LLMs Present a Slice of Opportunity as the Whole](https://ojs.aaai.org/index.php/AIES/article/download/43346/50906/47452) | AAAI AIES 2026 | 2026 | high |
| [66] | [SOLAR: serendipity-aligned LLM recommender](https://aclanthology.org/2025.findings-emnlp.237/) | ACL Anthology (EMNLP 2025) | 2025 | high |
| [67] | [Bächli, Lalive & Pellizzari RCT on skill-based recommendations](https://www.rfberlin.com/improving-job-matching-and-reemployment-through-ai-based-job-recommendations/) | RFBerlin | 2025-10-30 | high |
| [68] | [How I built CareerMind, an offline AI career mentor](https://dev.to/pooyan_razian/how-i-built-careermind-an-ai-career-mentor-that-runs-completely-offline-5h5a) | dev.to | "Jun 14" (year unclear) | low |
| [69] | [CAREERGPS trademark serial 99824417](https://www.markinton.com/trademarks/CAREERGPS-99824417) | Markinton | Filed 2026-05-14 | high |
| [70] | [Final Round AI reviews](https://uk.trustpilot.com/review/finalroundai.com) | Trustpilot | Reviews Feb–Jul 2026 | high |
| [71] | [Jobscan reviews](https://uk.trustpilot.com/review/www.jobscan.co) | Trustpilot | Reviews Jul–Oct 2026 | high |
| [72] | [AI job search tools: what Reddit says](https://aitoolsdiscovery.com/blog/ai-job-search-tools-reddit/) | AIToolDiscovery | 2026-11-02 | medium |
| [73] | [An AI trust crisis: only 8% of job seekers call it fair](https://www.greenhouse.com/blog/ai-trust-crisis-job-seekers) | Greenhouse | 2025-11-19 | high |
| [74] | [Greenhouse report: more applications, fewer recruiters](https://rectech.media/2026/05/greenhouse-reports-more-applications-fewer-recruiters/) | RecTech Media | 2026-05-09 | high |
| [75] | [Are job search platforms exploiting job seekers for their personal data?](https://incogni.com/blog/are-job-search-platforms-exploiting-job-seekers-for-their-personal-data/) | Incogni | 2026-06-03 | medium |
| [76] | [AI applicant report](https://www.resume-now.com/job-resources/job-search/ai-applicant-report) | Resume Now | 2025-03 (stale) | low |
| [77] | [Why AI should not be your only career coach](https://metaintro.com/articles/why-ai-should-not-be-your-only-career-coach) | Metaintro | 2026-07 (updated 2026-09) | high |
| [78] | [Track job applications and prep interviews with Notion and GPT-5-mini](https://n8n.io/workflows/4777-track-job-applications-and-prep-for-interviews-with-notion-and-gpt-4o-mini/) | n8n | Undated | medium |
| [79] | [Introducing new Microsoft 365 Copilot agents](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-new-microsoft-365-copilot-agents--research--analyst--and-more/4302865) | Microsoft Tech Community | 2025-11-18 | high |
| [80] | [AI career planning](https://www.pathwise.io/articles/ai-career-planning) | PathWise | 2026-10-02 | high |
| [81] | [How to cancel Kickresume and export resumes 2026](https://github.com/nicemak/how-to-cancel-kickresume-and-export-resumes) | GitHub | 2026 | medium |
| [82] | [CareerPulse: open source, self-hosted](https://careerpulse.io/) | CareerPulse | Undated | low |
| [83] | [Local AI job application framework built on Claude Code](https://aitoolly.com/local-ai-job-application-framework-built-on-claude-code/) | aitoolly | 2026-10-19 | medium |
| [84] | [A quarter of Gen Zers followed ChatGPT career advice](https://finance.yahoo.com/news/quarter-gen-zers-followed-chatgpt-162800512.html) | Yahoo (Fortune) | 2025-08 (stale) | low |
| [85] | Greenhouse CEO calls it a "doom loop" (fetch failed) | Benzinga | 2026-07 | low |
| [86] | [Notion job application tracker template](https://designedbylinda.gumroad.com/l/job-application-tracker-notion-template) | Gumroad seller | Undated | low |

---

## 10. Staleness Map

Computed from the market research freshness windows: pricing & features ≤3 months · traction ≤6 months · sentiment ≤12 months · taxonomy ≤24 months.

| Claim | Class | Published | Re-check By | Status |
|-------|-------|-----------|-------------|--------|
| Pricing across all tools accessed 2026-11-13 | pricing | 2026-11-13 | **2027-02-13** | ✓ Current |
| Careerflow pricing (Toolworthy review) | pricing | 2026-10-27 | **2027-01-27** | ✓ Current |
| USPTO CAREERGPS trademark filing | traction | 2026-05-14 | **2026-11-14** | ⚠️ Re-check tomorrow — may have advanced |
| career-ops, Resume-Matcher, JobSpy star counts | traction | 2026-11-13 | **2027-05-13** | ✓ Current |
| Fuel50 acquisition completion | traction | 2026-09-17 | **2027-03-17** | ✓ Current |
| Gloat layoffs and Agentic HR pivot | traction | 2026-03-31 | ~~2026-09-30~~ | ⚠️ **Stale** — check for Loomra product updates |
| Indeed Career Scout UK feature set | features | 2026-07-21 | ~~2026-10-21~~ | ⚠️ **Stale** — features may have expanded |
| AdaptJobRec research (AAAI 2026) | taxonomy | 2025-08 | **2027-08** | ✓ Current |
| O*NET 31.0 Database | taxonomy | 2026-10-06 | **2028-10-06** | ✓ Current |
| LLM echo-chamber study (AAAI AIES 2026) | taxonomy | 2026-01 | **2028-01** | ✓ Current |
| User sentiment (Trustpilot, Reddit aggregator) | sentiment | 2026-09–11 | **2027-09** | ✓ Current |

> **Earliest mandatory re-check: 2026-11-14** — USPTO CAREERGPS trademark status.  
> **Next batch re-check: by 2027-01-27** — Careerflow pricing (Toolworthy source).
