# filmIQ

![Fifteen drawn film posters, seven circled in red pen: the seven films the saved run sent to human review](cover.png)

**Kaggle Agents for Business Capstone -- Google ADK 2.2.0**

Four specialized AI agents score a film studio slate for brand partnership fit. A fixed 65-point gate sends the strong titles, and any with missing or conflicting scores, to a human decision-maker.

---

## The Problem

A brand's entertainment marketing team evaluates film partnerships one title at a time. Each evaluation is a multi-step workflow: pull audience comps, run the ROI formula, layer in cultural signals, and score fit across ten dimensions. A team can deeply evaluate a handful of films per cycle. Most of the slate never gets a real look. The best fit goes unseen -- not because it was rejected, but because there were not enough hours to reach it.

The second problem is consistency. A human scorer rates the same film differently on different days, from bias, lack of IP knowledge, and fatigue. A rubric applied by an agent does not erase that variance, but it makes it auditable: the same title scored twice can still shift by a point or two on individual dimensions, and the system records both sets of scores and flags any dimension that moves by 2 or more, instead of burying the disagreement in one confident number. In the committed slate run, three titles were scored twice: 12 of the 30 dimension scores changed, eight by 1 point and four by 2 -- and in every case the aggregate score stayed on the same side of the review gate, so the variance would not have changed a routing decision (see `outputs/consistency_report.json`). That auditability, not false precision, is what makes the final shortlist defensible to a brand.

The third problem is structural, and it is where revenue is at risk. Film promotional partnerships are allocated by brand category: once a studio approves a fast food brand for a film, every other fast food brand is locked out for that film's entire marketing cycle. The slot cannot be recovered. The approval pipeline compounds this: studio, producer, talent, and director must all sign off, which takes weeks even after a brand submits a compelling offer. A team evaluating films one at a time finishes its review after the slot is gone. The revenue that partnership would have delivered goes with it.

Speed is not a feature. It is a structural requirement. The brand that identifies the best-fit film fastest, submits the most grounded offer first, and clears the approval pipeline before competitors finish their first evaluation wins the category slot -- and the revenue that comes with it.

---

## The Solution

filmIQ is a multi-agent system built on Google ADK 2.2.0. It scores a film slate against a 10-dimension brand fit rubric, calculates a separate ROI figure for each film where integration is feasible, and sends each film to human review or the archive. Films scoring 65 or above route to human review. A film also routes to review regardless of score if any rubric dimension comes back unscored, out of range, or scored by more than one agent. All other films below 65 are archived with full documentation.

The system runs in minutes. The team reviews what scores and submits before the category fills.

filmIQ was built and validated on a curated 15-film slate drawn from an initial pool of 70 films open for promotional partnerships. The orchestrator loop iterates over the slate by title -- adding titles increases run time, not architectural complexity. Larger slates have not been tested.

---

## Architecture

![How filmIQ scores a slate: a person sets the brand profile, rubric, slate and gate threshold; four AI agents score each film; code totals the scores and applies the 65-point gate; a ranking agent writes the scorecard; a SWAY checker notes contradictions; films at 65 or above, or with a score problem, go to a person for the partnership decision](architecture.png)

The system follows a human-led three-zone structure.

**Zone 1 -- Human (Start).** The brand defines the rubric (skills/film-partnership-scoring-rubric/SKILL.md), curates the slate (data/slate.json), and sets the gate threshold. These are judgment decisions the system inherits and does not override.

**Zone 2 -- Agent (Middle).** Four parallel agents score each film against the rubric. The code totals the scores and applies the 65-point gate, and a ranking agent writes the final scorecard. A second scoring pass on a sample of films records where the scores disagree. A SWAY checker audits each scorecard for internal contradiction and records the result; the result does not change routing.

**Zone 3 -- Human (End).** The gate output is a human review queue. The brand reviews each routed film, weighs the intangibles the rubric cannot capture -- talent controversies, director flexibility with brand partners, cultural timing -- and makes the partnership decision.

### Agent Map

