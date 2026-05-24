# CLAUDE.md

Orientation for Claude agents working in this directory. `DEV_NOTES.md` is the chronological change log; this file is the stable guide. Read both before non-trivial edits.

## What this paper is

A SAGE-template thesis paper by Bimantoro Widyadana (Universitas Indonesia) proposing **Pwn-Agent**: a three-stage multi-agent pipeline for solving pwn-category CTF challenges, built on the CAI (Cybersecurity AI) framework with IDA Pro MCP and GDB MCP.

Current title: *Towards an Autonomous Pwn Solver: Integrating an LLM Harness with Decompilers and Debuggers*

The implementation is complete. The **experimental results section is NOT YET WRITTEN** — the author will add it later. Treat the evaluation section as a planned-strategy artifact, not a results report. **Never claim experimental outcomes that have not been measured.**

Scope (explicit delimitation, do not expand without author approval):
- Linux ELF amd64 pwn CTF challenges only
- Reproducible local flag retrieval
- Out of scope: remote-only, non-ELF, non-amd64, real-world exploitation

## The argument spine (preserve under any edit)

Central claim: pwn solving has **three distinct evidence standards** that should not be merged inside one long agent conversation:

1. Decompilation must preserve program semantics (Stage 1)
2. Vulnerability analysis ties claims to specific functions, active mitigations (NX/PIE/RELRO/canary/seccomp), and available exploitation primitives (Stage 2)
3. Exploitation is judged by runtime evidence on the payload under test (Stage 3)

Three contribution slogans (always italicized in LaTeX, never paraphrased):
- `\textit{readability-first}`
- `\textit{context-separated}`
- `\textit{artifact-mediated}`

**Multi-agent defense is a load-bearing nuance — do not mis-frame.** The argument is NOT "more agents > one agent." It IS: for this task, restricted tool surfaces + short stage contexts + Pydantic-validated handoffs + per-stage system prompts give failure localization and reduce error compounding. `tran_single_2026` is cited *against ourselves* to show we understand the distinction.

## File structure

- `thesis.tex` — main entry (SAGE class, English locale)
- `tex/00-abstract.tex` … `tex/07-kesimpulan.tex` — section files. **Indonesian filenames preserved from before translation; do not rename.**
- `tex/frontmatter.tex` — title, author, affiliation
- `tex/credits.tex` — included but commented out in `thesis.tex` (template boilerplate)
- `refs.bib` — bibliography (53 entries)
- `sagej.cls`, `SageH.bst`, `SageV.bst`, `Sage_LaTeX_Guidelines.*` — SAGE template files. **Do not modify.**
- `fig/fig1.eps` — unused SAGE boilerplate; not referenced anywhere. All actual figures are TikZ.
- `DEV_NOTES.md` — author's chronological change log
- `build/` — `latexmk` output, regenerable

## Preservation invariants (never break)

Preserve verbatim:
- All BibTeX keys
- All `\label{}` and `\ref{}` (including Indonesian-named labels like `sec:evaluasi`)
- All artifact filenames: `re_manifest.json`, `callgraph_user_defined.json`, `function_semantics.json`, `decompilation/*.c`, `vulnerability_report.json`, `solve.py`, `exploit_report.json`, `writeup.md`, `flag_output.txt`
- All Pydantic schema names: `ReadabilityImprovementReport`, `VulnerabilityAttackChainReport`, `Stage3FinalResult`, `ExploitReport`
- All tool names: `run_readability_stage`, `run_vulnerability_analysis_stage`, `run_exploit_stage`, `validate_re_stage_output`, `probe_start`, `probe_interact`, `exploit_generate_scaffold`, `exploit_run`, `terminate_active_probe_session`
- All mitigation names: NX, PIE, RELRO, stack canary, seccomp
- The three contribution slogans
- The "planned, not claimed" framing of the evaluation section

## Writing style (derived from DEV_NOTES and the author's revision passes)

- **No "colon-led explanatory lists" in prose.** The author explicitly removed these. A single explanatory colon (`X: Y`) is fine; a colon followed by a comma-enumerated list reads mechanical.
- **Em dashes ≤2 per page paper-wide.** Current paper has 4 total across 14 pages. Don't add lightly.
- **US spelling throughout** (behavior, color, analyze, synthesize, organize, localization). Babel is set to English.
- **AI-tic phrases to avoid**: "delve into", "crucial", "it is important to note", "in this section, we will", "moreover", "furthermore", throat-clearing section openers. The paper has been scrubbed; don't reintroduce.
- **Italics policy**:
  - Italicize: `pwn` (genre/category), Capture the Flag (first use), Jeopardy, named techniques (plan-and-execute, stateful task tree, automatic exploit generation, Agent-Computer Interfaces, within-stage pivot), CAI pillar names (Agents, Tools, Handoffs, Patterns, Turns, Tracing, Guardrails), the three contribution slogans, mode names (Probe mode, Debug mode, Exploit-run mode), agent names on first mention
  - Plain: binary, runtime, debugger, debugging, payload, leak, primitive, exploit, crash, prompt, pseudocode, breakpoint, backtrace, stack canary, seccomp, NX/PIE/RELRO, thunk, gadget, writeup, system prompt, large language model, benchmark, open-source, flag
- **Author voice**: single-author paper; use "We propose" or "This work" rather than "I propose."
- **Hedging is deliberate.** Phrases like "as reported", "by analogy", "under a narrow interpretation", "remains unpublished" are epistemic markers placed on purpose. Preserve them.

## Bibliography — spine citations

53 entries, 51 cited. The argumentative spine:

