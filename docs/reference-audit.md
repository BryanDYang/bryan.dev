# Reference implementation audit

Reviewed December 15, 2026. This is a repository-wide review focused on trust boundaries, résumé correctness, publication, and operational reliability. It is not a certification that every code path is defect-free.

## Scope and reproducibility

Snapshots inspected:

- `sbrick26/auto-portfolio` at `526b7f32cba7443791f0ee734916fc58198ac399`.
- `sbrick26/agentic-resume` at `3aab2a2da4bbb775ddb62774bc78fd373d13b37e`.

The terminal could not resolve GitHub. The GitHub connector successfully retrieved both complete recursive trees and all 173 nonbinary files, including the portfolio lockfile. Files were saved under `/tmp/audit-auto-portfolio` and `/tmp/audit-agentic-resume`. Binary PDFs, fonts, and screenshot baselines were not downloaded or inspected. These temporary copies are not installed plugins.

The review covered application entry points, content models, graph/navigation code, browser state and network boundaries, résumé render/export paths, import scripts, CI/deployment configuration, Python validation/intake/ranking tools, agent definitions, hooks, and test coverage. Larger visual components received targeted inspection rather than exhaustive browser verification.

The portfolio's private Mac scheduler, Telegram listener, run-lock implementation, approval state machine, AWS IAM policies, and deployment configuration outside these repositories are unavailable in this scope. The current pipeline document also points to a separate `career-engine` repository. These two repositories alone do not constitute the full deployed system.

## Findings

Severity reflects the documented intended use. Reproductions used disposable local fixtures; no changes were pushed, deployed, or sent to the owner.

### 1. High: a staged privacy leak can pass the pre-commit privacy check

