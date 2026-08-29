# Process — Analyze only

Use this process when the user asks to audit, inspect, check, analyze, or report
on SEO basics without requesting changes.

## 1. Resolve context, platform, and access

1. Resolve the exact public target from the supplied URL, redirects, canonical
   output, platform configuration, DNS, and repository context when available.
2. Read project instructions, SEO docs, deployment/CI, and platform knowledge.
3. Identify the CMS/platform and available read-only API, CLI, repository, or
   admin access before selecting platform-specific recipes.
4. On WordPress, collect a read-only capability inventory through authorized
   WP-CLI, REST API, repository, or admin access. Do not invent missing access.
5. State that the run is read-only. Do not install integrations/plugins, change
   options, publish GTM versions, purge caches, upload media, edit files, or deploy.

## 2. Resolve the recipe graph

Select recipes from the request. For a full baseline, use the catalog in
`SKILL.md`; for a named integration, select only that recipe and its recursive
dependencies. Read every selected recipe completely and build the ordered ledger:

| Recipe | Why selected | Dependency | Applicability | Current owner |
|---|---|---|---|---|
|  |  |  |  |  |

Do not mark an analytics recipe `PASS` merely because an ID exists in an admin
screen. Public source/network evidence must prove it.

## 3. Capture four evidence layers

### Public HTTP and rendered source

- final redirect chain, HTTPS/canonical host, response status, and indexability;
- exact counts for title, description, robots, canonical, Open Graph/Twitter,
  icons, manifest, JSON-LD, viewport, H1, and `lang`;
- favicon/social/manifest asset status, MIME, dimensions, and approved bytes;
- `robots.txt`, canonical sitemap index, and representative child sitemaps;
- every visible `GTM-`, GA/Google tag, and Clarity identifier or direct embed.

For the WordPress profile, run:

```bash
node scripts/validate-baseline.mjs https://example.com \
  --expect-schema=Organization,WebSite,WebPage \
  --json=.seo-basics/qa/live-validation.json
```

Adjust expected schema only from visible/project facts.

### Browser and network

Use an isolated browser context; never take over the user's current tab.

- record GTM loader and noscript counts plus the actual container ID;
- inspect GTM/GA/Clarity requests and duplicate page-view/tag firing;
- use Tag Assistant Preview when access is available without publishing changes;
- capture console/page errors, failed resources, desktop/mobile rendering, and
  horizontal overflow.

### Platform/runtime

Capture the applicable admin/integration state without mutation.

On WordPress, through authorized WP-CLI, REST API, repository, or read-only admin
access, collect:

- core/PHP version, URLs, `blog_public`, front-page mode, locale, permalinks;
- active/must-use plugins, theme, GTM/SEO/cache/security integrations;
- GTM4WP option owner without dumping unrelated options;
- Site Icon, relevant SEO settings, homepage meta, schema/sitemap modules;
- every image attachment and current `_wp_attachment_image_alt` plus real usage.

For another platform, capture the equivalent site-wide integration, favicon,
metadata, schema, sitemap, and analytics settings through its supported manager.

### Source and Git

Read-only inspect the source-of-truth repo for assets, manifest, metadata/schema
owners, deploy contract, branch/remote/status, and direct third-party embeds.
On WordPress, explicitly prove the theme/repository contains no GTM container,
loader, noscript iframe, direct GA, or direct Clarity implementation.

## 4. Reconcile evidence

Build the ownership table and score every selected recipe and baseline-contract
row `PASS`, `FIX`, `BLOCKED`, `SKIP`, or `N/A`.

Order remediation by dependency:

1. exact target, platform, and indexability;
2. duplicate ownership;
3. metadata and sitemap/robots;
4. Search Console property and sitemap submission;
5. GTM container;
6. consent decision/CMP/Consent Mode when applicable;
7. GTM-dependent GA and optional Clarity;
8. social/favicon/schema;
9. WordPress-specific Rank Math and Media Library gaps;
10. documentation and CI verification.

Do not estimate hours or cost.

## 5. Write the report

Create/update `{project-root}/.seo-basics/seo-basics.md` using
`templates/baseline-report.md`. Migrate current evidence from an existing
`wordpress-baseline.md` when present; do not maintain both as canonical.

The chat handoff contains only target, platform, read-only mode, overall result,
recipe/dependency matrix, critical ownership/indexability problems, artifact
path, and the owning person/system for deeper work. Do not mutate the site or imply
the fixes were applied.
