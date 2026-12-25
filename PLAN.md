# bryan.dev build plan

## Purpose

Build a simple personal portfolio that also serves as a practical AI engineering and backend software engineering project. The site should present Bryan's work clearly and become a useful system he can maintain and extend.

Swayam's site at https://imsway.dev is an inspiration for simplicity and overall structure. The public repository READMEs and portfolio pipeline documentation have now been inspected (see reference findings below). The rendered site, full implementation, and video tooling have not been verified. This plan proposes our own implementation rather than copying his architecture.

## Working approach

- Bryan owns the backend logic, data models, AI workflows, and engineering decisions.
- AI assistance can implement the frontend shell and help explain, review, debug, and test the system.
- Keep frontend learning limited to understanding content flow, browser/server boundaries, and deployment.
- Build a working deterministic system before introducing agents.
- Ship in small milestones; each milestone should produce something usable.

## Product scope

Start with a restrained, responsive layout: one main column, clear typography, generous spacing, and small navigation.

| Area | Content |
| --- | --- |
| Home | Introduction, selected projects, recent notes |
| Projects | Problem, contribution, technical decisions, evidence, and results |
| Notes | Engineering lessons and experiments |
| Résumé | Canonical web résumé and downloadable PDF; later an AI-assisted view |
| Settings | Browser-local appearance preferences |

Video is a later enhancement. Its implementation does not block the portfolio or AI features.

## Appearance and visitor preferences

Use Catppuccin with three initial choices:

| Preference | Result |
| --- | --- |
| System (default) | Follow the operating system; Latte for light, Mocha for dark |
| Light | Always use Latte |
| Dark | Always use Mocha |

- Use CSS variables and a root element attribute to apply the theme.
- Store explicit visitor choices in `localStorage`; no login or visitor database.
- With System selected, follow OS appearance changes while the page is open.
- Apply the initial theme before first paint to avoid a wrong-theme flash.
- Provide a reset to System.
- If storage is unavailable, keep the page usable and follow the system preference.
- Preferences belong to a browser profile, not an identified person. They do not sync across devices and can disappear when storage is cleared.
- Visitor settings change only the local page presentation. They never update published content or backend records.

Check keyboard access, readable contrast, mobile layout, reload persistence, and System behavior in both light and dark modes.

## Proposed architecture

| Component | Initial choice | Responsibility |
| --- | --- | --- |
| Presentation | Astro, CSS, minimal browser JavaScript | Render content and visitor settings |
| Source content | Markdown and structured JSON in Git | Canonical portfolio and résumé facts |
| Backend | Python, FastAPI, Pydantic | Validation, APIs, résumé workflows |
| AI workflow | Python functions with explicit tools | Select evidence and generate grounded drafts |
| Automation | Scheduled workflow; later an optional Mac mini worker | Collect updates and propose changes |
| Persistence | Files initially; SQLite when needed | Job history, provenance, evaluation results |

The portfolio should build to static pages where practical. It should remain available when the AI service or Mac mini is offline. Introduce the hosted Python service only if public interactive features need it; build-time content does not require an API request on every visit.

Suggested eventual repository layout (create directories as they become useful):

```text
web/                  Astro site
backend/              Python API and application logic
content/              Projects, notes, profile, résumé facts
workflows/            Collection and maintenance jobs
evals/                AI evaluation cases and results
docs/                 Architecture decisions and operating notes
PLAN.md
```

Keep one canonical source for facts. Both the site and résumé should derive their content from it.

## Milestone 1: Publish the portfolio shell

### Prepare selected IBM work for the public portfolio

Make this an explicit part of the initial content work. Review selected IBM-related projects and decide which can become public repositories under Bryan's personal GitHub account, which should link to an existing public upstream repository, and which should appear only as sanitized case studies.

For each selected project:

