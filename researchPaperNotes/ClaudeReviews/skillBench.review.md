# Review: SkillsBench paper notes (skillBench.md)

Source: arXiv 2602.12670 (v4, Jun 2026), "SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks". Main text and Appendices A–D checked verbatim; Appendix F.4, Table 8 and Appendix K not read in full (relied on the §6 passages that cite them).

## Critical Corrections

- **High: self-generated Skills.** Notes say → three reasons Skills generated with "/create-skills" hurt performance. Paper says → it was "Anthropic's official skill-creator," used by the agent itself, run only as a diagnostic on 3 configurations (App. D.6). Pass rates dropped 8.1–11.5 pp (Table 6). The audit names **four** mechanisms (D.6.1):
  1. Packs go unused: "10 of 12 audited trajectories never list, read, or mention the generated skills."
  2. In Claude Code, writing the Skill displaces task work in the shared context.
  3. Packs that are used lock in confident errors (e.g. a 1000× unit-conversion bug).
  4. Task-specific packs were the clearest **win**, not a cause of harm (fix-visual-stability: 1.0 vs 0.0) — leakage: "an answer key for this instance rather than reusable procedure."
- **Medium: compact vs. verbose.** Notes say → compact, focused docs beat verbose ones. Paper says → **standard** Skills did best (+21.5 pp), ahead of compact (+19.0) and detailed (+14.5); comprehensive was flat (+0.7). By count, 2–3 Skills gave +19.0 and 4+ gave +10.1 (§5, Finding 6). The verifier-facing point is a separate finding in §6.
- **Medium: smaller vs. larger model.** Notes say → a smaller model with Skills matches a larger one without. Paper says → "MiniMax M2.7 with Skills (34.9%) exceeds stronger no-Skills baselines such as OpenHands + GLM 5.1 (32.7%)…" (Finding 6). The comparison is to *stronger* baselines; no parameter counts are given.
- **Medium: Skills don't always help.** Notes say → Skills improved success "in general." Paper says → all 18 configurations improved (+4.1 to +25.7 pp; mean 33.9% → 50.5%, +16.6 pp, Table 2), but 13 of 87 tasks regressed; §5.1.3 names three failure patterns.
- **Medium: who wrote the Skills.** Notes say → "expert authored." Paper says → contributors wrote them "from public repositories or prior domain experience" (§3), selected from the top quality quartile (≥9/12, App. A.4). "Production tasks" could not be confirmed as the paper's wording.
- **Low: domain explanation.** Direction is right (Natural Science +28.8 pp, Software Engineering +11.6), but the smallest gain was Math & OR (+9.7) (Table 3). The pretraining explanation is the authors' interpretation, not tested (Finding 5).
- **Low: title and affiliation.** Title is **"SkillsBench: … How Well Agent Skills Work …"**. BenchFlow is the first-listed of 36 affiliations and also the framework name, not a publisher; the paper is an arXiv preprint.
- **Low: CPU/OS/application analogy.** Not stated in the text; it comes from the stacked diagram in Fig. 1.
- **Low: "pair-controlled."** Paper calls it **paired** evaluation (§4). Extension to retrieval pipelines, memory stores and scaffolding is claimed but untested (§1).
- **Low: typos.** "Skills Works"→"Work", "experts authored"→"expert-authored", "concrete procedural"→"concrete procedures", "documentations"→"documentation", "domains which model is less trained"→"domains where the model is less trained", escaped link `https\:`.

## Missing Nuance

