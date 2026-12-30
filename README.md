# Semurg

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

Semurg is an agent-first engine for AI that combines persistent memory, open models and messaging for AI agents on one engine. Its Semurg memory product gives agents memory that lasts across chats, tools and agents; Semurg Cloud exposes memory and OpenAI/Anthropic-compatible model inference behind one API key with metered pay-as-you-go pricing, and the same engine can be installed on your own Linux machines, with the first node free.

**Areas:** Company · AI Agents · Agent Memory · LLM Inference · Model Context Protocol · Self-Hosted · Cloud API

## Semurg on APIs.io

Everything profiled for Semurg is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/semurg-io/](https://apis.io/providers/semurg-io/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Semurg Cloud Inference API](https://apis.io/apis/semurg-io/semurg-cloud-inference-api/) — Hosted OpenAI/Anthropic-compatible model inference on Semurg Cloud (OpenAI Chat Completions at /chat/completions, OpenAI Responses at /responses, Anthropic…
- [Semurg Memory API](https://apis.io/apis/semurg-io/semurg-memory-api/) — Agent memory verbs (scopes, status, remember, recall, relate, forget, context, ask, resume, changes, document, delete_user, export, import, audit) served…
- [Semurg API](https://apis.io/apis/semurg-io/semurg-io-api/) — Semurg API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-30); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (6)

The data models the API reads and writes.

- [PostV1ApiAccountCloseRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-api-account-close-request/)
- [PostV1ApiMcpRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-api-mcp-request/)
- [PostV1IngestRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-ingest-request/)
- [PostV1MemoryAskRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-memory-ask-request/)
- [PostV1MemoryRememberRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-memory-remember-request/)
- [PostV1QueryRequest](https://apis.io/schemas/semurg-io/semurg-io-post-v1-query-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Semurg Io Context](https://apis.io/jsonld/semurg-io/semurg-io-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Semurg Semurg Io Api Overlay](https://apis.io/overlays/semurg-io/semurg-io-semurg-io-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Semurg API Rules](https://apis.io/rules/semurg-io/semurg-io-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Semurg Authentication](https://apis.io/security/semurg-io/semurg-io-authentication/)
- [Semurg Domain Security](https://apis.io/security/semurg-io/semurg-io-domain-security/)
- [Semurg Vulnerability Disclosure](https://apis.io/security/semurg-io/semurg-io-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Semurg Plans Pricing](https://apis.io/plans/semurg-io/semurg-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Semurg Rate Limits](https://apis.io/rate-limits/semurg-io/semurg-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://semurg.io/)
- [Documentation](https://one.semurg.io/develop)
- [Getting started](https://one.semurg.io/install)
- [Pricing](https://one.semurg.io/pricing)
- [Sign up](https://one.semurg.io/cloud)
- [Support](https://one.semurg.io/contact)
- [Blog](https://one.semurg.io/blog)
- [Terms of service](https://one.semurg.io/terms)
- [Privacy policy](https://one.semurg.io/privacy)
- [GitHub](https://github.com/One-Semurg)
- [Status](https://one.semurg.io/status)

## API Evangelist rating

**Kin Score 65.4** — strong · rubric 0.43.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 78.3 |
| Contract quality | 62.1 |
| Contract governance | 79.1 |
| Operational transparency | 42.9 |
| Developer ergonomics | 62.1 |
| Access clarity | 59.1 |

**Agent readiness 32.1** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | half (partial credit) |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |

**Regulatory alignment 33.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/semurg-io/](https://apis.io/providers/semurg-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Semurg: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/semurg-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