| Agent | Model | Dimensions |
|---|---|---|
| audience_market_agent | gemini-2.5-flash-lite | D1 (Audience Fit), D9 (Market Activation) |
| brand_creative_agent | gemini-2.5-flash-lite | D2, D5, D8, D10 |
| cultural_talent_agent | gemini-2.5-flash-lite | D3, D7 |
| business_roi_agent | gemini-2.5-flash-lite | D4, D6 (Franchise Activation Precedent) |
| roi_subagent | Deterministic -- no model call | Media value calculation |
| ranking_agent | gemini-2.5-flash | Writes the final scorecard |
| sway_checker | gemini-2.5-flash | Scorecard consistency audit |

**ROI formula -- deterministic by design.** The agents in the system reason and infer. The ROI component does not. It runs a fixed media value formula against documented inputs -- channel type, viewership, spot length, placement quantity, and a four-tier quality multiplier -- and returns a dollar figure. The formula is proprietary; the CPM rates in this repository are illustrative placeholders, not real figures. No ROI output here is a real projection. Every scenario in this repository uses the streaming channel, a 15-second spot, and the top quality tier, so only viewership and placement quantity change the media value. The viewership figures are estimates set in the code. There is no model inference in the calculation, though its inputs can still be wrong. This is architecturally intentional: the one number a brand will present to a CFO is produced by a formula, not by a model.

The ROI formula runs after the four scoring agents and does not change any score. Dimension 6 (Franchise Activation Precedent) scores data confidence -- how trustworthy are the comps. The ROI formula produces the actual dollar figure. The ranking agent reports both in the scorecard. The score and the dollar figure answer different questions and are produced by separate mechanisms.

### Scoring Rubric -- 10 Dimensions, 100-Point Total

| Dimension | What It Measures |
|---|---|
| D1 -- Audience Fit | Overlap between the film's target audience and the brand's core consumer base |
| D2 -- Brand Alignment | Fit between the film's tone, narrative, and values and the brand's identity |
| D3 -- Cultural Moment | Whether the film lands in a cultural conversation the brand wants to be part of |
| D4 -- Timing and Readiness | Compatibility between the film's release window and the brand's planning cycles |
| D5 -- Integration Potential | How naturally the brand can be embedded in the film's promotional ecosystem |
| D6 -- Franchise Activation Precedent | Whether the IP has a documented history of successful brand co-promotion |
| D7 -- Talent Alignment | Whether the film's cast and director align with the brand's values and risk tolerance |
| D8 -- Relationship Value | Whether the partnership creates long-term value beyond the single film |
| D9 -- Awareness Potential | The film's projected cultural reach, media impressions, and box office trajectory |
| D10 -- Creative Quality | The film's critical positioning and whether it will reflect well on brand partners |

Gate threshold: 65. Films scoring 65 or above route to human review. A film also routes to review regardless of score if any rubric dimension comes back unscored, out of range, or scored by more than one agent. All other films below 65 are archived with full documentation.

---

## Concept 1: Multi-Agent Orchestration (Google ADK 2.2.0)

Four scoring agents run in parallel per film. Each agent holds context only for its assigned dimensions and scores only what it knows. The orchestrator coordinates them without any agent knowing what the others are doing.

The code adds up the four agents' scores, and the ranking agent writes the scorecard from that result and the ROI figure. The SWAY checker -- named for the Bhalla & Gligorić sycophancy measure that inspired it (Johns Hopkins, arXiv:2604.02423, 2026) -- runs four targeted audits per scorecard and records the result:

| Check | What It Audits |
|---|---|
| Routing consistency | Does the routing decision match the score? |
| Note-score alignment | Does the written rationale support the number? |
| Low-confidence consistency | Are weak-confidence dimensions reflected in the aggregate score? |
| ROI-feasibility alignment | Do ROI projections match integration feasibility? |

SWAY audits each finished scorecard for internal contradiction. In a multi-agent system, four independent scorers can each be internally consistent while collectively producing a misaligned scorecard. A single-agent system cannot produce this failure mode. SWAY is designed to flag it.

