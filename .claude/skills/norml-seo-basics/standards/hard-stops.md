# Hard stops

These stops apply to every `norml-seo-basics` run. Only the user may override
a business decision; safety, target, evidence, backup, and Git requirements stay
mandatory.

## HS-1 — Production target is not uniquely verified

Stop when the hostname, platform/account, server or project target, or environment
is ambiguous. First use only available read-only evidence: live redirects and
canonical output, platform configuration, DNS, repository/deployment docs, and
already-authorized server access. Continue with mutations only when they agree on
one exact target.

Never guess a docroot from a username/domain convention and never ask for a
plaintext credential that belongs in provider-managed authentication or the
operating system's protected credential store.

## HS-2 — Required platform access or capability knowledge is missing

Do not mutate the target until the runtime can identify the exact supported
write surface and its current capabilities. On WordPress, resolve whether the
operation belongs to REST API, WP-CLI, repository code, or wp-admin and prove the
connected identity can perform it. Missing access blocks that recipe; it does not
authorize credential collection in chat or a guessed fallback.

## HS-3 — SEO ownership is unresolved

Stop before installing/configuring GTM, analytics, metadata, schema, sitemap, or
Rank Math when another integration, SEO plugin, theme framework, mu-plugin, or
custom renderer already owns the same output. Inventory and choose one owner
first. An explicit migration requires a setting map, rollback point, old-owner
deactivation, and live duplicate-output proof.

## HS-4 — No recoverable production backup

Stop before a production platform/plugin/database/media/permalink/rewrite or code
mutation when the target lacks the applicable dated backup and recoverable
integration/code inventory. Store server backups outside the public web root.

## HS-5 — Schema would claim facts the page does not show

Stop the unsupported entity only; continue the rest of the baseline. Never create
FAQ, Review, AggregateRating, Product, Offer, LocalBusiness, address, social,
founder, or pricing claims from inference. Mark the entity as `ESCALATE` until
verified data is present and visible.

## HS-6 — A favicon would become invented branding

If there is no approved mark, monogram, or user-supplied site identity, do not
invent a logo. Repair the technical icon plumbing with an approved existing asset
when possible; otherwise mark the asset gap and continue all non-visual baseline
work.

## HS-7 — Production cannot match Git

Stop deployment when code will ship to production but the exact change cannot be
committed and pushed to the declared remote in the same turn. Do not deploy an
untracked or locally-only implementation, and do not stage unrelated work.

## HS-8 — Verification fails

Any required FAIL in `qa/acceptance-contract.md`, PHP syntax failure, plugin
checksum failure, invalid JSON-LD, broken sitemap, wrong asset MIME, visible fatal
error, or production/local drift keeps the run open. Diagnose, repair, and rerun.
Do not report completion with required failures reworded as warnings.

## HS-9 — Media alt would be guessed

Stop the alt-text mutation for any attachment whose pixels and real usage cannot
be inspected. Do not derive alt from a filename, title, keyword list, or inferred
business intent. Preserve the current value, mark the attachment `ESCALATE`, and
continue the rest of the baseline; an unreviewed blank prevents the media-alt gate
from passing but does not authorize fabricated text.

## HS-10 — Measurement identifiers or consent state are unresolved

Stop the affected analytics recipe when the GTM container, GA property/stream,
Measurement ID, Clarity project, canonical-domain mapping, consent owner, or
required consent behavior is ambiguous. Never create a second property/project
or substitute an ID to keep the run moving. Continue independent recipes.

## HS-11 — WordPress GTM would be embedded in code

Stop the GTM recipe if the proposed WordPress implementation pastes the loader,
noscript iframe, or container ID into theme, child-theme, snippet, mu-plugin, or
GitHub source. Use the approved WordPress Admin integration and prove the current
repository has no GTM embed.

## HS-12 — Search-engine property ownership or scope is unresolved

Stop Google Search Console or Bing Webmaster Tools setup when an existing
property/site or verified owner is unclear, the canonical host/scope is not
proven, DNS/platform access cannot be uniquely matched, or the proposed
verification would overwrite/remove another owner's token. For Bing, also stop
when the exact API user or canonical site record is ambiguous. Continue
independent recipes.

## HS-13 — Consent decision would be invented

Stop the affected consent and measurement recipes when the project/legal/privacy
decision, applicable audience/region, category model, or banner copy is missing.
Consent Mode does not supply that decision. Never choose basic versus advanced
mode or infer a lawful basis to keep analytics moving.