**Workflow grounding (Section 02 + Intro + Design Principles):**
- `votipka_observational_2020` — three-phase RE model (overview / sub-component scanning / focused experimentation), static-then-dynamic. **The single closest citation to Pwn-Agent's design.** Cited in 01, 02, 04.
- `mantovani_remind_2022` — quantitative expert-vs-novice RE behavior.
- `mattei_struggles_2025` — six-step pwn decomposition. **Studies BEGINNERS, not experts.** Do NOT cite for expert-practice claims; use only for "phases have empirically distinct difficulty profiles."
- `ceccato_protected_2017` — four-activity model under protected binaries; closest analogue to mitigation-aware exploitation.

**Multi-agent defense (Section 02 Agent Architecture + 03 + 04):**
- `kim_scaling_agent_systems_2026` — general "coordination structure must match task structure" principle.
- `liu_lost_2024` — long-context degradation (TACL); textbook cite for short focused contexts.
- `shi_distracted_2023` — irrelevant-context distractor effect.
- `wu_autogen_2024` — same-model multi-role beats single-role on coding (empirical anchor).
- `tran_single_2026` — **DEFENSIVE citation** against multi-agent. Cited against ourselves to redirect the defense to the four specific mechanisms (tool restriction, context separation, schema handoffs, focused prompts).
- `khattab_dspy_2024` — typed/declarative LLM pipelines.
- `pan_natural_language_harnesses_2026` — defines "harness" as a research object; matched verbatim by 03's harness paragraph.
- `arora_masai_2024`, `hong_metagpt_2024` — modular SE design-pattern analogues.

## Citation discipline (iron rules)

1. **Every new citation must be verified via arXiv / DOI / venue website BEFORE adding to `refs.bib`.** Fabrication risk is real and rises with recency. A reviewer catching a fake reference is a paper-killer.
2. **A paper you don't recognize is not evidence it's fake.** Web-fetch the arXiv/DOI/venue page first. (A previous agent flagged `kim_scaling_agent_systems_2026` and `pan_natural_language_harnesses_2026` as suspicious; both were real.)
3. Match the existing bib style: `@misc` with `howpublished` for venue-published arXiv preprints; `@inproceedings` for conferences; `@article` for journals.
4. Don't introduce citations into the abstract or conclusion — conventionally these don't carry new references.
5. After any edit, cross-check cited vs defined keys:
   ```
   grep -hoE '\\cite\{[^}]+\}' tex/*.tex | sed 's/.*{\(.*\)}/\1/' | tr ',' '\n' | sed 's/[[:space:]]//g' | sort -u > /tmp/cited.txt
   grep -oE '^@[a-z]+\{[^,]+,' refs.bib | sed -E 's/^@[a-z]+\{//;s/,$//' | sort -u > /tmp/bib.txt
   comm -23 /tmp/cited.txt /tmp/bib.txt  # should be empty
   ```

## Build and verification

Primary build:
```
latexmk -pdf -interaction=nonstopmode -halt-on-error thesis.tex
```

Post-edit health checks:
```
# Citation/reference resolution (must be empty)
grep -E "Warning.*(Citation|Reference|Label|undefined)" thesis.log

# Em-dash regression (paper-wide budget)
for f in tex/*.tex; do echo "$f: $(grep -o '\-\-\-' "$f" | wc -l)"; done

# AI-tic regression (must be empty)
grep -irE "\b(delve into|delves into|crucial|it is important to note|moreover|furthermore)\b" tex/*.tex
```

First build after switching machines may need `latexmk -C` to clear stale aux files.

## Process patterns for the next agent

1. **Read `DEV_NOTES.md` before non-trivial prose changes.** Many phrasings exist for documented reasons (colon avoidance, "reported scope" hedging, deliberate split of theory into Related Work, etc.).
2. **Verify before alarming.** A recent paper or unfamiliar author is not evidence of fabrication. Always web-fetch first.
3. **Don't claim absence of literature without searching.** "The literature is thin" is a search result, not a prior belief. If the user pushes back on such a claim, run the search — they're probably right.
4. **For deep research, spawn general-purpose subagents.** Use self-contained prompts that pre-load the existing bibliography (to prevent duplicate suggestions) and any leads you've already found. Session-limit crashes mid-task are possible; just re-launch after reset.
5. **"Propose, approve, commit" pattern for load-bearing prose.** Show the diff, get sign-off via `AskUserQuestion` with structured choices, then edit. The author has approved this pattern explicitly.
6. **Wire literature back to design decisions.** Citations sitting only in Related Work are dead weight. The pattern in this paper: each spine citation is referenced at multiple argument levels (early signpost in Intro, full treatment in Related Work, design defense in System Design). Don't break this chain when editing.
7. **Tight beats thorough.** The author values calibrated, direct responses over comprehensive ones.

## Known open items

- **Evaluation section** (`tex/05-strategi-evaluasi.tex`) is intentionally short and planned-not-claimed. Results will be added later. Do not write speculative results.
- **Two unused bib entries** (`silva_survey_2024` and one other) can stay or be removed at author discretion.
- **Indonesian label** `\label{sec:evaluasi}` is internal-only; safe to leave. Renaming requires updating the `\ref` in the Introduction.

## What not to do

- Don't write speculative experimental results
- Don't modify SAGE template files (`sagej.cls`, `*.bst`)
- Don't add citations to the abstract or conclusion
- Don't paraphrase the three contribution slogans
- Don't claim prior work has limitations beyond what its own paper reports (the existing text uses "as reported" hedging deliberately)
- Don't introduce em dashes liberally — budget is tight
- Don't run destructive git operations (`reset --hard`, `push --force`) without explicit approval
- Don't rename any artifact file, schema, tool, or LaTeX label — internal contracts depend on them