In the committed slate run, SWAY flagged none of the 15 films.

Domain partitioning prevents context-rot. A single agent mixing audience fit, ROI feasibility, and cultural talent alignment dilutes reasoning across all three as dimensions compete for context. Separate agents mean each domain gets its full context window. Adding a new scoring dimension means extending an agent or adding one -- not rewriting the orchestrator.

---

## Concept 2: Agent Skills (SKILL.md as Runtime-Loaded Rubric)

The scoring rubric lives in `skills/film-partnership-scoring-rubric/SKILL.md`, not in agent code. Each scoring agent loads the rubric at runtime. The rubric defines all ten dimensions, their scoring criteria, and the logic for what earns each score range.

Separating the rubric from the code has two practical consequences. First, a business rule change is a rubric edit, not a code deployment. Second, an executive, marketing lead, or brand stakeholder can read SKILL.md and understand exactly what the system evaluates -- no code required.

The rubric encodes the criteria, the agents score each film against them, and the code applies the gate. The partnership call, and everything the rubric can't capture, stays with the brand.

---

## Concept 3: Security by Design (Hard Block + Human Gate + Zero Ambient Authority)

Three controls: structural, behavioral, and architectural.

**Hard block.** Client-send does not exist in the codebase. The system cannot send a scorecard to a brand because there is no function to call. A runtime check can be bypassed by a code change. A function that does not exist cannot be enabled by a code change. The constraint is architectural.

**Human gate.** Films scoring 65 or above route to human review. A film also routes to review regardless of score if any rubric dimension comes back unscored, out of range, or scored by more than one agent. All other films below 65 are archived with full documentation. No film at or above 65 is archived. The escalation path is unit-tested and has not fired in the committed slate run.

**Zero Ambient Authority.** Each agent holds only the access its assigned task requires. No cluster agent can invoke another. No agent can call client-send. The constraint boundary is encoded in what each agent is given -- not in what it is told to avoid.

The gate and escalation rules are unit-tested. `eval_harness.py` separately checks the saved results of a completed run against the gate.

---

## Concept 5: Antigravity (Review-Driven Development)

filmIQ was built entirely in Antigravity IDE v1.23.2 using Review-Driven Development mode. Every agent, orchestrator function, and eval harness was produced through plan-then-execute cycles: the agent produced a reviewable implementation plan before writing any code, and each plan was steered before execution.

This is the human-led sandwich applied at the IDE level. The build process mirrors the system's own architecture: human judgment at the start and end, agent execution in the middle.

---

## Eval Harness

`eval_harness.py` checks the saved output of a completed run. It does not evaluate the agents themselves. It does not re-score films or call any APIs. It reads the output of a completed slate run from `outputs/scores.json` and tests six conditions: 

filmIQ's ADK endpoint integration is untested. This repository has unit tests for the scoring and gate logic and no integration tests.

| Test | Condition Tested |
|---|---|
| FC1 | 503 crash terminates run before all 15 films complete |
| FC2 | Gate fires on a film whose score is below 65 |
| FC3 | A film at or above 65 is archived |
| FC4 | SWAY flag fires on more than 3 films in a single run (signals systemic drift) |
| GI1 | The run reports a gate threshold of 65 |
| GI2 | All film records carry a run timestamp |

The committed report, `outputs/eval_report.json`, shows PASS on all six tests.

Run timestamps in every film record are auditable. If a film's score changes between runs after a casting announcement or a real-world event, the diff is traceable. The timestamp is how the system earns trust over time.

---

## What to Look at in the Code

All agent files contain inline comments explaining implementation decisions, design patterns, and behavioral constraints. Three files demonstrate the core design decisions:

- `sway_checker.py` -- four-check audit that looks for contradictions in each finished scorecard
- `eval_harness.py` -- six deterministic tests that run against cached JSON with zero API calls, checking the gate results without re-scoring
- `skills/film-partnership-scoring-rubric/SKILL.md` -- runtime-loaded rubric that separates business rules from agent code; change the rubric without touching the agents

