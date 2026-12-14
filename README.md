# WA Lookup resources

WA Lookup supports WhatsApp registration, avatar availability, avatar analysis, activity and Business account checks. Each service accepts a single number, a synchronous list or a file.

- **Website:** https://walookup.com
- **Blog:** https://walookup.com/blog
- **API documentation:** https://walookup.com/api-docs
- **Pricing:** https://walookup.com/pricing

## What is in this repository

This repository is the public home for WA Lookup technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

Each repository has an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Service | Single or list (1–100) | File (1–500,000) | Result guide |
| --- | --- | --- | --- |
| Registration | [`ws`](https://github.com/walookup/whatsapp-number-checker-api) | [`ws_batch`](https://github.com/walookup/whatsapp-bulk-registration-api) | Read `registered` for account presence. |
| Avatar | [`ws_avatar`](https://github.com/walookup/whatsapp-avatar-checker-api) | [`ws_avatar_batch`](https://github.com/walookup/whatsapp-avatar-checker-api) | `avatar_url` can be empty even when `avatar` is true. |
| Avatar analysis | [`ws_profile`](https://github.com/walookup/whatsapp-bulk-profile-api) | [`ws_profile_batch`](https://github.com/walookup/whatsapp-bulk-profile-api) | Image estimates can be unavailable and cannot verify identity. |
| Activity | [`ws_active`](https://github.com/walookup/whatsapp-bulk-activity-api) | [`ws_active_batch`](https://github.com/walookup/whatsapp-bulk-activity-api) | `activedays: 0` means today. Preserve missing values as unknown. |
| Business account | [`ws_business`](https://github.com/walookup/whatsapp-business-checker-api) | [`ws_business_batch`](https://github.com/walookup/whatsapp-bulk-business-api) | Read `business` alongside `registered`. |

## Choosing a request

Use `https://api.walookup.com` with the `X-API-Key` header. Only check numbers you are authorized to process. Registration does not establish ownership or permission to contact someone.

- For one E.164 number, use `POST /api/v1/check`. Check the response code before reading `data`.
- For an ordered list, use `POST /api/v1/batch-check`. Read the result fields only when the item has `exists: true`. A false `exists` means the result is unresolved.
- For a file, use `POST /api/v1/bulk-tasks`. Submit one country per task, send `country` before `file` and include the country code in every number. The default file size limit is 20 MB.
- Poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

All five file services accept uploads starting at one entry. If a task has billable results, the charge covers at least 500 entries. A task with no billable results is refunded in full.

## Responsible use

WA Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by WA Lookup. Questions and integration problems: https://walookup.com/contact*
