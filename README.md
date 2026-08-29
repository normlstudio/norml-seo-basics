# Norml SEO Basics

Public product name: **Norml SEO Basics**. Installed skill: `norml-seo-basics`.

Make a public website mechanically search-ready through 14 dependency-aware launch recipes. The
skill audits or fixes one owner per output, verifies what the public site actually emits, and keeps a
durable local report so the baseline can be checked again later.

## What it does

- Checks indexability, metadata, canonical URLs, sitemap, and `robots.txt`.
- Connects and verifies Google Search Console and Bing Webmaster Tools without creating speculative
  duplicate properties.
- Establishes Google Tag Manager as the tag layer, records the consent decision, and runs Google
  Analytics and optional Microsoft Clarity through GTM only.
- Verifies favicon, social-sharing image, and truthful base schema.
- Adds WordPress-specific Media Library alt-text and Rank Math recipes when they apply.
- Uses public source, live HTTP, rendered browser/network evidence, provider state, and deterministic
  validators rather than treating saved settings as proof.

## When to reach for it

Use it before launch, after a migration or redesign, or when a neglected site needs a consistent
mechanical SEO baseline. Ask for the full baseline or name one integration; the skill adds only that
recipe's real dependencies.

This is not a full technical SEO audit, keyword-research workflow, bulk metadata/content program, or
advanced schema build.

## How it flows

1. Give it the exact public URL and choose analyze-only or analyze-and-fix.
2. It resolves the canonical host, platform, repository/deployment context, and available access.
3. It inventories the current output owners before selecting recipes.
4. It expands dependencies and records each recipe as `PASS`, `FIX`, `BLOCKED`, `SKIP`, or `N/A`.
5. Fix mode backs up first, changes only selected recipes, and preserves one owner per output.
6. It verifies source, HTTP, browser/network, provider state, assets, schema, sitemap, and Git/deploy
   parity, then writes `.seo-basics/seo-basics.md`.

## Install

Claude Code:

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a claude-code
```

Codex:

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a codex
```

Gemini CLI:

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a gemini-cli
```

Then open the runtime in the website project and say:

> Audit SEO basics for https://example.com. Analyze only.

See [installation and first run](.claude/skills/norml-seo-basics/install.md).

## Inside the skill

```text
.claude/skills/norml-seo-basics/
├── SKILL.md                  # runtime router and baseline workflow
├── recipes/                 # 14 one-concern procedures
├── processes/               # analyze-only and analyze-and-fix modes
├── standards/               # baseline contract and hard stops
├── scripts/                 # deterministic catalog and live-site validators
├── qa/                      # layered acceptance contract
├── templates/               # report, recipe, and Rank Math configuration
├── install.md               # supported runtimes and first run
├── readme.html              # visual human guide
└── readme.md                # deep human guide
```

The tree is deliberately semantic. There is no generic `references/` drawer, and the installed
package anatomy is separate from the `.seo-basics/` report the skill creates in a website project.

## Credential safety

- Analyze-only mode can start from a public URL.
- Provider authentication uses provider-managed OAuth/login or the OS protected credential store.
- The user completes unavoidable login, MFA, consent, DNS, and account-owner actions.
- No secret belongs in chat, `.seo-basics/`, the website repository, command-line arguments, or
  generated evidence.
- Missing access blocks only the affected recipe; it never authorizes a fabricated property, ID, or
  second integration.

## Documentation

- [Human guide](.claude/skills/norml-seo-basics/readme.md)
- [Visual one-pager](.claude/skills/norml-seo-basics/readme.html)
- [Installation](.claude/skills/norml-seo-basics/install.md)
- [Changelog](.claude/skills/norml-seo-basics/changelog.md) — current version 1.0.0

## License

[MIT](LICENSE) © Norml Studio
