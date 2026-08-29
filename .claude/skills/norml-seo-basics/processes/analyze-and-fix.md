# Process — Analyze and fix

Use this process when the user asks to run through, set up, connect, configure,
fix, repair, or make a website search-ready.

## 1. Analyze and select first

Perform every read-only step in `processes/analyze-only.md` through evidence
reconciliation. Resolve the selected recipe graph and record the pre-change owner
for every output.

Routine fixes inside selected recipes are authorized by the request. Do not pause
between indexability, metadata, sitemap, Search Console, GTM, consent, GA,
favicon, social, schema, Rank Math, media-alt, and verification steps. Stop only
for `standards/hard-stops.md` or a business/legal/public-claim choice.

## 2. Create the rollback checkpoint

Before production mutation, capture the platform-appropriate equivalents of:

1. database/settings backup outside the public web root;
2. integration/plugin/theme/version inventory;
3. selected pre-change options, metadata, and tag-manager container version;
4. Git remote/branch/status when code exists;
5. rollback path/version in the durable `.seo-basics/seo-basics.md` report.

Never overwrite a previous checkpoint.

## 3. Fix ownership before implementation

Choose one owner for each output and remove/disable duplicates as an explicit
migration. In particular:

- the CMS/admin integration owns the GTM embed;
- GTM owns GA and Clarity delivery;
- one mature SEO owner owns metadata/base schema/sitemap;
- the platform owns its Site Icon;
- approved project assets own favicon/social-image bytes.

On WordPress, never install Rank Math beside an established SEO plugin and never
put GTM/GA/Clarity in theme or repository code.

## 4. Execute recipes in dependency order

For each selected recipe:

1. re-check its inputs and hard stops;
2. apply its platform-specific procedure through the supported API, CLI,
   repository/deployment workflow, or authorized admin surface;
3. verify the live result before starting a dependant;
4. record its owner, safe IDs, changed settings/code, rollback, and result.

Required order for current dependencies:

1. `indexability.md`;
2. `sitemap-and-robots.md`;
3. `google-search-console.md`;
4. `google-tag-manager.md`;
5. `consent-management.md` when selected by a dependant/applicability rule;
6. `google-analytics.md` and/or `microsoft-clarity.md`;
7. `wp-rank-math.md` on WordPress when its applicability rule matches, so the
   metadata/schema owner exists before dependent settings are finalized;
8. independent metadata, favicon, social, schema, and media-alt recipes.

If Rank Math will own social/schema output on a blank WordPress site, establish
that owner before finalizing the corresponding recipe settings, then verify the
recipes independently.

## 5. Complete inherited baseline work

Every full run executes the explicit indexability, metadata,
sitemap-and-robots, and Search Console recipes plus desktop/mobile rendering.

### WordPress additions

Through authorized WordPress REST API, WP-CLI, wp-admin, and the repository's
normal development/deployment workflow as appropriate:

- install/repair the one SEO owner using `wp-rank-math.md` when applicable;
- use `templates/configure-rank-math.php` for reproducible project settings on a
  code-backed site;
- execute `wp-media-alt-text.md`: inspect every Media Library image plus real
  usage, repair only evidence-backed alt gaps, and document intentional blanks;
- configure Site Icon and media through WordPress rather than blind SQL;
- flush only relevant sitemap/rewrite/object/page/CDN caches;
- verify official plugin checksums after installation/update.

The Rank Math config script may store reproducible SEO settings. It must never
contain GTM, GA, or Clarity scripts/IDs.

## 6. Validate locally when code/assets changed

- syntax-check changed code and validate manifest JSON;
- inspect icon/social dimensions, MIME, hashes, and small-size rendering;
- run project build/tests;
- run the WordPress baseline validator locally when that profile applies;
- render desktop/mobile and capture console/page/resource failures.

Fix failures before deployment.

## 7. Commit, push, and deploy code atomically

1. Review `git status` and the targeted diff.
2. Stage only paths changed by this run.
3. Commit with a Conventional Commit whose body explains ownership.
4. Push the exact commit to the canonical GitHub remote.
5. Deploy through the project's documented deployment workflow.

Production code may not precede Git. Admin-managed integration values are not
copied into theme code to create a commit; record their safe identifiers and
owner in `.seo-basics/seo-basics.md` and preserve the admin system as owner.

## 8. Apply production platform settings

Use the verified management surface to install/activate integrations, save
options, import approved media, run idempotent configuration, and purge relevant
caches. Do not use an unapproved browser takeover when a supported API/CLI exists.

GTM workspace/tag publication is its own production mutation: use Preview first,
publish a named version, and retain the prior version for rollback.

## 9. Run production acceptance

Execute every applicable check in `qa/acceptance-contract.md` and each selected
recipe. Inspect source and network counts directly. One visually correct result is
not enough when two systems emit it.

On WordPress, run `scripts/validate-baseline.mjs` with expected schema and approved
asset hashes. Then run the recipe-specific GTM/GA/Clarity browser/network checks.

Any required failure keeps the task in progress. Repair and rerun rather than
reporting completion with a caveat.

## 10. Persist and hand off

Update:

- `{project-root}/.seo-basics/seo-basics.md` from the template;
- the target's existing activity/change log when its own instructions require it;
- application/theme architecture docs declaring owners;
- code changelog when code changed.

Record exact integration/plugin versions, safe IDs, live URLs, selected recipes,
schema types, sitemap policy, config paths, backup/rollback, GTM versions,
commit/deploy results, QA summary, and open blocks. Never store secrets or broad
sensitive option dumps.
