---
name: adjust-android-app-setup
description: Create, configure, inspect, and correct Adjust setup for Android products using the Fruit Mania template. Use when the user gives an Android package name and product number and asks Codex to complete Adjust configuration, create/check Mintegral media or network-level links, create/check w2a custom links, configure events, partner-level data sharing, attribution, data protection, or produce an Adjust setup/check report. Do not use for AppsFlyer, MAX, LevelPlay, or non-Adjust work.
---

# Adjust Android App Setup

Use this skill only for Adjust Suite Android app creation, configuration, and verification based on the Fruit Mania template. Keep AppsFlyer, MAX, LevelPlay, AdMob, and product-launch steps out of scope.

## Inputs

Collect or infer these values before changing Adjust:

- Android package name, e.g. `com.block.blast.ski.puzzle.game`.
- Product number supplied by the user, e.g. `80009`. Do not copy or infer the number from Fruit Mania or another app.
- Product/app display name. If the user gives only a package name, infer it from existing product docs, the store listing, or current Adjust context when reliable; otherwise use a package-derived temporary name and state that assumption.
- Operation type: create, inspect, correct, or report.

Use the local date in Asia/Shanghai for link-name suffixes. Format the date suffix as `MMDD`.

If using Chrome with the user's logged-in Adjust session, follow the Chrome skill first. Do not inspect cookies, local storage, saved passwords, or unmasked credentials. Do not reveal S2S tokens, SDK signing keys, partner credentials, or API secrets in final answers or docs.

## Required Reference

Read [template.md](references/template.md) before executing any creation, correction, or verification. It contains the fixed settings, naming rules, link formats, and final checklist.

## Primary Workflow

1. Open Adjust Suite and confirm the account is the expected workspace.
2. Search for the package/app first.
   - If the app already exists, inspect it and correct only missing or mismatched template items.
   - If it does not exist, create a new Android app.
3. Configure AppView app details and platform.
4. Configure attribution defaults.
5. Create required events and record non-sensitive event tokens.
6. Configure Mintegral partner-level data sharing.
7. Create the Mintegral media/network-level link using the user-provided number.
8. Create the `w2a` custom link using the user-provided number.
9. Configure data protection.
10. Verify every item from the checklist and report exact pass/fail status.

## Link Naming Rules

Never reuse Fruit Mania's number or a number invented by the agent.

- Mintegral media/network-level link: `app_mtg_<product_number>_<MMDD>`
- w2a custom link: `w2a_invitation_<product_number>_<MMDD>`

Examples for product number `80009` on June 24:

- `app_mtg_80009_0624`
- `w2a_invitation_80009_0624`

If the user omits the product number, ask for it before creating media/network-level or w2a links. Do not create a placeholder-number link.

## Creation Notes

### App and Events

Create or verify:

- Android platform, Google Play store, package name equals the requested package.
- Reporting currency: USD.
- Events:
  - `first_open`
  - `Register_account`

Record app token and event tokens in the final status, but do not expose credentials.

### Mintegral

Configure two separate surfaces:

- Partner-level data sharing for the target app.
- Network-level/media link named `app_mtg_<product_number>_<MMDD>`.

For partner-level data sharing, enable Mintegral for the target app and align to the Fruit Mania template:

- Data source: all attribution sources.
- Shared data: installs, parameters, sessions, ad revenue.
- Ad revenue source: S2S.
- In-app purchase revenue: off.
- Event mapping count: 0 unless the user explicitly supplies mappings.
- Parameter mapping count: 0 unless the user explicitly supplies mappings.

For the Mintegral media/network-level link, use Adjust's Mintegral link wizard and keep the partner-provided macro structure from the wizard/template. Do not hardcode another app's link token. After creation, verify and report the generated link token and click URL.

### w2a Custom Link

Create a custom link named `w2a_invitation_<product_number>_<MMDD>`.

Set the campaign structure exactly:

- Channel/source: `w2a_invitation_<product_number>_<MMDD>`
- Campaign: `%s`
- Adgroup: `%s`
- Creative: `%s`

Keep optional pages on template defaults unless the user says otherwise:

- User destination: supported and unsupported devices redirect to app store.
- Attribution: app-level settings apply.
- Social preview: app preview/default.
- QR code style: default.

Verify the click URL has this shape:

```text
https://app.adjust.com/<link_token>?campaign=%s&adgroup=%s&creative=%s
```

## Sensitive Actions

Some Adjust actions create or activate credentials or can reject traffic:

- Creating S2S security tokens.
- Activating S2S authentication.
- Enabling SDK signature suspicious-install rejection.
- Creating SDK signing keys or Android fingerprints.

If the user's request clearly asks to align data protection with the template, enabling SDK signature install rejection and S2S authentication is authorized. Still ask at action-time before generating a new token/key or revealing/copying any secret value. Never include generated token values in the final answer; only report the token name/scope/status.

Do not create SDK signing keys or Android fingerprints unless the user provides the required developer material or explicitly confirms that creation.

## Verification

Before final response, verify:

- App exists with the correct package, app name, app token, Android platform, and USD currency.
- Required events exist and event tokens are visible.
- Attribution settings match the template.
- Mintegral partner-level data sharing is active and configured for all attribution sources, installs, parameters, sessions, and S2S ad revenue.
- Mintegral media/network-level link exists with the current product number and date suffix.
- `w2a_invitation_<product_number>_<MMDD>` exists and its click URL contains `campaign=%s&adgroup=%s&creative=%s`.
- Fraud protection, SDK signature, data privacy, and S2S security match the template as far as possible.
- Any item that cannot be completed because developer credentials/material are missing is called out explicitly.

## Reporting

Keep final answers short and concrete:

- State what was created or corrected.
- Include app token, event tokens, link names, link tokens, and click URLs when available.
- Mention sensitive items only by status, never by secret value.
- Separate unresolved items from completed items.

If asked for a markdown report, write only Adjust configuration/check content and follow the section order in `references/template.md`.
