# Adjust Android Template Reference

This reference is based on the Fruit Mania Adjust configuration document and the live setup/check workflow used for `com.block.blast.ski.puzzle.game`. Use it as the canonical template for new Android Adjust apps.

## Source Template

Fruit Mania baseline:

- App token: `ej2t92iy77cw`
- Android package: `com.cash.fruit.game.mania.puzzle`
- w2a link example: `w2a_invitation_80001_0414`
- w2a click URL example: `https://app.adjust.com/1zp16fht?campaign=%s&adgroup=%s&creative=%s`
- Mintegral network-level link example: `app_mtg_80001_0423`

Do not reuse these tokens or product numbers for new apps.

## AppView Product Settings

Create or verify:

| Item | Template value |
| --- | --- |
| Platform | Android |
| Store | Google Play Store |
| App ID | Requested package name |
| Reporting currency | USD - United States Dollar |
| EEA-only user base | Disabled |
| Social preview image/title/description | Not added by default |
| Branded domain | `app.adjust.com` |
| Enterprise domain | Not configured |
| Enable link scraping | Enabled |
| QR code style | Default |

Platform defaults:

| Item | Template value |
| --- | --- |
| Android App Links | Disabled |
| Uninstall/reinstall recording | Disabled |

## Attribution Settings

| Setting | Template value |
| --- | --- |
| Click-based device matching | On, 7 days |
| Click-based probabilistic modeling | On, 6 hours |
| Impression attribution | Off |
| Redownload exclusion window | 3 months |
| Redownload inactivity period | 14 days |
| Click-based reattribution | Off |
| Impression reattribution | Off |
| Cross-device impression probabilistic attribution | On, 24 hours |
| Cross-device impression reattribution | Off |

## Events

Required events:

| Event name | Notes |
| --- | --- |
| `first_open` | Unique event; record generated event token |
| `Register_account` | Unique event; record generated event token |

Use event tokens in SDK/server integration, not event names. Do not invent event tokens.

## Mintegral Partner-Level Data Sharing

Path: Campaign Lab > Partners > Mintegral > Partner-level > Data sharing.

Template:

| Item | Template value |
| --- | --- |
| Data sharing status | Active |
| Data source | All attribution sources |
| Shared data | Installs, parameters, sessions, ad revenue |
| Ad revenue source | S2S |
| In-app purchase revenue | Off |
| Parameter sharing | Send all parameters |
| Event mappings | 0 unless user supplies mappings |
| Parameter mappings | 0 unless user supplies mappings |

Check the target app row after saving. The app should show active data sharing and the shared data set above.

## Media / Network-Level Link

Use the user's product number and the current Asia/Shanghai date.

Name format:

```text
app_mtg_<product_number>_<MMDD>
```

Rules:

- Create under Mintegral network-level/media link, not under generic w2a custom links.
- Select only the target Android app.
- Keep the Mintegral macro structure provided by Adjust's wizard/template.
- Do not copy Fruit Mania's link token or campaign count.
- If a link with the same generated name already exists, inspect and verify it instead of creating a duplicate.
- If a prior wrong-number link exists, do not delete or rename it without the user's explicit request.

Final check must record:

- Link name.
- Link token.
- Click URL.
- Bound app/app token.

## w2a Custom Link

Use the user's product number and the current Asia/Shanghai date.

Name format:

```text
w2a_invitation_<product_number>_<MMDD>
```

Create through Campaign Lab > Custom links.

Link structure:

| Level | Value |
| --- | --- |
| Channel/source | `w2a_invitation_<product_number>_<MMDD>` |
| Campaign | `%s` |
| Adgroup | `%s` |
| Creative | `%s` |

Optional pages:

| Page | Template default |
| --- | --- |
| User destination | App store for supported devices |
| Fallback | App store for unsupported devices |
| Attribution | App-level settings apply |
| Social preview | App preview/default |
| QR code style | Default |

Final click URL shape:

```text
https://app.adjust.com/<link_token>?campaign=%s&adgroup=%s&creative=%s
```

## Data Protection

Path: AppView > target app > Data protection.

Fraud protection:

| Item | Template value |
| --- | --- |
| Anonymous IP filtering | On |
| Click hijacking, Android only | Normal |
| Distribution modeling | Advanced |
| Abnormal behavior filtering | On |

SDK signature:

| Item | Template value |
| --- | --- |
| Reject suspicious installs | On |
| Reject suspicious post-install activities | Off |
| Active keys | Template app has 2; new app may have 0 until developer material exists |

Important: enabling suspicious-install rejection can reject installs with missing or invalid SDK signatures. If the user asked to align data protection to the template, enable the switch when prompted. Do not create signing keys or Android fingerprints without explicit developer material or user confirmation.

Data privacy:

| Item | Template value |
| --- | --- |
| Consent expiry | Off |
| User data retention period | Off |

S2S security:

| Item | Template value |
| --- | --- |
| S2S authentication | On |
| Active token count | 1 |
| IP allowlisting | Off unless user asks |

If a new S2S token is needed:

- Ask before generating the token.
- Name it `s2s_<YYYYMMDD>`.
- Use scopes: ad revenue, events, sessions, GDPR.
- Activate S2S authentication after token creation when the user has authorized template alignment.
- Never reveal or write the token value.

## Final Check Report Shape

Use this order in a markdown report:

1. App summary: name, package, app token, currency, platform.
2. Product/platform settings.
3. Attribution settings.
4. Events and event tokens.
5. Mintegral partner-level data sharing.
6. Mintegral media/network-level link.
7. w2a custom link.
8. Data protection and sensitive-item status.
9. Pending items and risks.

Keep pending items explicit. Common pending item: SDK signature active keys/fingerprints are not cloneable and require developer-side integration/material.
