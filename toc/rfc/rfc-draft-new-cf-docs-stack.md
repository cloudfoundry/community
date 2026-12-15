# Meta
[meta]: #meta
- Name: Cloud Foundry Documentation Modernization
- Start Date: 2026-10-01
- Author(s): @johha @ZPascal @Dominik23
- Status: Draft
- RFC Pull Request: https://github.com/cloudfoundry/community/pull/1642
- Affected Component(s): CF Documentation, all Working Groups maintaining documentation


## Summary

This RFC proposes migrating the Cloud Foundry documentation (CF, UAA API, CredHub API) from the current Ruby/ERB HTML build system to a Markdown-first toolchain hosted on GitHub Pages. The goals are to lower the contribution barrier, re-enable full-text search, cut hosting costs, and give the community full ownership of the documentation pipeline. Two exploratory proofs of concept support discussion and alignment during RFC review (see [Proof of Concept for RFC Review](#proof-of-concept-for-rfc-review)). The CF API references (`v2-apidocs.cloudfoundry.org` and `v3-apidocs.cloudfoundry.org`) are out of scope: they are component-level documentation that stays with the team that builds them, and the new site links to them.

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

### 1. Migrate to Markdown and Docusaurus (or equivalent)

The CF documentation SHOULD be rewritten in plain Markdown and managed by **Docusaurus (or equivalent)**. Docusaurus is the recommended tool (current major version, v3 or newer — maintained by Meta, MIT-licensed, widely adopted in the CNCF ecosystem). Phase 2 validates this choice (see [Phases](#phases)). If Docusaurus cannot meet a requirement, the implementation team MAY propose an alternative for the TOC and the Docs WG to decide. Docusaurus uses MDX for templating and reusable components, replacing the ERB templating.

Docusaurus provides the capabilities the new stack requires:

- Markdown/MDX authoring with no custom templating language
- Built-in full-text search (e.g., Algolia DocSearch or a self-hosted option such as Pagefind or lunr.js)
- Clear, easy-to-maintain navigation that helps readers, including first-time CF users, find their way through the documentation
- A one-command local development server (`npm start`)
- A lightweight component system (admonitions, tabs, reusable MDX partials/snippets) that does not require Ruby or ERB
- SEO-friendly output (structured metadata, canonical URLs, sitemap) and AI-agent-friendly crawlable HTML, optionally an `/llms.txt` index
- Handling of HTML tables, including column-width specification
- Variables for values that repeat across pages, in a way that is transparent to contributors
- Code snippets of various types (shell, console, json, yaml) displayed by language with a copy button

The migration SHOULD use a phased approach (see [Phases](#phases)).

### 2. Deployment: GitHub Pages with Full Community Access

The documentation site MUST be deployed to GitHub Pages under the `cloudfoundry` GitHub organization:

- **No hosting cost expected:** GitHub Pages is available for public repositories, and search can run from static files on the site or use Algolia's free DocSearch program.
- **Full community visibility:** deployment is driven by a GitHub Actions workflow in a public repository.
- **Access model mirrors existing patterns:** repository access SHOULD follow the GitHub Teams pattern established for Concourse and other CF org repos (see RFC-0014), removing any dependency on CFF staff. Docs WG approvers and leads SHOULD be able to trigger publishing of approved content.

#### Domain Handling

- `docs.cloudfoundry.org` MUST remain functional during and after migration.
- During transition, a redirect or reverse-proxy MAY serve the new site while DNS is updated.
- Once stable, the DNS CNAME SHOULD point to the GitHub Pages endpoint.
- Old deep-link URLs MUST be handled via redirect configuration to avoid broken links.

### 3. Contribution Workflow and PR Automation

To sustain documentation quality without overburdening maintainers, the following SHOULD be adopted:

#### Repository Structure

The new CF documentation lives in **one single repository**: all content is authored, reviewed, built, and published from it, and Working Groups maintain their areas directly within it. This is a deliberate choice. It removes the "which repo do I edit?" problem — the URL path of a page maps directly to its file path, and the edit link on every page points straight to the right file with no lookup. It also keeps navigation and the pages it references in the same PR, instead of today's split between content repos and the separate book repo.

Docs-related content in other repositories is migrated into this repository during Phase 3 (see [Phases](#phases)).

Contributors SHOULD be able to navigate between code repositories and their corresponding documentation sources.

#### Ownership and Review

The Docs WG approves every merge into the docs repository. The Working Group that owns an area is notified of changes to it and MAY review them, but its review is not required to merge. The Docs WG defines the review process and how notifications work.

#### Automation

- Automated checks for document structure and broken links MUST run on every PR and pass before merge. Approvers SHOULD also be able to trigger these checks on demand.
- Spell-checking is planned as a follow-up, using a shared dictionary for CF and technical terms maintained by the Docs WG.

### 4. Documentation Versioning

The documentation initially has only version `1.0`. This RFC does not define a documentation versioning concept. Although the toolchain technically supports multiple versions, a versioning concept MAY be introduced in a follow-up.

### 5. Extension and Customization

The new toolchain MUST support existing documentation content using standard formatting wherever possible. Custom HTML and layouts SHOULD be used only where standard formatting is insufficient. The Docs WG owns and approves shared tooling; contributors MUST NOT need to develop it themselves.

Initial implementation MUST validate the most complex existing pages and report any gaps.

### Phases

- **Phase 1: Discovery.** List every repository that feeds the public docs, and name an owning Working Group for each section. Led by the TOC with input from all Working Groups.
- **Phase 2: Initial implementation.** Build a site with a representative subset of the docs, and validate the tool, search, deployment and redirects. Results are presented to the TOC and the Docs WG.
- **Phase 3: Full migration.** One central migration team converts the remaining content using shared conventions, and the owning Working Groups review their sections. The existing repositories remain the source of truth until cutover.
- **Phase 4: Cutover.** The new site goes live at `docs.cloudfoundry.org` once all affected Working Groups confirm that their content is migrated. The old build system is archived, and the old hosting is shut down after a stabilization period.

The Docs WG publishes a detailed plan and timeline after this RFC is accepted. All affected Working Groups MUST agree to the timeline before Phase 3 begins.

## Proof of Concept for RFC Review

The following small, exploratory proofs of concept were created to make this RFC easier to discuss and give reviewers concrete examples of the proposed approach. They do not replace the Phase 2 initial implementation:

- **Docusaurus PoC** (@johha, @ZPascal) — [johha/cf-docs-new](https://github.com/johha/cf-docs-new), live at <https://johha.github.io/cf-docs-new/>. It automatically migrates all 41 files of `docs-cloudfoundry-concepts` from the legacy ERB/book pipeline to Docusaurus 3, regenerating the sidebar, variables, and MDX output from source with a single `npm run gen:all`. It shows the full set of benefits in one place: Markdown/MDX authoring, variables, full-text search, SEO-ready output, and a one-command local preview.
- **Repository-layout comparison** (@norman-abramovitz) — [norman-abramovitz/cf-docs-rfc-proposal](https://github.com/norman-abramovitz/cf-docs-rfc-proposal) builds representative content in both single-repository and separate-repository layouts and confirms that published URLs and links are identical regardless of layout.

## Risks

- **Migration effort:** Converting ERB/HTML to Markdown at scale requires significant up-front work. Shared conversion conventions and scripts reduce it, and a central migration team does the conversion. If a Working Group is short on time, the Docs WG can do the work for its sections, but we are hopeful that each Working Group will have time to make adjustments and approve.
- **Link rot:** If redirect handling is incomplete, existing documentation links in blog posts, books, and third-party sites will break.
- **JavaScript dependency:** Docusaurus requires Node.js. Contributors who work without a JavaScript toolchain will need to install it; a Docker-based development option SHOULD be provided as an alternative.
- **Review bottleneck:** More contributor access may increase PR volume. Notifications mitigate but do not eliminate this.

## Open Questions

- After initial implementation, do any downstream companies still republish or derive the official CF documentation, and are there compatibility requirements to consider?
- Which search backend (Algolia DocSearch, Pagefind, or lunr.js) should back the Docusaurus site?
- Who owns and staffs discovery, the central migration team, and ongoing technical support for the new stack?
- Who can vet this proposal for the UAA API and CredHub API docs?
- Who owns the `docs.cloudfoundry.org` domain (registrar, DNS, hosting) and can change the DNS records for cutover?
