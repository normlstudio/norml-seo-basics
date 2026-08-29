---
name: norml-seo-basics
version: 1.0.0
description: >
  Make a public website mechanically search-ready through a dependency-aware
  launch baseline. Use when the user says "run SEO basics," "make this site
  search-ready," "audit the SEO launch baseline," "connect Search Console or
  Bing Webmaster Tools," "set up Google Tag Manager, Analytics, consent, or
  Clarity," "add favicon/social metadata/basic schema," "review WordPress media
  alt text," or "configure Rank Math." Supports analyze-only and analyze-and-fix
  modes across platforms, with WordPress-specific recipes where applicable. It
  inventories existing owners before changes, runs one concern per recipe,
  verifies public output, and writes a durable local report. It is not a full
  technical SEO audit, keyword-research workflow, content program, or advanced
  schema engagement.
metadata:
  version: "1.0.0"
  author: "Norml Studio"
---

# Norml SEO Basics

Make a new or neglected public website mechanically search-ready through one reusable,
dependency-aware baseline. Each integration or deliverable has one recipe, one owner, one
verification contract, and one rollback path.

## What it covers

The full baseline covers:

1. indexability and canonical-environment agreement;
2. one core metadata owner;
3. one canonical XML sitemap plus matching `robots.txt`;
4. Google Search Console and Bing Webmaster Tools ownership plus sitemap submission;
5. Google Tag Manager as the site's tag-management layer;
6. a recorded consent decision and Consent Mode/CMP implementation when needed;
7. Google Analytics through Google Tag Manager only;
8. favicon, social-sharing image, and truthful base-schema output;
9. Microsoft Clarity through Google Tag Manager when selected;
10. WordPress-specific Rank Math and Media Library alt work when applicable;
11. source, runtime, browser, live-HTTP, and durable-report verification.

It does not replace a full crawl/Core Web Vitals/internal-linking/hreflang audit, keyword research,
bulk metadata program, advanced schema build, or content publishing.

## Runtime boundary

This public edition requires a terminal runtime with local filesystem and command execution. It is
supported in Claude Code, Codex, and Gemini CLI. Analyze-only mode can begin with only a public URL.
Analyze-and-fix mode additionally needs the platform, repository, and provider access required by
the selected recipes.

Do not ask a user to paste a password, token, API key, verification token, private key, or OAuth
credential into chat. Use provider-managed authentication or the operating system's protected
credential store. The user completes unavoidable login, MFA, consent, DNS, and account-owner steps.

## Modes

Infer the mode when the request is clear.

| Mode | Trigger words | May change the target? | Process |
|---|---|---:|---|
| **Analyze only** | audit, inspect, check, analyze, report | No | `processes/analyze-only.md` |
| **Analyze and fix** | run, set up, connect, configure, fix, repair | Yes, inside selected recipes | `processes/analyze-and-fix.md` |

“Run SEO basics” means analyze and fix. A request for one named integration selects that recipe and
its dependencies; it does not silently execute the whole catalog.

## Recipe catalog

Every recipe lives directly under `recipes/`. One file owns one concern.

<!-- recipe-catalog:start -->
| Recipe | Applicability | Full-baseline status | Dependency |
|---|---|---|---|
| `indexability.md` | Every public site; state follows environment intent | Required | — |
| `metadata.md` | Every indexable public site | Required | — |
| `sitemap-and-robots.md` | Every indexable public site | Required | `indexability.md` |
| `google-search-console.md` | Managed public indexable sites unless opted out | Required | `sitemap-and-robots.md` |
| `bing-webmaster-tools.md` | Managed public indexable sites unless opted out | Required | `sitemap-and-robots.md` |
| `google-tag-manager.md` | Every managed public site unless explicitly opted out | Required | — |
| `consent-management.md` | Selected analytics/advertising or policy requires a decision | Conditional | `google-tag-manager.md` |
| `google-analytics.md` | Every managed public site unless explicitly opted out | Required | `google-tag-manager.md`, `consent-management.md` |
| `microsoft-clarity.md` | Sites approved for behavioral analytics | Recommended | `google-tag-manager.md`, `consent-management.md` |
| `favicon.md` | Every public site | Required | — |
| `social-sharing-image.md` | Every public site | Required | — |
| `schema-basics.md` | Every public site | Required | — |
| `wp-media-alt-text.md` | WordPress sites with image attachments | Conditional | — |
| `wp-rank-math.md` | WordPress only; only after ownership review | Conditional | — |
<!-- recipe-catalog:end -->

