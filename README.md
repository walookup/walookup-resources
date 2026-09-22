# WA Lookup resources

Official technical resources, guides and developer articles for **WA Lookup** — WhatsApp registration, avatar and Business-account checks.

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

One repository per product, each with an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product | Shape | Repository |
|---|---|---|
| [WhatsApp Registration Check](https://github.com/walookup/whatsapp-number-checker-api) | Realtime | `whatsapp-number-checker-api` |
| [WhatsApp Avatar Check](https://github.com/walookup/whatsapp-avatar-checker-api) | Realtime | `whatsapp-avatar-checker-api` |
| [WhatsApp Business Account Check](https://github.com/walookup/whatsapp-business-checker-api) | Realtime | `whatsapp-business-checker-api` |
| [WhatsApp Bulk Activity Check](https://github.com/walookup/whatsapp-bulk-activity-api) | Bulk (async) | `whatsapp-bulk-activity-api` |
| [WhatsApp Bulk Business Check](https://github.com/walookup/whatsapp-bulk-business-api) | Bulk (async) | `whatsapp-bulk-business-api` |
| [WhatsApp Bulk Profile Check](https://github.com/walookup/whatsapp-bulk-profile-api) | Bulk (async) | `whatsapp-bulk-profile-api` |
| [WhatsApp Bulk Registration Check](https://github.com/walookup/whatsapp-bulk-registration-api) | Bulk (async) | `whatsapp-bulk-registration-api` |

A **realtime** check answers inside the same HTTP response (`POST /api/v1/check`, or `POST /api/v1/batch-check` for up to 100 identifiers). A **bulk task** takes a file and answers later (`POST /api/v1/bulk-tasks`). They are separate endpoints and are not interchangeable.

## Responsible use

WA Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by WA Lookup. Questions and integration problems: https://walookup.com/contact*
