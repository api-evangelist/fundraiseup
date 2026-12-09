# Fundraise Up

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

Fundraise Up is an online donation and fundraising platform for nonprofits that optimizes the digital giving experience to increase conversion and recurring revenue. Its REST API gives programmatic access to fundraising data - donations, recurring plans, supporters (donors), and an events audit log - so organizations can process offline and non-digital donations through their Fundraise Up account, combine them with online giving, and sync everything to CRMs, BI tools, and data warehouses. The API is resource-oriented, uses JSON-encoded request bodies, and authenticates with an API key over HTTP Bearer. Base URL is https://api.fundraiseup.com/v1.

**Areas:** Fundraising · Donations · Non-Profit · Payments · Recurring Giving · Donor Management

## Fundraise Up on APIs.io

Everything profiled for Fundraise Up is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/fundraiseup/](https://apis.io/providers/fundraiseup/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Fundraise Up Events API](https://apis.io/apis/fundraiseup/fundraiseup-events-api/) — Audit-log events across donations, recurring plans, tributes, and supporters.
- [Fundraise Up Recurring Plans API](https://apis.io/apis/fundraiseup/fundraiseup-recurring-plans-api/) — Recurring donation plans modeling a supporter's ongoing giving.
- [Fundraise Up Supporters API](https://apis.io/apis/fundraiseup/fundraiseup-supporters-api/) — Donor records (Fundraise Up calls donors "supporters").
- [Fundraise Up Access links API](https://apis.io/apis/fundraiseup/fundraiseup-access-links-api/) — The Access link object represents link that grant supporter access to their Donor Portal.
- [Fundraise Up Campaigns API](https://apis.io/apis/fundraiseup/fundraiseup-campaigns-api/) — The Campaign object represents a fundraising campaign. Every donation connects to a campaign. It includes settings such as enabled donation frequencies,…
- [Fundraise Up Designation configurations API](https://apis.io/apis/fundraiseup/fundraiseup-designation-configurations-api/) — The Designation configuration object represents a single designation configuration.
- [Fundraise Up Designation groups API](https://apis.io/apis/fundraiseup/fundraiseup-designation-groups-api/) — The Designation group object represents a container for related designations and other designation groups in your Fundraise Up account.
- [Fundraise Up Designations API](https://apis.io/apis/fundraiseup/fundraiseup-designations-api/) — The Designation object represents a fund allocation for a donation, such as restricted or unrestricted giving.
- [Fundraise Up Fundraisers API](https://apis.io/apis/fundraiseup/fundraiseup-fundraisers-api/) — The Fundraiser object represents a supporter-created fundraising page linked to a campaign. You can create Fundraisers through the API, update them, and…
- [Fundraise Up Upgrade links API](https://apis.io/apis/fundraiseup/fundraiseup-upgrade-links-api/) — The Upgrade link object represents a one-time link that directs a supporter to a page where they can start a recurring plan based on their original one-time…
- [Fundraise Up Donations API](https://apis.io/apis/fundraiseup/fundraiseup-donations-api/) — The Donation object represents a single donation. It can be either a one-time donation or an installment as part of a recurring plan. You can create…
- [Fundraise Up Subaccounts API](https://apis.io/apis/fundraiseup/fundraiseup-subaccounts-api/) — The Subaccount object represents a child account of your Fundraise Up account. You can create subaccounts through the API, update them, and retrieve…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Fundraiseup Webhooks](https://apis.io/asyncapis/fundraiseup/fundraiseup-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [fundraiseup](https://apis.io/servers/fundraiseup/fundraiseup/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Fundraise Up Agentic Access](https://apis.io/agentic-access/fundraiseup/fundraiseup-agentic-access/)

#### JSON Schema (36)

The data models the API reads and writes.

- [AssignDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-assign-designations-request/)
- [AssignDesignationsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-assign-designations-response/)
- [BatchAssignDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-batch-assign-designations-request/)
- [BatchAssignDesignationsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-batch-assign-designations-response/)
- [BatchCreateDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-batch-create-designations-request/)
- [BatchDeleteDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-batch-delete-designations-request/)
- [BatchUnassignDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-batch-unassign-designations-request/)
- [BatchUnassignDesignationsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-batch-unassign-designations-response/)
- [BatchUpdateDesignationsRequest](https://apis.io/schemas/fundraiseup/fundraiseup-batch-update-designations-request/)
- [CampaignDetailResponse](https://apis.io/schemas/fundraiseup/fundraiseup-campaign-detail-response/)
- [CampaignFullResponse](https://apis.io/schemas/fundraiseup/fundraiseup-campaign-full-response/)
- [CampaignsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-campaigns-response/)
- [CreateDesignationRequest](https://apis.io/schemas/fundraiseup/fundraiseup-create-designation-request/)
- [CreateDonationRequest](https://apis.io/schemas/fundraiseup/fundraiseup-create-donation-request/)
- [CreateFundraiserRequest](https://apis.io/schemas/fundraiseup/fundraiseup-create-fundraiser-request/)
- [Designation](https://apis.io/schemas/fundraiseup/fundraiseup-designation/)
- [DesignationConfigurationResponse](https://apis.io/schemas/fundraiseup/fundraiseup-designation-configuration-response/)
- [DesignationConfigurationsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-designation-configurations-response/)
- [DesignationGroupResponse](https://apis.io/schemas/fundraiseup/fundraiseup-designation-group-response/)
- [DesignationGroupsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-designation-groups-response/)
- [DonationResponse](https://apis.io/schemas/fundraiseup/fundraiseup-donation-response/)
- [DonorAuthLinkResponse](https://apis.io/schemas/fundraiseup/fundraiseup-donor-auth-link-response/)
- [EventsResponse](https://apis.io/schemas/fundraiseup/fundraiseup-events-response/)
- [FundraisersResponse](https://apis.io/schemas/fundraiseup/fundraiseup-fundraisers-response/)
- [GetDonorAuthLinkByCustomerKeyBody](https://apis.io/schemas/fundraiseup/fundraiseup-get-donor-auth-link-by-customer-key-body/)
- …and 11 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Fundraiseup Context](https://apis.io/jsonld/fundraiseup/fundraiseup-context/)

#### Collections (6)

Postman and Open Collection request collections.

- [Fundraise Up REST API](https://apis.io/collections/fundraiseup/open-fundraiseup/)
- [Fundraise Up REST Donations API](https://apis.io/collections/fundraiseup/open-fundraiseup-donations-api/)
- [Fundraise Up REST Donations Donor Portal API](https://apis.io/collections/fundraiseup/open-fundraiseup-donor-portal-api/)
- [Fundraise Up REST Donations Events API](https://apis.io/collections/fundraiseup/open-fundraiseup-events-api/)
- [Fundraise Up REST Donations Recurring Plans API](https://apis.io/collections/fundraiseup/open-fundraiseup-recurring-plans-api/)
- [Fundraise Up REST Donations Supporters API](https://apis.io/collections/fundraiseup/open-fundraiseup-supporters-api/)

#### Overlays (11)

OpenAPI overlays, including conversational phrasing for each operation.

- [Fundraise Up Access Links Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-access-links-api-phrasing-overlay/)
- [Fundraise Up Campaigns Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-campaigns-api-phrasing-overlay/)
- [Fundraise Up Designation Configurations Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-designation-configurations-api-phrasing-overlay/)
- [Fundraise Up Designation Groups Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-designation-groups-api-phrasing-overlay/)
- [Fundraise Up Designations Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-designations-api-phrasing-overlay/)
- [Fundraise Up Donations Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-donations-api-phrasing-overlay/)
- [Fundraise Up Events Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-events-api-phrasing-overlay/)
- [Fundraise Up Fundraisers Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-fundraisers-api-phrasing-overlay/)
- [Fundraise Up Recurring Plans Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-recurring-plans-api-phrasing-overlay/)
- [Fundraise Up Supporters Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-supporters-api-phrasing-overlay/)
- [Fundraise Up Upgrade Links Api Phrasing Overlay](https://apis.io/overlays/fundraiseup/fundraiseup-upgrade-links-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Fundraise Up API Rules](https://apis.io/rules/fundraiseup/fundraiseup-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Fundraise Up Authentication](https://apis.io/security/fundraiseup/fundraiseup-authentication/)
- [Fundraise Up Domain Security](https://apis.io/security/fundraiseup/fundraiseup-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Fundraise Up Plans Pricing](https://apis.io/plans/fundraiseup/fundraiseup-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Fundraise Up Rate Limits](https://apis.io/rate-limits/fundraiseup/fundraiseup-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Fundraise Up Finops](https://apis.io/finops/fundraiseup/fundraiseup-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://fundraiseup.com)
- [Documentation](https://fundraiseup.com/docs/)
- [Getting started](https://fundraiseup.com/docs/onboarding)
- [API reference](https://fundraiseup.com/llms.txt)
- [Pricing](https://fundraiseup.com/pricing/)
- [Support](https://fundraiseup.com/support/)
- [Changelog](https://fundraiseup.com/docs/changelog/)
- [Blog](https://fundraiseup.com/blog/)
- [Security](https://fundraiseup.com/platform/security/)
- [Terms of service](https://fundraiseup.com/terms/)
- [Privacy policy](https://fundraiseup.com/privacy/)
- [GitHub](https://github.com/fundraiseup)
- [Status](https://status.fundraiseup.com/)

## API Evangelist rating

**Kin Score 29.0** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 57.8 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 32.1 |
| Access clarity | 4.3 |

**Agent readiness 54.0** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | full |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | yes |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 5.4** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/fundraiseup/](https://apis.io/providers/fundraiseup/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Fundraise Up: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/fundraiseup/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
