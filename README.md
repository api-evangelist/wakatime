# WakaTime

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

WakaTime is an automated time-tracking and productivity analytics service for software developers. IDE plugins (VS Code, JetBrains, Vim, Emacs, Sublime, Xcode, Visual Studio, Eclipse, and many more) send heartbeats describing the file, project, language, branch, and editor a developer is working in, and the WakaTime API v1 aggregates that data into dashboards, summaries, stats, goals, leaderboards, and team/organization dashboards. WakaTime also offers private leaderboards, code-time-on-commit enrichment for GitHub/GitLab/Bitbucket, embeddable charts, and a full data export.

**Areas:** Developer Productivity · Developer Tools · Time Tracking · Coding Analytics · Leaderboards · IDE Plugins · Open Source · Public APIs

## WakaTime on APIs.io

Everything profiled for WakaTime is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/wakatime/](https://apis.io/providers/wakatime/)** — or go straight to one of the APIs or properties below.

### APIs (20)

- [WakaTime Commits API](https://apis.io/apis/wakatime/wakatime-commits-api/) — Per-project commits enriched with coding time.
- [WakaTime Custom Rules API](https://apis.io/apis/wakatime/wakatime-custom-rules-api/) — User and organization custom-rule definitions for time attribution.
- [WakaTime Data Dumps API](https://apis.io/apis/wakatime/wakatime-data-dumps-api/) — Full data exports.
- [WakaTime Durations API](https://apis.io/apis/wakatime/wakatime-durations-api/) — Continuous time-on-task spans derived from heartbeats.
- [WakaTime Editors API](https://apis.io/apis/wakatime/wakatime-editors-api/) — Available editor plugins and versions.
- [WakaTime External Durations API](https://apis.io/apis/wakatime/wakatime-external-durations-api/) — Non-IDE activity durations created via the API.
- [WakaTime Goals API](https://apis.io/apis/wakatime/wakatime-goals-api/) — User coding goals and their progress.
- [WakaTime Heartbeats API](https://apis.io/apis/wakatime/wakatime-heartbeats-api/) — Coding-activity pings sent by editor plugins.
- [WakaTime Insights API](https://apis.io/apis/wakatime/wakatime-insights-api/) — Curated analytics views (weekdays, days, projects, languages, editors, machines, operating systems, AI days, best day, daily average).
- [WakaTime Languages API](https://apis.io/apis/wakatime/wakatime-languages-api/) — Programming languages.
- [WakaTime Leaderboards API](https://apis.io/apis/wakatime/wakatime-leaderboards-api/) — Public and private leaderboard rankings.
- [WakaTime Machines API](https://apis.io/apis/wakatime/wakatime-machines-api/) — Devices that have sent heartbeats.
- [WakaTime Meta API](https://apis.io/apis/wakatime/wakatime-meta-api/) — WakaTime infrastructure metadata.
- [WakaTime Organizations API](https://apis.io/apis/wakatime/wakatime-organizations-api/) — Team/organization dashboards and member analytics.
- [WakaTime Projects API](https://apis.io/apis/wakatime/wakatime-projects-api/) — Projects the authenticated user has logged time against.
- [WakaTime Stats API](https://apis.io/apis/wakatime/wakatime-stats-api/) — User-wide statistics over preset and custom ranges.
- [WakaTime Status Bar API](https://apis.io/apis/wakatime/wakatime-status-bar-api/) — Cached today-only stats for status-bar displays.
- [WakaTime Summaries API](https://apis.io/apis/wakatime/wakatime-summaries-api/) — Daily aggregations of coding activity by project, language, editor, OS, machine, branch, and category.
- [WakaTime User Agents API](https://apis.io/apis/wakatime/wakatime-user-agents-api/) — Editor + OS user-agent inventory.
- [WakaTime Users API](https://apis.io/apis/wakatime/wakatime-users-api/) — Authenticated user profile and public user lookups.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (10)

Multi-step workflows that chain operations into a business task.

- [WakaTime Daily Activity Audit](https://apis.io/arazzos/wakatime/wakatime-daily-activity-audit-workflow/)
- [WakaTime Data Dump Export](https://apis.io/arazzos/wakatime/wakatime-data-dump-export-workflow/)
- [WakaTime Goals Review](https://apis.io/arazzos/wakatime/wakatime-goals-review-workflow/)
- [WakaTime Leaderboard To User](https://apis.io/arazzos/wakatime/wakatime-leaderboard-to-user-workflow/)
- [WakaTime Private Leaderboard Rankings](https://apis.io/arazzos/wakatime/wakatime-private-leaderboard-rankings-workflow/)
- [WakaTime Project Deep Dive](https://apis.io/arazzos/wakatime/wakatime-project-deep-dive-workflow/)
- [WakaTime Send Heartbeat And Verify](https://apis.io/arazzos/wakatime/wakatime-send-heartbeat-and-verify-workflow/)
- [WakaTime Stats Range Comparison](https://apis.io/arazzos/wakatime/wakatime-stats-range-comparison-workflow/)
- [WakaTime Summaries To Durations Drilldown](https://apis.io/arazzos/wakatime/wakatime-summaries-to-durations-workflow/)
- [WakaTime User Profile Overview](https://apis.io/arazzos/wakatime/wakatime-user-profile-overview-workflow/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [WakaTime Agentic Access](https://apis.io/agentic-access/wakatime/wakatime-agentic-access/)

#### JSON Schema (14)

The data models the API reads and writes.

- [AllTimeSinceToday](https://apis.io/schemas/wakatime/wakatime-all-time-since-today/)
- [Commit](https://apis.io/schemas/wakatime/wakatime-commit/)
- [CustomRule](https://apis.io/schemas/wakatime/wakatime-custom-rule/)
- [CustomRuleInput](https://apis.io/schemas/wakatime/wakatime-custom-rule-input/)
- [DataDump](https://apis.io/schemas/wakatime/wakatime-data-dump/)
- [Duration](https://apis.io/schemas/wakatime/wakatime-duration/)
- [ExternalDuration](https://apis.io/schemas/wakatime/wakatime-external-duration/)
- [ExternalDurationInput](https://apis.io/schemas/wakatime/wakatime-external-duration-input/)
- [Goal](https://apis.io/schemas/wakatime/wakatime-goal/)
- [Heartbeat](https://apis.io/schemas/wakatime/wakatime-heartbeat/)
- [Project](https://apis.io/schemas/wakatime/wakatime-project/)
- [Stats](https://apis.io/schemas/wakatime/wakatime-stats/)
- [SummaryDay](https://apis.io/schemas/wakatime/wakatime-summary/)
- [User](https://apis.io/schemas/wakatime/wakatime-user/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [WakaTime Heartbeat Structure](https://apis.io/json-structure/wakatime/wakatime-heartbeat-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Wakatime Context](https://apis.io/jsonld/wakatime/wakatime-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [WakaTime Vocabulary](https://apis.io/vocabularies/wakatime/wakatime-vocabulary/)

#### Examples (4)

Example requests and responses.

- [WakaTime Create Heartbeat Example](https://apis.io/examples/wakatime/wakatime-create-heartbeat-example/)
- [WakaTime Get Stats Last 7 Days Example](https://apis.io/examples/wakatime/wakatime-get-stats-last-7-days-example/)
- [WakaTime List Leaders Example](https://apis.io/examples/wakatime/wakatime-list-leaders-example/)
- [WakaTime List Summaries Example](https://apis.io/examples/wakatime/wakatime-list-summaries-example/)

#### Collections (22)

Postman and Open Collection request collections.

- [WakaTime API](https://apis.io/collections/wakatime/open-wakatime-api-v1/)
- [WakaTime Commits API](https://apis.io/collections/wakatime/open-wakatime-commits-api/)
- [WakaTime Commits Custom Rules API](https://apis.io/collections/wakatime/open-wakatime-custom-rules-api/)
- [WakaTime Commits Data Dumps API](https://apis.io/collections/wakatime/open-wakatime-data-dumps-api/)
- [WakaTime Commits Durations API](https://apis.io/collections/wakatime/open-wakatime-durations-api/)
- [WakaTime Commits Editors API](https://apis.io/collections/wakatime/open-wakatime-editors-api/)
- [WakaTime Commits External Durations API](https://apis.io/collections/wakatime/open-wakatime-external-durations-api/)
- [WakaTime Commits Goals API](https://apis.io/collections/wakatime/open-wakatime-goals-api/)
- [WakaTime Commits Heartbeats API](https://apis.io/collections/wakatime/open-wakatime-heartbeats-api/)
- [WakaTime Commits Insights API](https://apis.io/collections/wakatime/open-wakatime-insights-api/)
- [WakaTime Commits Languages API](https://apis.io/collections/wakatime/open-wakatime-languages-api/)
- [WakaTime Commits Leaderboards API](https://apis.io/collections/wakatime/open-wakatime-leaderboards-api/)
- [WakaTime Commits Machines API](https://apis.io/collections/wakatime/open-wakatime-machines-api/)
- [WakaTime Commits Meta API](https://apis.io/collections/wakatime/open-wakatime-meta-api/)
- [WakaTime Commits Organizations API](https://apis.io/collections/wakatime/open-wakatime-organizations-api/)
- [WakaTime Commits Projects API](https://apis.io/collections/wakatime/open-wakatime-projects-api/)
- [WakaTime Commits Stats API](https://apis.io/collections/wakatime/open-wakatime-stats-api/)
- [WakaTime Commits Status Bar API](https://apis.io/collections/wakatime/open-wakatime-status-bar-api/)
- [WakaTime Commits Summaries API](https://apis.io/collections/wakatime/open-wakatime-summaries-api/)
- [WakaTime Commits User Agents API](https://apis.io/collections/wakatime/open-wakatime-user-agents-api/)
- [WakaTime Commits Users API](https://apis.io/collections/wakatime/open-wakatime-users-api/)
- [WakaTime API](https://apis.io/collections/wakatime/postman-wakatime-api-v1/)

#### Overlays (21)

OpenAPI overlays, including conversational phrasing for each operation.

- [WakaTime Commits Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-commits-api-phrasing-overlay/)
- [WakaTime Custom Rules Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-custom-rules-api-phrasing-overlay/)
- [WakaTime Data Dumps Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-data-dumps-api-phrasing-overlay/)
- [WakaTime Durations Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-durations-api-phrasing-overlay/)
- [WakaTime Editors Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-editors-api-phrasing-overlay/)
- [WakaTime External Durations Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-external-durations-api-phrasing-overlay/)
- [WakaTime Goals Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-goals-api-phrasing-overlay/)
- [WakaTime Heartbeats Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-heartbeats-api-phrasing-overlay/)
- [WakaTime Insights Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-insights-api-phrasing-overlay/)
- [WakaTime Languages Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-languages-api-phrasing-overlay/)
- [WakaTime Leaderboards Api Certification Overlay](https://apis.io/overlays/wakatime/wakatime-leaderboards-api-certification-overlay/)
- [WakaTime Leaderboards Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-leaderboards-api-phrasing-overlay/)
- [WakaTime Machines Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-machines-api-phrasing-overlay/)
- [WakaTime Meta Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-meta-api-phrasing-overlay/)
- [WakaTime Organizations Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-organizations-api-phrasing-overlay/)
- [WakaTime Projects Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-projects-api-phrasing-overlay/)
- [WakaTime Stats Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-stats-api-phrasing-overlay/)
- [WakaTime Status Bar Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-status-bar-api-phrasing-overlay/)
- [WakaTime Summaries Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-summaries-api-phrasing-overlay/)
- [WakaTime User Agents Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-user-agents-api-phrasing-overlay/)
- [WakaTime Users Api Phrasing Overlay](https://apis.io/overlays/wakatime/wakatime-users-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [WakaTime — jsonschema rules](https://apis.io/rules/wakatime/wakatime-jsonschema-spectral-rules/)
- [WakaTime API Rules](https://apis.io/rules/wakatime/wakatime-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [WakaTime Authentication](https://apis.io/security/wakatime/wakatime-authentication/)
- [WakaTime Domain Security](https://apis.io/security/wakatime/wakatime-domain-security/)
- [WakaTime Trust Center](https://apis.io/security/wakatime/wakatime-trust-center/)
- [WakaTime Vulnerability Disclosure](https://apis.io/security/wakatime/wakatime-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [WakaTime Scopes](https://apis.io/scopes/wakatime/wakatime-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [WakaTime Plans Pricing](https://apis.io/plans/wakatime/wakatime-plans-pricing/)
- [WakaTime Price Estimates](https://apis.io/plans/wakatime/wakatime-price-estimates/)

#### Rate limits (1)

Published request limits.

- [WakaTime Rate Limits](https://apis.io/rate-limits/wakatime/wakatime-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [WakaTime Finops](https://apis.io/finops/wakatime/wakatime-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://wakatime.com)
- [Documentation](https://wakatime.com/developers)
- [Getting started](https://docs.toggl.com/quickstart-for-guests)
- [API reference](https://wakatime.com/developers)
- [Pricing](https://wakatime.com/pricing)
- [Support](https://wakatime.com/help)
- [Blog](https://wakatime.com/blog)
- [Security](https://wakatime.com/report-a-vulnerability)
- [Compliance](https://wakatime.com/legal/data-security)
- [Terms of service](https://wakatime.com/terms)
- [Privacy policy](https://wakatime.com/privacy)
- [GitHub](https://github.com/wakatime)
- [Status](https://status.wakatime.com)

## API Evangelist rating

**Kin Score 56.6** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 28.6 |
| Contract governance | 27.3 |
| Operational transparency | 21.4 |
| Developer ergonomics | 51.2 |
| Access clarity | 93.6 |

**Agent readiness 30.6** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | documented (partial credit) |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 45.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/wakatime/](https://apis.io/providers/wakatime/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for WakaTime: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/wakatime/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
