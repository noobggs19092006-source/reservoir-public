# Agent Workflows

## Global Rules
- Allowed agent write paths: `00_Inbox/`, `_Agents/`, `08_Weekly/` (note: `README.md` currently lists only `00_Inbox/` and `_Agents/`; updating `README.md` requires human approval).
- Git safety: run a git commit before and after each workflow run; never force-push or add a remote.
- Confidentiality: never read `06_IP/` or `05_Candidates/` content in any run that calls an external service (e.g., PubMed or remote APIs).
- Integrity: never delete or overwrite human notes; private vault, no public disclosure.
- Scope note: workflows 4–6 target `04_Experiments/` or `06_IP/`, outside the global write allowlist; by default stage drafts/logs in `00_Inbox/` or `_Agents/` for human promotion, or append directly only under explicit per-run human override (local-only for `06_IP/`).

## 1. Literature Digest
- **Trigger:** Weekly schedule or manual invocation.
- **Inputs:** PubMed query `"HIV latency reversal"` (external API); existing `01_Literature/` DOIs (read-only for deduplication).
- **Allowed write paths:** `00_Inbox/`, `_Agents/`.
- **Output:** Draft literature notes in `00_Inbox/` using `_Templates/literature.md` frontmatter (`doi`, `year`, `assay`, `finding`, `relevance`); run log in `_Agents/`.
- **Never does:** Edit `01_Literature/`; read `06_IP/` or `05_Candidates/` (external call); fabricate DOIs/findings; overwrite human notes.

## 2. Note Linker
- **Trigger:** Manual run or post-ingestion pass.
- **Inputs:** Read-only scan of `00_Inbox/`, `01_Literature/`, `02_Concepts/`, `03_Data/`, `04_Experiments/`, `05_Candidates/` (local-only; exclude `06_IP/`).
- **Allowed write paths:** `_Agents/`.
- **Output:** Wikilink suggestion report in `_Agents/`.
- **Never does:** Edit, rename, or move any note; read `06_IP/` or call external services when reading `05_Candidates/`.

## 3. Vault Hygiene
- **Trigger:** Weekly schedule or manual run (local-only).
- **Inputs:** Read-only scan of vault markdown notes and `_Templates/` (YAML frontmatter keys, wikilinks, DOIs).
- **Allowed write paths:** `_Agents/`.
- **Output:** Checklist report in `_Agents/` listing missing frontmatter, broken links, and duplicate DOIs.
- **Never does:** Auto-fix, delete, or overwrite notes; call external services if `06_IP/` or `05_Candidates/` are scanned.

## 4. Experiment Logger
- **Trigger:** Manual run with a local metrics file path.
- **Inputs:** Local metrics file, run config, git commit hash, `_Templates/experiment.md` (local-only).
- **Allowed write paths:** Default: `00_Inbox/` (draft) and `_Agents/` (log); `04_Experiments/` only via human promotion or explicit single-run override.
- **Output:** Formatted experiment note using `config`, `commit`, `metrics`, `verdict`.
- **Never does:** Overwrite existing `04_Experiments/` notes; fabricate metrics; read `06_IP/` or `05_Candidates/` in runs calling external services.

## 5. Prior-Art Register Helper
- **Trigger:** Manual run with user-supplied search record (local-only).
- **Inputs:** Search metadata (`date`, `database`, `query`, `result`), `_Templates/prior_art_search.md`, local `06_IP/` search log (no external calls).
- **Allowed write paths:** Default: `00_Inbox/` (draft) and `_Agents/` (log); append-only to `06_IP/` search log only under explicit local-only human override.
- **Output:** Append-ready prior-art search log entry formatted with `_Templates/prior_art_search.md`.
- **Never does:** Edit or delete prior `06_IP/` entries; call external services while reading `06_IP/` or `05_Candidates/`; disclose queries externally.

## 6. Invention Log Guard
- **Trigger:** Pre-commit, post-run, or manual local audit.
- **Inputs:** Local `git diff` / `git status` and append-only check on `06_IP/` (no external calls).
- **Allowed write paths:** `_Agents/` (audit report); `06_IP/` strictly append-only by human or explicit local-only human override.
- **Output:** Verification report in `_Agents/` confirming `06_IP/` entries were only appended (never modified or deleted) and flagging violations.
- **Never does:** Modify, rewrite, truncate, or delete `06_IP/` content; read `06_IP/` during any run calling an external service; push `06_IP/` to any remote.

## 7. Weekly Review
- **Trigger:** Weekly schedule or manual end-of-week run (local-only).
- **Inputs:** Read-only scan of `00_Inbox/`, `01_Literature/`, `04_Experiments/`, `_Agents/`, and recent `git log` (exclude `06_IP/` and `05_Candidates/` if any external call is enabled).
- **Allowed write paths:** `08_Weekly/`, `_Agents/`.
- **Output:** New weekly review note in `08_Weekly/` (never overwriting an existing week's file); run log in `_Agents/`.
- **Never does:** Overwrite or delete prior `08_Weekly/` or human notes; read `06_IP/` or `05_Candidates/` in runs calling external services; publish externally.