Sources: [ar-check, lines 8–15](https://github.com/sbrick26/agentic-resume/blob/3aab2a2da4bbb775ddb62774bc78fd373d13b37e/plugins/agentic-resume/bin/ar-check#L8-L15), [ar-guard, lines 15–30](https://github.com/sbrick26/agentic-resume/blob/3aab2a2da4bbb775ddb62774bc78fd373d13b37e/plugins/agentic-resume/bin/ar-guard#L15-L30).

`--staged` changes only the optional gitleaks invocation. The client-name guard and other custom checks read working files, not Git's index. Stage a file containing a blocked client name, then sanitize the working copy without staging it. The guard reports clean, although the next commit still contains the blocked name. A general secret scanner does not replace the private-name guard.

**Reproduced:** staged `site/about.md` containing the sample blocked name; working copy contained `a client`. `ar-guard` exited 0.

**Fix:** run all publication checks against an immutable snapshot of the exact index/tree being committed. Validate final committed artifacts in CI as well.

### 2. High: the public privacy test exposes the list it intends to hide

Source: [content.test.ts, lines 94–123](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/test/content.test.ts#L94-L123).

The public repository includes a client-name blocklist encoded with Base64, and the test decodes it directly. Encoding is reversible and does not keep those names private. The code establishes that a list of names intended for suppression is publicly recoverable; it does not establish the nature or confidentiality of any particular engagement. This report deliberately does not reproduce the decoded list.

**Fix:** keep the real blocklist in private validation infrastructure; use fictitious names for public tests. If the list was sensitive, removing the latest copy alone does not remove Git history.

### 3. Medium: tracked `.env` violations do not cause scanner failure

Source: [ar-secrets, lines 37–44](https://github.com/sbrick26/agentic-resume/blob/3aab2a2da4bbb775ddb62774bc78fd373d13b37e/plugins/agentic-resume/bin/ar-secrets#L37-L44).

The tracked-environment-file branch prints `HIT tracked_env` but never increments `hits` or changes the exit status. A tracked `.env` whose contents do not match another pattern is accepted. Optional gitleaks may detect some credentials independently, but does not make this rule correct.

**Reproduced:** staged `.env` containing `APP_MODE=development`; scanner printed both `HIT tracked_env .env` and `secret-scan: clean`, exiting 0.

**Fix:** count tracked-env violations in the parent shell and return nonzero. Add a fixture containing an otherwise harmless tracked `.env`.

### 4. Medium: privacy checking can report success without inspecting output

Source: [ar-guard, lines 15–32](https://github.com/sbrick26/agentic-resume/blob/3aab2a2da4bbb775ddb62774bc78fd373d13b37e/plugins/agentic-resume/bin/ar-guard#L15-L32).

Missing configured paths are skipped, and unreadable or non-UTF-8 file contents become empty strings. Consequently, a typo in the publication configuration can pass with zero files scanned. A PDF can also pass without its text being examined.

**Reproduced:** configured only `nonexistent-output/`; guard exited 0 and reported `clean (0 files, 3 terms)`.

**Fix:** require expected output paths to exist at publication time, report scan coverage, reject unexpected read failures, and extract text from publishable binary documents. Permit empty output only in an explicit initialization mode.

### 5. Medium: claim tracing checks number presence, not factual support

Source: [ar-trace, lines 17–45](https://github.com/sbrick26/agentic-resume/blob/3aab2a2da4bbb775ddb62774bc78fd373d13b37e/plugins/agentic-resume/bin/ar-trace#L17-L45).

A bullet passes if it cites an existing eligible story and its numeric tokens occur somewhere in that story's entire text. Metadata dates count. Units, relationships, and nonnumeric claims are not checked.

**Reproduced:** citing the sample checkout-error story, both `Increased revenue by 2026 percent.` (reusing the story year) and `Won a Nobel Prize in physics.` passed `ar-trace` with exit 0. This does not mean every other validator would accept the same résumé; it demonstrates the limit of the factual-trace gate.

**Fix:** represent approved claims and metrics as typed records with IDs, units, context, and provenance. Generate from those records. Use semantic evaluation and human review for prose entailment; label lexical tracing accurately rather than treating it as a truth guarantee.

### 6. Medium: dollar sequences in résumé text corrupt imported source

Source: [apply-resume-export.mjs, lines 73–77](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/scripts/apply-resume-export.mjs#L73-L77).

The importer embeds generated JSON inside a JavaScript replacement string. Dollar sequences inside résumé content are then interpreted as replacement directives. `$1` inserts the first regex capture instead of literal text.

**Reproduced:** a valid export with summary `Saved $1 per request` exited 0 but wrote marker comments inside the quoted summary, corrupting `content/data.ts`.

**Fix:** use a replacement callback, for example `src.replace(BLOCK, (_, open, old, close) => open + generated + close)`. Test `$1`, `$&`, dollar-backtick, and dollar-apostrophe. Prefer keeping generated content in JSON instead of splicing TypeScript, and write atomically after validation.

### 7. Medium: copied résumé sections diverge from the print renderer

Sources: [resume-export.ts, lines 32–49](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/lib/resume-export.ts#L32-L49), [PrintableResume.tsx](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/components/resume/PrintableResume.tsx).

The plain-text serializer always emits broad skill categories, inserts `EDUCATION` before projects, then emits a second `SKILLS` section for custom résumé skills and finally appends education entries beneath it. The print renderer instead selects custom skills or fallback skills and renders sections separately.

**Reproduced with the pinned current content:** section order was `EXPERIENCE, SKILLS, EDUCATION, PROJECTS, SKILLS`. Existing serializer tests check inclusion, not semantic section placement or parity with print output.

**Fix:** construct one ordered résumé document model and render HTML, text, and PDF from it. Assert section uniqueness, order, and content parity.

### 8. Medium: CI checks newly rendered PDF geometry, not freshness of the downloadable PDF

Sources: [gen-resume-pdf.spec.ts](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/e2e/gen-resume-pdf.spec.ts), [resume-onepage.spec.ts](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/e2e/resume-onepage.spec.ts).

The download serves a committed static PDF. Its generator is skipped unless `GEN_PDF` is set, while the one-page test renders a new PDF from the current page. A content update can therefore pass this check without regenerating the file visitors download. This is a missing freshness gate, not a verified assertion that the current PDF is stale; its binary was not inspected.

**Fix:** generate the downloadable artifact in the publication workflow and compare its extracted content with approved résumé data. Validate the actual artifact's page count and text.

### 9. Low: the video modal declares modality without managing focus

Source: [NodePanel.tsx, DemoModal](https://github.com/sbrick26/auto-portfolio/blob/526b7f32cba7443791f0ee734916fc58198ac399/components/skillmap/NodePanel.tsx#L436-L500).

The modal is portaled to the document body and declares `aria-modal="true"`, but does not move focus inside, constrain Tab navigation, make the background inert, or restore focus on close. Escape and pointer dismissal exist. Static inspection shows the missing focus management; a screen-reader/browser session was not available to verify the full experience.

**Fix:** use a native dialog or accessible dialog primitive with focus entry, containment, restoration, and background inertness. Add a keyboard interaction test.

## Other observations and limits

- The current homepage renders `SkillMap`, not the older terminal component described in earlier cached documentation. There is no Catppuccin/system-theme/localStorage preference implementation in the inspected source. Those are new requirements for bryan.dev.
- The pipeline animation is a deterministic illustration based on changelog content. The GitHub feed reports commits, not verified successful production deployments. Do not reuse it as operational telemetry without recording actual run/deploy state.
- The video UI plays separately hosted horizontal/vertical MP4 files from S3 using native video controls. The code does not establish how those videos were recorded or edited.
- The résumé plugin's fit check explicitly skips successfully when Chrome is absent. CI does not explicitly install Chrome, so require the renderer and treat missing checks as incomplete when publishing.
- Private prompt instructions are useful guidance, but are not OS-level filesystem or network isolation. The agent definitions alone do not prove the sandbox guarantees described in the security document.
- The production workflow runs unit tests before assuming its AWS role, but runs independently of the full CI workflow. Required branch rules and environment/IAM policies were not inspected. Do not infer that the YAML alone guarantees every deploy passed all PR checks.
- Import validation is handwritten and partial; the authoritative career-engine export schema is outside these two repos. Avoid asserting full contract compatibility from these consumers alone.

## Validation performed

- Ran the résumé repository's supplied Python harness: **23 of 25 cases behaved as expected**. The clean hook and short-page fit cases failed in this environment. Both involve the browser-dependent fit path; the underlying cause was not isolated, so these are recorded as unresolved environment/runtime failures rather than confirmed upstream regressions.
- Ran five focused, disposable Python reproductions for findings 1, 3, 4, and 5; all demonstrated the reported accepted bad states.
- Ran the actual résumé import script against a copied portfolio fixture to reproduce finding 6.
- Executed the actual TypeScript serializer using Node's built-in type stripping and the pinned content records to reproduce finding 7; no npm dependencies were required.
- An additional low-impact parser check showed `parseCommits([null])` throws despite the helper's malformed-input contract. Its network caller catches the exception, so this was not elevated to a separate user-facing finding.
- Portfolio `npm ci --offline --ignore-scripts` failed with `ENOTCACHED`. Network/package installation was unavailable, so its Vitest, coverage, build, and Playwright suites were **not run**. No claim is made about their pass status.
- No live-site probing beyond ordinary earlier fetches, dependency vulnerability audit, production approval testing, provider-based model evaluation, or private infrastructure audit was performed.

## Implications for bryan.dev

Keep the simple frontend plan and implement the learning-intensive parts in Python. Adopt evidence-backed career records, reviewable exports, deterministic checks, and preview-based publication. Strengthen them as follows:

1. Define typed facts and metrics before generating prose.
2. Keep private records and suppression lists outside the public repository.
3. Validate the exact immutable publication tree, including generated artifacts.
4. Make required checks fail when inputs or tools are missing.
5. Generate every résumé format from one ordered document model.
6. Implement a single explicit workflow with durable job state, retries, and review before adding more agents.
7. Record actual workflow events if the site promises live agent activity.

The reference is a useful source of design ideas. Its public code and tests do not justify inheriting its strongest privacy, factuality, or autonomous-operation claims without additional enforcement and validation.
