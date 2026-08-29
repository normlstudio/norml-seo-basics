# Install Norml SEO Basics

Public product name: **Norml SEO Basics**. Installed skill: `norml-seo-basics`.

## CLI only

This skill needs a terminal, local filesystem, and command execution for validators, source scans,
provider CLIs, Git, and project tooling. Install it in Claude Code, Codex, or Gemini CLI. It is not
advertised for Claude Desktop / Cowork.

## Install

### Claude Code

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a claude-code
```

### Codex

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a codex
```

### Gemini CLI

```bash
npx skills@latest add normlstudio/norml-seo-basics --skill=norml-seo-basics -g -a gemini-cli
```

Restart the runtime if it does not discover the skill immediately.

## First run

Open the runtime in the website's repository or project folder and say either:

> Audit SEO basics for https://example.com. Analyze only.

or:

> Run SEO basics for https://example.com and fix the safe in-scope failures.

The skill begins by resolving the exact canonical site and platform, reading project instructions,
inventorying existing owners, selecting recipes and dependencies, and creating a local
`.seo-basics/seo-basics.md` report. Analyze-only mode can begin without authenticated access.

## Access for fixes

Fix mode may need one or more of these, depending on the recipes/platform:

- the website source repository and its normal deployment workflow;
- platform or CMS admin/API access;
- WP-CLI through an already authorized local/SSH connection for WordPress;
- Google account access for Search Console, Tag Manager, and Analytics;
- Bing Webmaster Tools access;
- DNS access for durable ownership verification;
- the approved identity, favicon, social image, and privacy/consent decisions.

Use provider-managed login/OAuth or the operating system's protected credential store. Complete
login, MFA, consent, DNS, and account-owner actions in the provider interface. Never paste a secret
into chat, save it in `.seo-basics/`, place it in the project repository, or pass it as a command-line
argument.

## What onboarding creates

```text
{project-root}/.seo-basics/
├── seo-basics.md
└── qa/
    └── live-validation.json
```

The Markdown file is the durable human report: selected recipes, dependencies, owners, findings,
changes, verification, rollback, and blocks. `qa/` holds machine evidence and can contain additional
captures when the project needs them. Neither location may contain secrets.

## Verify the package

Resolve the runtime's installed `norml-seo-basics` folder, then run:

```bash
node {installed-skill-folder}/scripts/validate-recipes.mjs
```

Against a public WordPress site, the live validator can be run with the expected visible schema and
approved asset hashes:

```bash
node {installed-skill-folder}/scripts/validate-baseline.mjs https://example.com \
  --expect-schema=Organization,WebSite,WebPage \
  --json=/absolute/project/path/.seo-basics/qa/live-validation.json
```

## Updating

Run the same install command again to obtain the latest public package. Existing project reports are
not part of the skill installation and are not overwritten by an update.
