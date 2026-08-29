---
recipe: google-analytics
version: 1.0.0
scope: universal
baseline: required
depends_on:
  - google-tag-manager
  - consent-management
applies_when: "A managed public website needs Google Analytics measurement and has not explicitly opted out."
---

# Recipe — Google Analytics

## Outcome

Google Analytics 4 receives the site's intended baseline events through one
Google tag inside the verified Google Tag Manager container.

This recipe never installs the GTM container or decides consent itself. Run
`google-tag-manager.md` and `consent-management.md` first.

## Inputs

- Passing Google Tag Manager recipe and access to its web container.
- Approved GA4 account, property, web data stream, and Measurement ID.
- Exact production domain and passing/evidence-backed-N/A consent decision.

Do not create a second property merely because the existing mapping is unclear.
Resolve ownership first. Never invent a `G-` or Google tag ID.

## Ownership rules

- Google Tag Manager is the only website-side owner of Google Analytics.
- Do not add direct `gtag.js` code, a second CMS analytics integration, Site Kit
  measurement, Rank Math Analytics, a theme option, or another plugin embed.
- Use one Google tag for the website and add later GA events as separate GTM tags
  or event configuration, not as direct page scripts.
- Respect `consent-management.md`; this recipe does not invent a legal basis,
  banner, consent category, or firing policy.

## Procedure

1. Confirm GTM passes and the consent-management dependency is `PASS` or an
   evidence-backed `N/A` on the final public URL.
2. Inspect live source/network, CMS settings, and the GTM workspace for existing
   GA/Google tags and duplicate Measurement IDs.
3. In Google Analytics, confirm or create the approved web data stream for the
   exact canonical domain and copy its Measurement ID.
4. In GTM, create a **Google tag** with that ID and the
   `Initialization — All Pages` trigger unless an approved consent design requires
   a different firing condition.
5. Keep baseline automatic/enhanced measurement aligned with the property's
   approved settings. Custom events and conversions are separate work.
6. Preview the workspace with Tag Assistant, inspect the event sequence, then
   publish a named GTM container version.

## Verification

- GTM Preview shows the Google tag firing once on the intended pages.
- Browser network evidence shows GA collection requests with the intended
  Measurement ID after any required consent condition is satisfied.
- GA4 DebugView or Realtime receives a controlled verification visit.
- Page URL, title, hostname, and referrer are correct; no duplicate page-view is
  observed from a second owner.
- Public source contains no direct GA loader/config added by this recipe outside
  the GTM container.
- The GTM workspace/version containing the tag is published, not left as a draft.

## Rollback

Restore the previous GTM container version or pause/remove the Google tag, publish
the rollback version, and verify GA collection stops while the GTM container
continues to load.

## Evidence to record

- GA4 property/data-stream names and safe Measurement ID.
- GTM account/container, tag name, trigger, and published version.
- Preview result, controlled event evidence, duplicate check, and consent state.
- Rollback GTM version.

## Hard stops

- GTM or consent-management dependency does not pass.
- Property, stream, Measurement ID, or canonical domain mapping is ambiguous.
- Another system already sends the same GA measurement and ownership is unresolved.
- Required consent behavior cannot be verified.

## Sources

- [Google: set up Google Analytics in Tag Manager](https://support.google.com/tagmanager/answer/9442095?hl=en)
- [Google: add the Google tag in GTM](https://support.google.com/tagmanager/answer/14842872?hl=en)