For a full run, execute every Required recipe, evaluate Recommended recipes, and add every
Conditional recipe whose `applies_when` rule matches. A Recommended recipe without an approved
account or property becomes `SKIP — not provisioned`; never fabricate setup data.

### Dependency resolution

1. Select recipes from the request and full-baseline rules.
2. Read each selected recipe's frontmatter.
3. Add every `depends_on` recipe recursively.
4. Reject missing/circular dependencies, then de-duplicate and order dependencies first.
5. Read every selected recipe completely before touching the target.
6. Record `PASS`, `FIX`, `BLOCKED`, `SKIP`, or `N/A` for every selected recipe.

Google Analytics and Microsoft Clarity never duplicate GTM or consent setup. Their recipes begin
only after the live container passes and consent is `PASS` or evidence-backed `N/A`.

## First run

1. Ask for the exact public URL and whether the request is analyze-only or analyze-and-fix.
2. Resolve the canonical host, platform/CMS, environment, source repository when one exists, and
   the platform/provider access already available to the runtime.
3. Read repository instructions (`AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md`) and deployment
   documentation when present.
4. Create the local report home at `{project-root}/.seo-basics/`; if there is no project root, use a
   clearly named folder in the current working directory after telling the user its path.
5. Inventory current owners and public output before selecting fixes.

The durable report is `.seo-basics/seo-basics.md`; machine evidence belongs under
`.seo-basics/qa/`. The report contains public facts and safe identifiers only—never secret values or
raw authenticated URLs.

## Required reading every run

Resolve the installed `norml-seo-basics` folder first. All relative recipe,
template, script, and QA paths in this guide are relative to that folder, not the
website project's current working directory.

Read completely, in this order:

1. `standards/baseline-contract.md`;
2. the selected mode under `processes/`;
3. `qa/acceptance-contract.md`;
4. `standards/hard-stops.md`;
5. every selected recipe and recursive dependency.

Then read the target project's instructions, deployment contract, existing SEO docs, platform
configuration knowledge, application architecture, and approved messaging/identity sources when
they exist.

## Platform and operation boundary

### All platforms

- Prefer supported API, CLI, and native platform integration surfaces.
- Use an admin/browser surface only when no supported API/CLI completes that recipe and the user has
  authorized the account/site operation.
- Inventory existing integrations before installing another owner.
- Keep one owner per output and preserve mature working owners.
- Respect the target repository's build, backup, deployment, and Git rules.
- Store secrets through provider-managed OAuth or the OS secret store. Never echo secret values,
  place them on a command line, or write them to the report/repository.

### WordPress

- Use WordPress REST API, WP-CLI, or wp-admin according to the operation and available access.
- Use WP-CLI for repeatable options, media, plugin, permalink, cache, and checksum work when SSH or a
  local WordPress environment is already authorized.
- Use the REST API/admin for supported content and media operations when WP-CLI is unavailable.
- Route theme/plugin code through the repository's normal build, Git, and deployment workflow.
- **GTM exception:** use an approved admin-managed integration. On a blank WordPress site,
  GTM4WP is the default candidate after duplicate-owner review. Never paste GTM loader code into a
  theme, child theme, snippets file, mu-plugin, or repository.
- Google Analytics and Microsoft Clarity live inside GTM, not in Rank Math, Site Kit, theme settings,
  or direct page code.
- `wp-rank-math.md` owns WordPress SEO-plugin setup and must not replace a mature working SEO owner.

### Non-WordPress

Use the platform's native site-wide integration/settings surface when it emits the required output
reliably. If no supported admin integration exists, code is allowed only through the repository's
declared source/deployment contract and after the recipe records why the native route is unavailable.

## Baseline workflow

### 0. Resolve the exact target

Record the requested URL, final canonical host, platform/CMS, environment intent, source repository
when present, and deployment path. Confirm the hostname through platform settings or repository
configuration, DNS/redirect evidence, and the live response. Ambiguity is a hard stop for mutations.

### 1. Select recipes and inventory ownership

Resolve the dependency graph, then capture current owners before selecting tools:

| Output | Preferred owner | Duplicate rule |
|---|---|---|
| Indexability/canonical environment | Platform/SEO owner plus actual host/CDN header owner | Public and staging intent may not conflict |
| Core metadata | Existing mature SEO owner | Exactly one title/description/robots/canonical set |
| XML sitemap and robots.txt | Existing mature platform/SEO owner | One canonical index and one pointer |
| Search Console | Existing verified owner/property | Do not create a duplicate because access is missing |
| Bing Webmaster Tools | Existing exact canonical site in the intended Bing user | No scheme/host/slash duplicate |
| GTM container | Native/admin integration | Exactly one loader and one noscript fallback |
| Consent/CMP | Approved CMP/platform plus one consent-initialization owner | Consent Mode is not a second banner |
| Google Analytics | Google tag inside GTM | No direct `gtag.js`, Site Kit, theme, or plugin duplicate |
| Microsoft Clarity | Official tag/template inside GTM | No direct site embed |
| Base schema | Existing mature SEO/schema owner | One connected graph, no duplicate IDs |
| Site icon | Platform/CMS, backed by approved source asset | No default or invented artwork |

