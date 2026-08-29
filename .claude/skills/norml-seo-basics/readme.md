# norml-seo-basics

> Makes a public website mechanically search-ready through 14 dependency-aware recipes, two operating modes, live verification, and one durable local baseline report.

## The problem

Launch-level SEO is usually handled as a pile of unrelated settings: somebody toggles indexability,
another plugin emits metadata, Analytics is installed twice, the sitemap in `robots.txt` does not
match Search Console, and nobody records which account or system owns the result.

Those ad hoc fixes make the next launch harder because ownership, dependencies, consent, rollback,
and live verification are scattered. A green admin setting is not proof that the public page is
correct.

Norml SEO Basics turns the launch baseline into a recipe graph. It inventories current owners,
expands real dependencies, audits or fixes only the selected concerns, verifies the public result,
and records one reproducible state in `.seo-basics/seo-basics.md`.

## How to use it

| When you want to… | Say something like… |
|---|---|
| Audit the whole launch baseline without changes | *"Audit SEO basics for https://example.com. Analyze only."* |
| Fix the safe baseline failures | *"Run SEO basics for https://example.com and fix the in-scope failures."* |
| Check indexability and search ownership | *"Check indexability, Search Console, and Bing for this site."* |
| Set up the tag stack correctly | *"Set up GTM, consent, Google Analytics, and Clarity without duplicates."* |
| Repair sitemap and robots alignment | *"Fix the canonical sitemap and robots.txt, then verify both webmaster properties."* |
| Establish social/identity basics | *"Set up the favicon, social card, and truthful base schema."* |
| Review a WordPress baseline | *"Audit Rank Math, Media Library alt text, and the WordPress SEO baseline."* |
| Recheck an existing report | *"Re-run SEO basics and reconcile the current site with .seo-basics/seo-basics.md."* |

## A typical run

1. Open a terminal runtime in the website project and provide the exact public URL.
2. The skill resolves the canonical host, platform, project instructions, deployment path, and
   available read/write surfaces.
3. It inventories public output and current owners, then selects the full baseline or named recipes
   plus their recursive dependencies.
4. Analyze-only mode writes findings without mutation. Fix mode creates a rollback checkpoint and
   executes recipes in dependency order through supported API, CLI, repository, or admin surfaces.
5. It validates source, live HTTP, browser/network behavior, assets, schema, sitemap/robots,
   provider state, and WordPress specifics where applicable.
6. It writes `.seo-basics/seo-basics.md` and machine evidence under `.seo-basics/qa/`, containing
   safe identifiers but no secrets.

---

## Details

### The 14 recipes

| Concern | Full baseline | Depends on |
|---|---|---|
| Indexability | Required | — |
| Core metadata | Required | — |
| Sitemap and robots | Required | Indexability |
| Google Search Console | Required unless opted out | Sitemap and robots |
| Bing Webmaster Tools | Required unless opted out | Sitemap and robots |
| Google Tag Manager | Required unless opted out | — |
| Consent management | Conditional | Google Tag Manager |
| Google Analytics | Required unless opted out | Google Tag Manager + consent |
| Microsoft Clarity | Recommended when approved | Google Tag Manager + consent |
| Favicon | Required | — |
| Social-sharing image | Required | — |
| Base schema | Required | — |
| WordPress media alt text | Conditional | — |
| WordPress Rank Math | Conditional | — |

For a named integration, the skill selects only that recipe and its dependencies. For a full run,
it executes every required recipe, evaluates recommended recipes, and adds conditional recipes only
when their evidence-backed applicability rule matches.

Every result is one of:

- `PASS` — correct, live, and owned once;
- `FIX` — safe in-scope repair;
- `BLOCKED` — required input or safe target is missing;
- `SKIP` — optional/recommended integration is not provisioned;
- `N/A` — the applicability rule does not match, with evidence.

### Why dependency order matters

The search-ownership chain is:

```text
indexability
└── sitemap-and-robots
    ├── google-search-console
    └── bing-webmaster-tools
```

The measurement chain is:

```text
google-tag-manager
└── consent-management
    ├── google-analytics
    └── microsoft-clarity
```

The skill does not submit a failing sitemap or publish analytics before the selected consent state
is implemented and testable.

### What it checks

The shared acceptance contract covers:

- exact environment, rollback, Git/deploy parity, and one owner per output;
- GTM, Google Analytics, Clarity, consent state, Search Console, and Bing ownership;
- PHP/manifest/assets/plugin checks when relevant;
- title, description, robots, canonical, H1, language, viewport, Open Graph, and Twitter output;
- favicon family, manifest, approved social-card bytes, and root fallback;
- parsed connected schema with stable IDs and visible-fact parity;
- canonical sitemap, sampled children, WordPress duplicate prevention, and `robots.txt`;
- desktop and 375px rendering, console/resources, cache-purged repeat, and visible alt text;
- final agreement between the report, source, platform/admin state, and public response.