- Confirm what code, documentation, examples, and results may be shared, including applicable IBM/client permissions and licenses. Personal GitHub publication requires this review; local access or authorship alone does not establish permission.
- Identify Bryan's specific contributions and preserve upstream attribution, licenses, and collaborator credit.
- Choose the public artifact: an existing public repository link, an appropriately licensed fork, a reviewed standalone public version, or a case study without public code. Avoid blanket mirroring of internal repositories.
- For a new public version, prepare a clean export with synthetic examples and reproducible setup instructions; check files and any included history for credentials, customer information, internal URLs, and private evidence.
- Draft a README explaining the problem, Bryan's contribution, architecture, setup, validation, and implementation limits. Use only supported results and metrics.
- Add an approved project record for the website with a stable ID, summary, contribution, technical decisions, evidence, publication status, and public repository URL when available.
- Review the prepared artifact before publishing it to personal GitHub, then connect the public URL to its portfolio case study.

Track candidate projects and their publication decisions in the private career journal or local review packet; keep private source paths and review details out of the public repository. The existing `.local/project-review/PROJECT-REVIEW.md` is the starting candidate inventory, not approved public copy.

Done when the first selected project has an approved case study and, where permitted and useful, a reviewed public repository linked from its project record. Public code is optional: a case study can populate the site while the original repository remains private.

### Deliver the site

Deliver:

- Home page with an introduction and one substantive project case study.
- Canonical résumé page and PDF download.
- Basic navigation and notes structure.
- Working System, Light, and Dark settings.
- A repeatable build and deployment process.

Done when the site is deployed, readable on mobile, navigable with a keyboard, and the theme behaves correctly across reloads and OS changes.

## Milestone 2: Model content and build backend fundamentals

Define validated records for projects, experience, skills, and evidence. Include stable identifiers, source links, and last-reviewed dates. Distinguish verified outcomes from informal descriptions; omit unsupported metrics.

Implement read-only endpoints where useful:

```text
GET /api/projects
GET /api/resume
GET /api/activity
```

Learning focus:

- Schemas, validation, and clear module responsibilities.
- HTTP responses, error handling, and caching.
- Tests for invalid records, missing evidence, and API behavior.
- Generating site content from the same records used by the backend.

Done when valid records render consistently, invalid records fail clearly, and the canonical site content remains usable without the running API.

## Milestone 3: Build a private career journal and résumé CLI

Following the reference project's actual purpose, make the first AI feature useful to Bryan privately: turn work updates into evidence-backed career stories, then produce a current résumé and public site copy.

```text
Bryan's work update
  → inbox note
  → structured career story with evidence and verified metrics
  → select relevant stories
  → draft résumé and public project copy
  → validate claims, privacy, and formatting
  → Bryan reviews
```

- Keep raw career notes and private facts outside the public repository.
- Use stable story IDs and maintain private mappings from generated claims to evidence.
- Define an explicit export schema for publishable facts; export only approved fields.
- Preserve the canonical résumé as the authoritative published version.
- Use structured lookup first; add embeddings only if retrieval needs justify them.
- Never invent skills, employers, dates, qualifications, or metrics.
- Keep confidential client names and private evidence out of public output and filenames.
- Record model/configuration versions, latency, and usage for evaluation.
- Local storage does not imply local inference: document which content is sent to the selected model provider.

Implement the core as Python application logic with a CLI. It need not depend on Claude Code or a particular agent framework. Optional job-description matching can rank verified stories later.

Build evaluation cases for unsupported numbers, missing evidence, private-name leakage, contradictory facts, and missing qualifications. Check generated PDF fit and text extraction; treat ATS heuristics as checks, not a guarantee of recruiter outcomes.

Done when a work update can become a traceable résumé draft, the validation catches planted failures, and Bryan can approve a sanitized export.

## Milestone 4: Publish approved résumé and site output

Build a controlled path from private career records to public portfolio artifacts.

- Export only reviewed, sanitized content into the public repository.
- Generate the résumé page, downloadable PDF, and project summaries from approved records.
- Run schema, claim-trace, privacy, secret, link, and rendering checks before publication.
- Keep private evidence mappings outside public artifacts.
- Submit changes through a preview and pull request for review.
- Confirm the existing public site remains available if generation fails.

Done when an approved career update can produce a reviewable portfolio change without exposing private source material.