Capture live source/network output as well as settings. A saved setting without the intended public
result is not a pass.

### 2. Ground content and identity

Use visible copy and approved target context. Never invent a keyword, legal entity, address, review,
rating, offer, profile, founder, business type, logo, GTM ID, analytics ID, property, or project.

Schema describes visible facts. `FAQPage` needs visible Q&A; `Service` needs a visible service;
`Product`/`Offer` needs current visible product/offer data; `LocalBusiness` needs verified NAP and
real local context. Complex multi-template schema is outside this baseline.

### 3. Produce the plan

Compare current evidence with the baseline contract and selected recipes:

- `PASS` — correct, live, and owned once;
- `FIX` — safe in-scope repair;
- `BLOCKED` — missing required input or unsafe target;
- `SKIP` — optional/recommended recipe is not provisioned;
- `N/A` — applicability does not match, with evidence.

Analyze-only mode writes the report and stops. Analyze-and-fix continues with safe in-scope work,
but never crosses a recipe hard stop.

### 4. Back up before writes

Before production changes to plugins, database/settings, media, permalinks, rewrites, DNS, tags, or
code, capture a dated recoverable backup/version outside the public web root, the current owners and
settings, and the Git starting point when code is involved. Record the rollback reference without
secret values.

### 5. Execute in dependency order

Follow every selected recipe exactly. A recipe is complete only after live verification passes. A
blocked recipe does not authorize a fabricated ID or alternate unapproved install path; continue
independent recipes and report the block.

### 6. Ship code atomically

When code is necessary, run project checks, stage only the relevant paths, commit, push to the
canonical remote, and deploy through the declared workflow. Any production code change must be in
Git. Admin-managed IDs are not copied into source merely to create a commit.

### 7. Verify and persist

Run `qa/acceptance-contract.md` plus each recipe's checks. For a WordPress profile, use:

```bash
node {installed-skill-folder}/scripts/validate-baseline.mjs https://example.com \
  --expect-schema=Organization,WebSite,WebPage \
  --expect-icon-sha256=<approved-icon-digests> \
  --expect-social-sha256=<approved-social-card-digest> \
  --json=.seo-basics/qa/live-validation.json
```

Use browser/network evidence for GTM, GA, consent, and Clarity. Write the final matrix, owners,
changes, verification, rollback, safe identifiers, and remaining blocks to
`.seo-basics/seo-basics.md` using `templates/baseline-report.md`.

## Completion contract

The run is complete only when:

- every selected Required/Conditional recipe is `PASS` or evidence-backed `N/A`;
- dependencies pass before dependants and the recipe validator passes;
- each output has exactly one owner;
- GTM loads once and WordPress source contains no embedded GTM container;
- GA and Clarity, when selected, fire through GTM without a direct duplicate;
- the recorded consent decision and tested tag behavior agree;
- schema parses, has no duplicate IDs, and contains no unsupported claims;
- favicon/social assets return correct MIME, dimensions, and approved bytes;
- the canonical sitemap and `robots.txt` agree;
- the selected Search Console and Bing properties/sites are exact, verified, and use the canonical sitemap;
- desktop and 375px renders pass without change-caused errors or overflow;
- public output, platform state, repository/deployed commit, and local report agree.

Report the target, mode, platform, recipe/dependency matrix, owners, fixes, live verification,
commit/deploy when applicable, rollback, and blocked/skipped items. Never expose credentials or raw
secret-bearing command output.

## Adding a recipe

Copy `templates/recipe.md` to a kebab-case file directly under `recipes/`, use the existing
frontmatter/section order, add it to the catalog and report template, then run:

```bash
node {installed-skill-folder}/scripts/validate-recipes.mjs
```

The validator checks frontmatter, section order, dependencies, cycles, and catalog/report parity.
A failing validator blocks the recipe change.

## Related boundaries

- Full crawl, Core Web Vitals, hreflang, internal linking, and broad technical diagnosis belong to a
  technical SEO audit.
- Keyword targets require real keyword/topic research.
- Advanced page-type schema requires a dedicated schema architecture.
- Bulk metadata and content production require their own content workflow.