### WordPress profile

WordPress adds these controls:

- `home`, `siteurl`, `blog_public`, locale, permalink, and front-page review;
- one mature SEO-plugin owner; Rank Math free is the blank-site default candidate, not a forced
  migration from Yoast, SEOPress, AIOSEO, or custom output;
- an admin-managed GTM integration—never theme/repository loader code;
- Google Analytics and Clarity through GTM, with Rank Math Analytics off when GTM owns GA;
- Site Icon, approved favicon/social assets, and a valid root `/favicon.ico`;
- truthful Organization-or-Person, WebSite, and WebPage schema without duplicate IDs;
- one sitemap index and matching `robots.txt` pointer;
- complete Media Library alt-text review with intentional decorative blanks documented;
- official plugin checksums and an optional idempotent Rank Math configuration script.

WordPress operations use the supported surface available to the project: REST API, WP-CLI,
repository/deployment workflow, or wp-admin. Missing access blocks the affected recipe rather than
triggering a guessed workaround.

### Inside the installed skill

```text
norml-seo-basics/
├── SKILL.md
├── install.md
├── recipes/
│   └── 14 one-concern procedures
├── processes/
│   ├── analyze-only.md
│   └── analyze-and-fix.md
├── standards/
│   ├── baseline-contract.md
│   └── hard-stops.md
├── scripts/
│   ├── validate-recipes.mjs
│   └── validate-baseline.mjs
├── qa/
│   └── acceptance-contract.md
└── templates/
    ├── baseline-report.md
    ├── recipe.md
    └── configure-rank-math.php
```

`SKILL.md` is the runtime router. `recipes/` owns individual concerns,
`processes/` changes behavior by authorization mode, `standards/` defines the shared floor,
`scripts/` provides deterministic checks, and `qa/` decides whether the run is complete.

This installed-package tree is separate from the project output:

```text
{project-root}/.seo-basics/
├── seo-basics.md
└── qa/
    └── live-validation.json
```

### Inputs and access

Analyze-only mode needs the exact public URL and can start without authenticated access. Depending
on the platform and selected recipes, fix mode may also need:

- the website repository and deployment workflow;
- platform/CMS API, CLI, or admin access;
- authorized WordPress REST/WP-CLI access;
- Google Search Console, Tag Manager, and Analytics access;
- Bing Webmaster Tools access;
- authoritative DNS access for durable verification;
- approved favicon/social identity assets;
- an approved consent/privacy decision.

Provider authentication uses provider-managed OAuth/login or the OS protected credential store.
The user completes unavoidable login, MFA, consent, DNS, and account-owner actions outside chat.
Secret values never go in chat, command arguments, the project repo, `.seo-basics/`, or evidence.

### Honest limits

This skill does not:

- perform a full technical SEO crawl or Core Web Vitals investigation;
- research keywords, competitors, search intent, or content opportunities;
- write a bulk metadata/content program;
- implement advanced product/local/custom-post-type schema architecture;
- decide legal/privacy requirements or invent a consent model;
- invent identity, offers, reviews, addresses, social profiles, keywords, or analytics IDs;
- create duplicate search/analytics properties because access to the existing owner is missing;
- take over an unsupported browser path when a provider API/CLI exists.

### Where things live

| Item | Path |
|---|---|
| Installed runtime entry | `.claude/skills/norml-seo-basics/SKILL.md` (or runtime adapter equivalent) |
| Recipe catalog | `.claude/skills/norml-seo-basics/recipes/` |
| Durable site report | `{project-root}/.seo-basics/seo-basics.md` |
| Machine evidence | `{project-root}/.seo-basics/qa/` |
| Report template | `templates/baseline-report.md` |
| Live validator | `scripts/validate-baseline.mjs` |

### When something blocks

- **Canonical target is ambiguous** — reconcile redirects, canonical output, DNS, platform config,
  repository/deployment context, and authorized access before writes.
- **An output has two owners** — inventory both, plan an explicit migration/rollback, deactivate one,
  and prove duplicate output is gone.
- **Provider access is missing** — block only that recipe; do not create a second property or ask for
  a secret in chat.
- **Consent or identity facts are missing** — continue independent mechanical work and mark the
  affected recipe blocked; never invent the decision or brand asset.
- **A required verification fails** — repair and rerun. A failure cannot be relabeled as a warning to
  close the baseline.

---

_Covers SKILL.md v1.0.0 | Last changelog entry: v1.0.0 | Generated: 2026-08-28. If the runtime does something different from this guide, trust `SKILL.md`._
