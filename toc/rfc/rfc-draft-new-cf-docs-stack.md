# Meta
[meta]: #meta
- Name: Cloud Foundry Documentation Modernization
- Start Date: 2026-10-01
- Author(s): @johha @ZPascal @Dominik23
- Status: Draft
- RFC Pull Request: https://github.com/cloudfoundry/community/pull/1642
- Affected Component(s): CF Documentation, all Working Groups maintaining documentation


## Summary

This RFC proposes migrating the Cloud Foundry documentation (CF, UAA API, CredHub API) from the current Ruby/ERB HTML build system to a Markdown-first static site generator (Docusaurus or equivalent) hosted on GitHub Pages. The goals are to lower the contribution barrier, re-enable full-text search, cut hosting costs, and give the community full ownership of the documentation pipeline. Two exploratory proofs of concept support discussion and alignment during RFC review (see [Proof of Concept for RFC Review](#proof-of-concept-for-rfc-review)). The CF API references (`v2-apidocs.cloudfoundry.org` and `v3-apidocs.cloudfoundry.org`) are out of scope: they are component-level documentation that stays with the team that builds them, and the new site links to them.

## Problem

The current CF documentation system has accumulated several issues:

- **Authoring friction:** Docs are written in ERB/Ruby templates and a custom HTML pipeline — a significant barrier for contributors unfamiliar with the toolchain. Most modern projects use plain Markdown.
- **No feedback loop:** There is no easy way to preview rendered docs locally without a complex environment.
- **Search is broken or disabled:** Full-text search is absent or degraded, harming discoverability.
- **Poor SEO and AI-agent compatibility:** The output is not optimized for search-engine indexing or consumption by AI developer tools.
- **Versioning is unclear:** There is no defined model for tracking what applies to which CF release.
- **Hosting costs and access:** Publishing depends on infrastructure outside the community GitHub organization, raising cost, access, and governance concerns.
- **Unclear contributor scope:** It is unclear which repositories feed the public docs and which teams maintain them.
- **Working Groups not informed of doc changes:** Cross-WG contributors already commit to the docs repos today, but there is no mechanism to notify the relevant WG when their area changes.

## Proposal

### 1. Migrate to Markdown and a Modern Static Site Generator

The CF documentation SHOULD be rewritten in plain Markdown and managed by **Docusaurus** (v3 or newer, MIT-licensed, widely adopted in the CNCF ecosystem) _or an equivalent_ static site generator. Docusaurus is the recommended choice and Phase 2 validates it.

The chosen toolchain MUST provide:

- Markdown authoring with no custom templating language; reusable components and snippets (in Docusaurus: MDX) replace ERB templating
- Full-text search, through a hosted service or a self-hosted index; the migration team chooses the backend
- Clear, easy-to-maintain navigation that helps readers, including first-time CF users, find their way through the documentation
- A one-command local development server
- SEO-friendly output (structured metadata, canonical URLs, sitemap) and AI-agent-friendly crawlable HTML, optionally an `/llms.txt` index
- Handling of HTML tables, including column-width specification
- Variables for values that repeat across pages, in a way that is transparent to contributors
- Code snippets of various types (shell, console, json, yaml) displayed by language with a copy button
- Automated checks for document structure and broken links on every pull request, which MUST pass before merge

Existing content MUST be supported using standard formatting wherever possible, with custom HTML and layouts only where standard formatting is insufficient. The Docs WG owns and approves shared tooling and extensions. Other Working Groups MUST NOT add extensions without Docs WG approval.

### 2. Deployment: GitHub Pages with Full Community Access

The documentation site MUST be deployed to GitHub Pages under the `cloudfoundry` GitHub organization:

- **No additional hosting cost:** GitHub Pages serves static sites from public repositories at no extra charge, within its [usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). Search SHOULD NOT add recurring cost, for example by using a self-hosted static index (Pagefind, lunr.js) or Algolia's free DocSearch.
- **Full community visibility:** deployment is driven by a GitHub Actions workflow in a public repository.
- **Automatic publishing:** merging an approved change into the main branch builds and publishes the site automatically.
- **Access model mirrors existing patterns:** repository access SHOULD follow the GitHub Teams pattern established for Concourse and other CF org repos (see RFC-0014), removing any dependency on CFF staff. Docs WG approvers and leads SHOULD be able to trigger publishing of approved content.

#### Domain Handling

- `docs.cloudfoundry.org` MUST remain functional during and after migration.
- During transition, a redirect or reverse-proxy MAY serve the new site while DNS is updated.
- Once stable, the DNS CNAME SHOULD point to the GitHub Pages endpoint.
- Old deep-link URLs MUST be handled via redirect configuration to avoid broken links.

### 3. Single Documentation Repository

The new CF documentation lives in **one single repository**: all content is authored, reviewed, built, and published from it, and Working Groups maintain their areas directly within it. It removes the "which repo do I edit?" problem — the URL path of a page maps directly to its file path, and the edit link on every page points straight to the right file. It also keeps navigation and the pages it references in the same PR, instead of today's split between content repos and the separate book repo.

Docs-related content in other repositories is migrated into this repository during Phase 3 (see [Phases](#phases)). Contributors SHOULD be able to navigate between code repositories and their corresponding documentation sources.

The Docs WG approves every merge into the docs repository. Detailed ownership, notification, and review rules are Docs WG policy and are not defined by this RFC, but that policy MUST ensure that the Working Group owning an area is notified of changes to it. If the Docs WG and another Working Group cannot resolve an issue, the Docs WG asks the TOC to help resolve it.

### 4. Documentation Versioning

The documentation initially has only version `1.0`. This RFC does not define a documentation versioning concept. Although the toolchain technically supports multiple versions, a versioning concept MAY be introduced in a follow-up.

### Phases

1. **Discovery (prerequisite):** Identify all repositories feeding the public CF docs and name an owning WG for each section. Led by the Docs WG with input from all WGs.
2. **Initial implementation:** Build a site with a representative subset of CF docs, including the most complex existing pages, with local development, search, GitHub Pages deployment, and the domain redirect strategy. Collect feedback from at least three active contributors, familiarize current docs maintainers with the toolchain, and report any gaps. Results are presented to the Docs WG. If Docusaurus cannot meet a requirement, the migration team MAY choose an alternative.
3. **Full migration:** **One central migration team** converts all content, following documented migration conventions (see below). Existing repositories remain the source of truth until cutover; a sync job, defined by the migration team, carries over changes made there so none are lost. Each owning WG SHOULD review its migrated sections for technical correctness while the migration runs and until the cutover date (see Phase 4).
4. **Cutover and decommission:** The Docs WG sets the cutover date and informs the TOC and all Working Groups, which can review the new docs and raise objections until that date (suggested: at least 4 weeks). Objections the Docs WG cannot resolve with the Working Group concerned go to the TOC (see §3). The new site then goes live at `docs.cloudfoundry.org`. The old build system is archived (not deleted) and the old hosting is decommissioned after a stabilization window (suggested: 90 days).

#### Migration Conventions

To reduce the migration effort, the migration team SHOULD define conventions before bulk conversion and apply them by script (AI tooling MAY assist), so that converted content needs little manual rework. The conventions SHOULD cover at least:

- how ERB variables and partials map to variables and reusable snippets
- how code blocks, admonitions, and tables are converted
- how file paths and navigation are derived from the existing URL structure
- how internal and cross-repository links are rewritten

Constructs the conventions do not cover are listed for manual conversion.

### Suggested Timeline

The Docs WG and the migration team MAY adjust the suggested timeline; the Docs WG communicates changes to all Working Groups.

- **Phase 1 (Discovery):** December 2026 – January 2027
- **Phase 2 (Initial Implementation):** February – March 2027
- **Phase 3 (Full Migration):** Q2–Q3 2027
- **Phase 4 (Cutover):** Q3 2027

## Proof of Concept for RFC Review

These exploratory proofs of concept give reviewers concrete examples of the approach. They do not replace the Phase 2 initial implementation:

- **Docusaurus PoC** (@johha, @ZPascal) — [johha/cf-docs-new](https://github.com/johha/cf-docs-new), live at <https://johha.github.io/cf-docs-new/>. It automatically migrates all 41 files of `docs-cloudfoundry-concepts` from the legacy ERB/book pipeline to Docusaurus 3, regenerating the sidebar, variables, and MDX output from source with a single `npm run gen:all`. It shows the full set of benefits in one place: Markdown/MDX authoring, variables, full-text search, SEO-ready output, and a one-command local preview.
- **Repository-layout comparison** (@norman-abramovitz) — [norman-abramovitz/cf-docs-rfc-proposal](https://github.com/norman-abramovitz/cf-docs-rfc-proposal) builds representative content in both single-repository and separate-repository layouts and confirms that published URLs and links are identical regardless of layout.

## Risks

- **Migration effort:** Converting ERB/HTML to Markdown at scale requires significant up-front work. [Migration conventions](#migration-conventions) and scripted conversion reduce it, and a central migration team does the conversion. If the migration team lacks capacity, the migration may stall.
- **Link rot:** If redirect handling is incomplete, existing documentation links in blog posts, books, and third-party sites will break.
- **Toolchain dependency:** Contributors who want a local preview need the generator's runtime (Node.js for Docusaurus); a Docker-based development option SHOULD be provided as an alternative.
- **Review bottleneck:** A lower contribution barrier may increase PR volume.

## Open Questions

- After initial implementation, do any downstream companies still republish or derive the official CF documentation, and are there compatibility requirements to consider?
- Who owns and staffs discovery, the central migration team, and ongoing technical support for the new stack?
- Who can vet this proposal for the UAA API and CredHub API docs?
- Who owns the `docs.cloudfoundry.org` domain (registrar, DNS, hosting) and can change the DNS records for cutover?