### Optional later feature: visitor-facing résumé matching

A visitor could submit a role description and receive a relevant view of already-public experience. This was our earlier proposal, not the core behavior documented in the reference repository. It is not required for the initial project.

If implemented, reuse the application logic through FastAPI, keep credentials server-side, bound inputs and execution time, add rate limits and a spending budget, avoid storing submitted descriptions by default, and fall back to the canonical résumé on failure. Visitor requests must never modify canonical facts or access the private career journal.

## Milestone 5: Add the maintenance workflow

Start with a normal script that processes explicitly selected public repositories and approved content sources. Add model assistance where summarization is useful.

Maintain an explicit source list that maps each public repository to its portfolio project ID. Include the selected personal GitHub publications prepared in Milestone 1 and existing public upstream repositories where appropriate. Repository ownership is not an inclusion requirement. Collection must not automatically publish internal IBM repositories or bypass the publication review above.

```text
Approved sources
  → collect changes
  → normalize and deduplicate
  → draft content updates with source links
  → validate facts, schemas, and links
  → open a pull request
  → Bryan reviews and merges
  → deploy
```

- Track source identifiers and processing state so reruns do not duplicate updates.
- Use bounded retries and record failures.
- Keep evidence for each proposed factual change.
- Leave the deployed site unchanged when a run fails.
- Start with reviewed pull requests; consider automatic publication only for narrowly defined, validated updates later.
- The Mac mini can run the worker eventually; public site availability must not depend on it.

Done when a scheduled run can detect a real change, propose an accurate update, and rerun without duplicate changes.

## Deferred decisions

- Exact visual structure: revisit after directly inspecting the reference site.
- Hosting providers and domain: select when the first deployment is ready.
- Model provider and local inference: decide using workload quality, latency, and cost measurements.
- Agent framework: add only if explicit Python workflows become difficult to maintain.
- Database: add when persistent operational state requires it.
- Video: investigate separately after the core experience works.

## First work session

1. Select the first IBM-related or personal project, record its publication decision, and prepare any permitted personal GitHub version alongside its case study.
2. Define the initial profile, project, and résumé records.
3. Create the Astro shell and Catppuccin theme behavior with AI assistance.
4. Deploy the first version.
5. Begin the Python résumé CLI after the portfolio foundation is usable.

## Technical references

- [Reference implementation audit](docs/reference-audit.md) — pinned source review, reproduced defects, validation limits, and design implications.
- [Astro documentation](https://docs.astro.build/en/concepts/why-astro/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Catppuccin palette](https://catppuccin.com/palette/)
- [Browser-local storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [System color preference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme)

## Reference findings — December 15, 2026

These are documented designs from repository READMEs and pipeline documentation, not a full implementation audit or a verification of production behavior.

### auto-portfolio

Source: https://github.com/sbrick26/auto-portfolio

The reference describes a terminal-style Next.js portfolio with an agent pipeline running on an always-on Mac. GitHub provides PR and CI gates; AWS serves the site using SST, CloudFront, Lambda, and S3. Telegram provides owner interaction and preview approvals.

Its pipeline documentation describes scheduled improvement and career check-in runs, a single run lock, capped repair loops, and previews with approval for user-visible changes. These mechanisms are useful ideas for the later maintenance milestone. We do not need its full worker hierarchy, Telegram interface, terminal aesthetic, or AWS infrastructure to begin.

Pipeline reference: https://github.com/sbrick26/auto-portfolio/blob/main/docs/pipeline.md

### agentic-resume

Source: https://github.com/sbrick26/agentic-resume

The reference is a Claude Code plugin for turning private career updates into stories, ranked résumé content, and site copy. It documents claim-to-story tracing, privacy checks, style checks, PDF page-fit checks, and mock ATS checks, followed by owner review. It is not primarily a public visitor-facing résumé generator.

Adopt the ideas of private evidence, sanitized public exports, deterministic validation, and review. Build our own Python workflow to support Bryan's backend learning. The reference repository advertises an MIT license; inspect applicable licenses before reusing any code. No external repository code has been installed or copied into this project.