- **Setup (§4, D.1):** 4 harnesses (OpenHands, Gemini CLI, Claude Code, Codex CLI), 18 configurations (15 on OpenHands); 3 trials per task at temperature 0; Docker containers; pytest verifier with pass/fail reward.
- **Difficulty (Fig. 4):** Core (<1 h, 6), Extended (1–4 h, 53), Extreme (>4 h, 28), by human-specialist time.
- **Curation (§3):** 87 tasks accepted of 400 submissions; four automated gates, including a leakage gate rejecting task-specific filenames, magic numbers or oracle commands in Skills.
- **Metrics (Eq. 1):** task-macro pass rate; normalized gain g = (pass_skill − pass_vanilla)/(1 − pass_vanilla); mean g = 25.5%.
- **Harness matters (Finding 3):** Opus 4.7 61.2% in Claude Code vs 53.1% in OpenHands. Finding 4: Skill discovery usually isn't the bottleneck, but high invocation doesn't guarantee success.
- **Limitations (§6.1, A.4, D.3):** "more context" confound with no length-matched control; high-quality Skills make this "an optimistic scenario"; Claude models trained on the Agent Skills spec; terminal-only tasks.
- **Quote locations:** both quotes are in **§6** ("Implications for Skill authoring", "Skills close procedural gaps"); the first cites F.4.

## Refined Notes

# SkillsBench paper notes

Paper link: https://arxiv.org/abs/2602.12670
**Paper title**: SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks
Affiliation: BenchFlow (lead) + 35 others incl. UC Berkeley, Stanford, CMU (arXiv preprint)

Benchmarks whether Skills (procedural-knowledge packages) improve agent task success, and when they help or hurt.

**Benchmark (§3):** 87 tasks (accepted from 400 submissions) across 8 domains; difficulty by human-specialist time: Core <1h (6), Extended 1–4h (53), Extreme >4h (28). Skills are contributor-written (from public repos or domain experience) and drawn from the top quality quartile. Four automated gates before human review, including a Skill-to-solution leakage check.

**Setup (§4):** 18 model–harness configs (OpenHands, Gemini CLI, Claude Code, Codex CLI); no-Skills vs curated Skills, 3 trials each, temperature 0; Docker containers, deterministic pytest verifier, oracle solution per task. Paired deltas per (config, task); normalized gain g = (pass_skill − pass_vanilla)/(1 − pass_vanilla).

The noticeable results:

1. Skills helped every config (+4.1 to +25.7 pp; mean 33.9% → 50.5%, +16.6 pp, g = 25.5%), but 13/87 tasks regressed (§5.1.3). Harness matters: Opus 4.7 scored 61.2% in Claude Code vs 53.1% in OpenHands.
2. Skills can substitute for capability: MiniMax M2.7 + Skills (34.9%) beats stronger no-Skills baselines like GLM 5.1 (32.7%).
3. **Focused beats exhaustive:** 2–3 Skills best (+19.0 pp) vs 4+ (+10.1); standard (+21.5) and compact (+19.0) beat detailed (+14.5) and comprehensive (+0.7). Write for verifier-facing details the agent can't infer, not for completeness (§6).
4. Domain gains track presumed pretraining coverage (authors' interpretation, Table 3): Natural Science +28.8 pp, Software Eng +11.6, Math & OR +9.7.
5. Self-generated Skills (Anthropic's skill-creator; diagnostic on 3 configs, App. D.6) dropped pass rates 8–12 pp. Audit: packs often go unused (10/12 trajectories), authoring displaces task work, consumed packs lock in confident errors; the only clear win was leakage (a task-specific "answer key").

**Limitations (§6.1):** a "more context" confound (no length-matched control); curated high-quality Skills are an optimistic scenario; Claude was trained on the Skills spec; terminal tasks only.

BenchFlow (the harness) is open-sourced with trajectories. The paired protocol is claimed to extend to other augmentations (retrieval, memory, scaffolding), but this is untested.

Analogy (Fig. 1 stack): Model → CPU, Agent Harness → OS, Skill → Application

Quotes (§6):
*Trajectory audit on the 10 highest-∆ tasks (Appendix F.4) yields five recurring patterns: executable scripts with calibrated defaults, canonical data sources and parsing quirks, verifier-facing file-format constraints, algorithmic invariants, and task-specific description: frontmatter for first-scan matching*

*Skills are most helpful when success depends on concrete procedures and verifier-facing details (steps, constraints, sanity checks), rather than broad conceptual knowledge. Gains are largest for specialized workflows or brittle formats, and smaller or negative when models already have strong priors or the Skill adds overhead.*