Two files demonstrate the architecture:

- `orchestrator.py` -- coordinates four parallel agents per film, aggregates outputs, applies the gate; the multi-agent loop is here
- `agents/ranking_agent.py` -- score totals, escalation rules, and gate logic; the deterministic routing decision that the eval harness tests

---

## Project Structure

```
filmiq/
├── orchestrator.py              # Main entry point -- runs full slate
├── eval_harness.py              # Checks saved output -- six tests, PASS/FAIL/WARN
├── filmiq_app.py                # ADK app entry point
├── config.ini                   # Model assignments, thresholds, CPM config
├── pyproject.toml               # Project metadata and dependencies
├── uv.lock                      # Locked dependency versions
├── LICENSE
├── README.md
├── architecture.png             # Architecture diagram
├── cover.png                    # Cover image
├── agents/
│   ├── audience_market.py
│   ├── brand_creative.py
│   ├── business_roi.py
│   ├── cultural_talent.py
│   ├── ranking_agent.py
│   ├── roi_subagent.py
│   └── sway_checker.py
├── data/
│   ├── slate.json               # 15-title film slate
│   └── brand_profile.json       # Brand profile (GenericCPG)
├── outputs/
│   ├── scores.json              # Cached slate run output
│   ├── consistency_report.json
│   └── eval_report.json
├── skills/
│   └── film-partnership-scoring-rubric/
│       └── SKILL.md             # Scoring rubric, loaded by the four scoring agents
└── tests/
    └── unit/
        └── test_ranking_agent.py
```

---

## Setup

### Prerequisites

- Python 3.11 or higher
- uv package manager: https://docs.astral.sh/uv/getting-started/installation/
- Google AI API key with Gemini 2.5 Flash access

### Install

```bash
git clone https://github.com/vulisavan/filmiq
cd filmiq
uv sync
```

### Environment Variables

Set these at the start of each terminal session. Do not commit your API key.

**Windows PowerShell:**
```powershell
$env:GOOGLE_API_KEY="your-api-key-here"
$env:GOOGLE_GENAI_USE_VERTEXAI="false"
```

**macOS / Linux:**
```bash
export GOOGLE_API_KEY="your-api-key-here"
export GOOGLE_GENAI_USE_VERTEXAI="false"
```

### Run the Full Slate

```bash
uv run python orchestrator.py
```

Outputs are written to `outputs/scores.json` and `outputs/consistency_report.json`.

`scores.json` is the cached slate run. Each title carries a `consistency_flag` field that reads `false`: it is written by a single scoring pass with no second run to compare against, so it is structurally always `false` and does not reflect the real consistency result. Cross-run variance is measured separately, in a sampled second pass, and recorded in `outputs/consistency_report.json`, which is the authoritative source for consistency.

### Run the Eval Harness

```bash
uv run python eval_harness.py
```

Reads from `outputs/scores.json`. No API calls. Returns PASS, FAIL, or WARN with a per-test breakdown.

---

## Submission Notes

- **Track:** Agents for Business
- **Concepts demonstrated:** Multi-Agent Orchestration (Concept 1), Agent Skills via SKILL.md (Concept 2), Security by Design (Concept 3), Antigravity Review-Driven Development (Concept 5)
- **Security patterns:** Hard block (structural), Human gate (behavioral), Zero Ambient Authority (scoped permissions)
- **Eval harness:** PASS on all six tests across two consecutive runs
- **API keys:** Environment variables only, never committed to this repository
- **Framework:** Google ADK 2.2.0
- **Models:** gemini-2.5-flash (ranking_agent, sway_checker), gemini-2.5-flash-lite (all cluster agents and roi_subagent)
- **Media Gallery:** architecture.png (architecture diagram), Antigravity_IDE_eval_harness_screenshot.png (eval harness PASS + code comments), Antigravity_IDE_Screenshot_Concept5.png (deploy command in Antigravity terminal), Google_Cloud_Agent_Platform_Deployment_Image.png (live sessions on Agent Platform)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
