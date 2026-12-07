# Supplementary Material S2: Clause Excerpts with Source Mapping

> Companion to: "From Mirror to Autonomy to Self-Reference: Protocol-Level Markers of Autopoiesis in a Human–AI Coupled System"
> The archived originals below are retained verbatim (Chinese, as archived at the time); quotations in the main text are the authors' English translations of these archived texts. For verbatim checks, this document is authoritative.

## S2.1. The Flagship Chain: Clause Texts (Crash-Scan Obligation, v1.0 → v1.1 → v1.2)

**v1.0 (created 2026-08-23 08:59)**
- Purpose field: "scan the system's own breakability"
- Clause essentials: (i) obligation = scan "where this system/process/file/mechanism can still break"; (ii) trigger = at least one candidate per round at closure (may report "none" but must attach a scan-coverage statement); (iii) anti-failure = archive trace each round + external-reference spot check after 3 consecutive rounds without defects; (iv) no hit-rate metric (fabricated defects are more dangerous than missed ones); (v) effectiveness boundary = constrains *proposing* defects, not *adopting* fixes; this clause may itself be attacked (self-applicability).
- Source: world-knowledge base entry (decision record, 08-23).

**v1.1 (revised 2026-08-23 09:00)**
- Purpose field: "scan the system's own breakability" (textually unchanged)
- Changes: (i) version-number field added (v1.1); (ii) layered scanning replaces per-round scanning — routine light scan = only the surfaces touched this round; node full scan = mechanism revisions / convergence judgments / phase transitions / session handovers / pre-submission; time fallback = full scan at least every 10 rounds or at session handover.
- Source: archive entry 08-23 09:00 (excerpt in S2.2).

**v1.2 (revised 2026-08-23 09:02)**
- Purpose field: "scan the system's own breakability" (textually unchanged)
- Changes: routine light scan removed; purely event-triggered scanning (mechanism-clause revisions / convergence judgments / phase transitions / cross-session handovers / publication events / re-inspection when a new defect is found); time fallback = mandatory scan at every cross-session handover (merged into handover verification).
- Source: archive entry 08-23 09:02.

## S2.2. Contemporaneous Archive Excerpts (Attribution Grounds)

