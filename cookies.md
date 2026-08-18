# Ocio Platform — Cookie and Device-Storage Policy

**Effective date:** [TBD on publication]
**Last updated:** 2026-04-25

> This policy explains how the Ocio Platform uses cookies and similar device-side storage technologies on the Apps it powers. Capitalised terms not defined here have the meaning given in the Ocio Terms and Conditions.

## 1. Who this policy applies to

This policy is issued by **Apsara Software GmbH**, the Operator of the Ocio Platform — see § 6 for contact details. It applies to the **platform-side** cookies and device storage set by the Apps. Tenant businesses (e.g. *Pingponglounge o. Hinnen*) may set additional cookies via their own websites, point-of-sale systems, or marketing channels — those are outside the scope of this policy and are governed by the Tenant's own privacy and cookie notices.

## 2. What cookies and similar technologies are

A **cookie** is a small text file placed on your device by a website. Similar technologies include **localStorage** and **sessionStorage** (JavaScript-accessible storage in your browser) and **device identifiers** in mobile apps. Under Swiss telecommunications law and the EU ePrivacy Directive (as implemented, for instance, in the German TTDSG), all of these are treated as "information stored in your terminal equipment" and require a lawful basis for use.

## 3. What we use, and why

We deliberately keep cookie use **minimal**. The Ocio Platform does **not** set advertising cookies, social-media tracking pixels, or cross-site behavioural-advertising cookies.

### 3.1 Strictly necessary (always on, no consent required)

| Item | Type | Purpose | Lifetime |
|---|---|---|---|
| Authentication session | First-party cookie / localStorage (Supabase Auth) | Keeps you signed in to your Ocio Account. | Session or up to 7 days, refreshing as you use the App. |
| CSRF / security tokens | First-party cookie | Protects forms and API calls against cross-site request forgery. | Session. |
| Locale preference | First-party cookie | Remembers the language you selected. | Up to 1 year. |
| Tenant preference | First-party cookie | Remembers which Tenant App you visited. | Up to 1 year. |
| Booking confirmation cache | `sessionStorage` keys `booking.qr.<orderId>`, `booking.confirm.<orderId>` | Caches your QR code and confirmation page for the active booking, so reload works without re-fetching from the server. | Until you close the tab. |

These items are **strictly necessary** for the Ocio Platform to function. They cannot be switched off without breaking sign-in, security, language selection, or your booking confirmation.

### 3.2 Functional (essential to the booked feature)

| Item | Type | Purpose | Lifetime |
|---|---|---|---|
| Returning-user flag | First-party cookie | Customises an App's first-run experience for returning users. | Up to 1 year. |

### 3.3 Analytics — opt-in via banner

We use **Google Analytics 4** (provided by Google Ireland Limited) to understand aggregate usage patterns across the Apps — for example, which features are used most, where errors occur, and how Users move through booking and community flows. Analytics helps us improve the Ocio Platform; it is **not** used for advertising or for tracking you across other websites.

Analytics cookies are loaded **only after** you give consent via the cookie banner shown on your first visit. If you decline or close the banner without accepting, no analytics cookies are set and no analytics data is sent to Google.

Cookies set when you accept analytics:

| Item | Type | Purpose | Lifetime |
|---|---|---|---|
| `_ga` | Third-party (Google) | Distinguishes unique users. | 2 years. |
| `_ga_<container>` | Third-party (Google) | Persists session state for GA4. | 2 years. |

We have configured GA4 with **IP-anonymisation** and we do not enable Google Signals, Google Ads remarketing, or any cross-site advertising integration. Google may transfer analytics telemetry outside the EEA under its own GDPR Standard Contractual Clauses; see Google's privacy notice at <https://policies.google.com/privacy>.

You can change your mind at any time via the "Cookie settings" link in the App footer (or by clearing the App's cookies in your browser).

### 3.4 Payments (Stripe)

When you check out, the **Stripe** payment iframe sets its own cookies on the Stripe domain (e.g. `m`, `__stripe_mid`, `__stripe_sid`) for fraud prevention and to operate the payment form. These cookies are **strictly necessary** for the payment to complete and are governed by [Stripe's Cookie Policy](https://stripe.com/cookie-settings). The Operator does not read or write Stripe's cookies.

### 3.5 Mobile apps

Mobile apps don't use browser cookies. They use equivalent **secure device storage** for the authentication token, locale, and tenant preference. Push-notification tokens are stored only after you grant the OS-level permission. You can revoke that permission at any time in your device settings.

## 4. How to control cookies

- **In-App banner.** You will see a cookie banner on your first visit, before any non-essential cookie is set. You can **accept**, **reject**, or set granular preferences; rejecting analytics will prevent any GA4 cookies from being set. You can change your choice at any time via the "Cookie settings" link in the App footer.
- **Browser settings.** All major browsers let you block, restrict, or delete cookies. Doing so will not break the Ocio Platform's strictly necessary cookies *for the current session*, but they will be re-set on your next visit.
- **Do Not Track / Global Privacy Control.** Where you send a recognised GPC signal, we treat it as a request to refuse non-essential cookies for that browser, and we will not show the banner.
- **Mobile.** Use your operating system's settings to revoke push permissions or reset advertising identifiers.

Disabling **strictly necessary** cookies will prevent you from signing in, completing payment, or seeing your booking confirmation.

## 5. How long we keep cookie data

Cookie lifetimes are listed in the tables above. Server-side data linked to cookies (e.g. analytics events, session records) is retained per the [Privacy Policy](#) retention table.

## 6. Updates

We may update this policy as the Ocio Platform evolves or the law changes. Material changes will be communicated in-App and by email. The "Last updated" date at the top of this policy reflects the latest revision.

## 7. Contact

**Apsara Software GmbH**
Mailing address: Hohlstrasse 210, 8004 Zürich, Switzerland
Email: contact@ocioapp.ai
Phone: +41 78 704 2572
