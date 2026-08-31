> [!IMPORTANT]
> **This repository is retired (2026-08-31).** The canonical legal documents
> now live in the private `ocio-website` repository (`public/legal/`) and are
> published at `https://ocioapp.ai/legal/*.md`. Do not edit anything here —
> changes will not reach any surface. The files below remain temporarily so
> deployed consumers keep working until they repoint
> (Spielplan/ocio-landing-page#168); once that lands, this repo will be made
> private and archived.

# Ocio Legal Documents

Public legal documents for the Ocio Platform, served as raw markdown to all Ocio surfaces.

## Files

| Document | Path | Used by |
|---|---|---|
| Terms and Conditions | [`terms.md`](terms.md) | `/terms-conditions` on every Tenant App |
| Privacy Policy | [`privacy.md`](privacy.md) | `/privacy-policy` on every Tenant App |
| Cookie Policy | [`cookies.md`](cookies.md) | Reference; the live `/cookies` page renders per-Tenant tables driven by each App's `site.config.ts` |

## Single source of truth

These documents live here so every Ocio surface — web (multi-tenant landing pages), mobile, future admin tools — fetches them from one canonical location. **Do not copy them into individual app repos.** Update them here and every consumer picks up the change.

## Raw URLs (consumed by apps)

```
https://raw.githubusercontent.com/Spielplan/ocio-legal-docs/main/terms.md
https://raw.githubusercontent.com/Spielplan/ocio-legal-docs/main/privacy.md
https://raw.githubusercontent.com/Spielplan/ocio-legal-docs/main/cookies.md
```

## How to update

1. Edit the relevant `.md` file on `main`.
2. Push. There is no build step.
3. Consumers fetch the new content on next request (the landing-page `MarkdownLegalContent` uses `cache: 'no-store'`).

## Internal notes

- These documents intentionally contain `[TBD: …]` placeholders for the Ocio operator's mailing address (Q1) and DSR email (Q2). Resolve those before final publication.
- Italicised internal-only paragraphs at the bottom of `terms.md` and `privacy.md` (prefixed *"Internal note (not for publication)"*) MUST be removed before public release. They document the GDPR Art. 27 EU-representative posture and the trigger to engage a representative-as-a-service.