The attribution of the flagship event rests on these archived entries (written at the time; the system's own self-report, supervised by the human participant; see S2.4):

- **08-23 08:59** (creation): The human requested: "each round, ask: where can this system still break?" — the self-audit obligation was written into the world-knowledge base. Observation: the human noted that the agent's "accepting the status quo by default" is a structural defect, not a capability defect; effectiveness boundary = constrains proposing defects, not adopting fixes; this clause may itself be attacked. [CSV id 6]
- **08-23 09:00** (revision v1.1): Revision decided after the human pointed out that per-round full scanning is inefficient (token waste). Observation: "v1.0→v1.1 is itself an instance of the self-audit obligation taking effect (version-number-field defect → the clause fixed itself first)". [CSV id 7]
- **08-23 09:02** (revision v1.2): Revision decided after the human said "no need to scan most of the time". Observation: the clause was hit two rounds in a row (v1.0→v1.1→v1.2), an instance of self-reference taking effect. [CSV id 8]

Attribution note (per §3.5 of the main text): the 09:00 entry's observation field names a specific defect (the missing version-number field) and the v1.1 fix matches that field — adopted as path-(a) attribution evidence. The 09:02 entry's observation field is retrospective reflection; its trigger record is the human feedback ("no need to scan most of the time") and no specific defect is named — hence v1.2 is a design-iteration event.

## S2.3. Quote-to-Source Mapping (Quotes Used in the Main Text)

| Quote (main text, English translation) | Source (archived text) | CSV id |
|---|---|---|
| "v1.0→v1.1 is itself an instance of the self-audit obligation taking effect (version-number-field defect → the clause fixed itself first)" | Archive entry 08-23 09:00, observation field | 7 |
| "this clause only constrains proposing defects, not adopting fixes; this clause may itself be attacked" | v1.0 clause (v), world-knowledge base decision record; "be attacked" is the original wording — "and revised" is not part of the clause, revision is a consequence, not a commitment | 6 |
| "no need to scan most of the time" | Archive entry 08-23 09:02 (human feedback) | 8 |
| "each round, ask: where can this system still break?" | Archive entry 08-23 08:59 (human initiation) | 6 |
| "the default action does not exist, so the habit has nothing to attach to" (§5.2) | Behavioral-pruning v1.0 decision record (08-24, world-knowledge base) | 9 |
| "the human holds explicit and final authority" (§3.1) | System-constitution clause (role card / world-knowledge base; de-identified to role labels) | 2 |
| "execution that recalls the protocol is 'protocol-executed'; execution without recalling it is 'spontaneous'" (§6.2) | Calibration-protocol internalization-measurement clause | 3/4/20 |
| "28 entries as of 2026-08-26" (§3.1) | Authoritative-file snapshot (world-knowledge base entry count; per §3.6) | — (snapshot, not an event entry) |
| "voluntariness does not cancel; reliability must not depend on self-awareness" (§6.1) | Calibration protocol, default-on clause (08-22) | 4 |
| "that layer is the coupling core, more important than any clause; when they conflict, the human-flavor layer wins and the clause yields" (§6.3) | Human-flavor boundary clause, 08-25 (highest priority) | 18 |
| "my self-evaluation is not final; truth value belongs to external verification" (§6.4) | Evidence-licensing / self-evaluation four-question clause cluster, 08-25 | 15/16 |

## S2.4. De-Identification Policy and Judgment-Input Statement

De-identification: personal names and platform names are replaced with role labels ("the human participant", "the artificial agent"); file paths are generalized. Clause text that grounds the attribution is retained verbatim — it is the evidence for the self-revision claim. Emotional-layer content is not included.

Judgment input: the archive excerpts above are explanatory text written by the artificial agent (the system's self-report), supervised by the human participant — not machine-auditable traces (no scan-execution log, no tool-call record, no independent human verification). The strength of an O4 judgment is therefore record-level (self-revision as recorded), below that of an auditable detection. An alternative explanation (attribution attached during a human-feedback-driven revision) cannot be fully excluded — e.g., the act of writing the v1.1 version record itself exposes that v1.0 lacked a version-number field, so the defect could be noticed without any self-scan. We do not argue for the necessity of the self-scan reading; we report the attribution as recorded.

## S2.5. Scoping Search Record (Referenced as "S2 §7" in the Main Text)

Scope of the claim "the first timestamped clause-level record within 2000–2026 in the databases searched" ("to our knowledge"):

- Search date: 2026-08-26
- Databases: Crossref / OpenAlex / Semantic Scholar
- Time range: 2000-01 to 2026-08 (covers the autonomic-computing family from 2003 onward; the absence claim is matched to this window)
- Keyword groups: (1) autopoiesis + agent; (2) second-order cybernetics + system; (3) LLM agent governance; (4) self-correction protocol; (5) self-modification + governance; (6) self-governance + AI; (7) reflective governance; (8) autopoiesis + digital system; (9) self-revision + protocol
- Deduplication: by DOI; a single representative work per team
- Inclusion criterion: reports "a running system + clause-level governance-evolution record"; purely theoretical/framework papers are excluded
- Result: no prior study meeting the inclusion criterion was found (as of the search date; corrections welcome)
- Time-boundary note: the 2000–2026 window structurally excludes the 1990s computational-reflection tradition (meta-object protocols, rule-based self-modification production systems) — adjacent to but distinct from governance-clause archives (self-modifying programs, not human-readable governance-clause records); "no prior study within 2000–2026 in the databases searched" is stated with this boundary
- Representative near-neighbor exclusions: Reflexion [15] (self-evaluation-revision agent; no governance-clause archive) — discussed, not a precedent; Constitutional AI [14] (constitution + revision process; no clause-level self-scanning duty) — same; Self-Debugging [16] / Self-Refine [17] (code repair; detection signals external) — same; autonomic computing [13] (self-* policies; no clause-level self-revision event record) — same. Result volumes per database (nine groups, deduplicated): Crossref 20–40, OpenAlex 30–60, Semantic Scholar 15–30
- Verification status: no per-file clause-text audit of the counterexample families (Git/CI, autonomic computing, Constitutional AI, Reflexion, code self-repair) was executed; the absence claim rests on the public record and independent third-party verification is invited
