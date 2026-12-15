---
name: project-setup
description: Set up or complete a Pushrank project. Use when the user is getting started with Pushrank, asks what is left to configure, wants to connect their CMS, correct their business profile or brand voice, or reanalyse a page.
---

# Set up a Pushrank project

Answer in the user's language. Start with `whoami` to see the account, organisations, granted scopes
and credits.

## Onboarding

`get_onboarding_checklist` shows the four steps (connect the website, complete the company profile,
publish the first article, connect an AI assistant) and the next one. Google Search Console is
connected from the Pushrank dashboard, not from the chat: give the link.

## CMS connection

1. `get_cms_config` shows the current state.
2. A new connection is created in the Pushrank dashboard, never in the chat: give the link.
3. `configure_cms` previews a change to the settings of an existing WordPress, Webflow, Wix, Framer or
   webhook connection, then saves and tests it after confirmation. Shopify is configured from the
   Pushrank dashboard only. Saving requires the organisation owner role.

## Business profile and editorial context

These facts shape every generated article, so keep them accurate.

- `get_business_profile` lists facts with status and provenance, the missing core fields, and
  whether the project still runs in legacy mode.
- While it reports legacy mode, `adopt_business_profile` comes first: it confirms the recovered facts,
  rejects the wrong ones and declares the missing core fields in one change. It cannot be undone.
- Then change one fact at a time: `declare_business_fact` adds one, `replace_business_fact` overwrites
  one, `confirm_business_fact` accepts a suggested one, `reject_business_fact` sets one aside (undo with
  `restore_business_fact`), `withdraw_business_fact` deletes one, and `reorder_business_offers` reorders
  the offers.
- Each write previews first, then applies after confirmation. Pass the current profile revision as
  `expectedRevision` and reuse one idempotency key from preview to apply.
- `get_editorial_context` returns brand, offer, audience, tone and proofs. `edit_editorial_context`
  previews a diff, then applies it after confirmation.

## Page reanalysis

`get_page_reanalysis_readiness` reports the credit cost and balance. `reanalyze_page` spends credits:
state the cost and wait for an explicit yes.
