# Ocio Platform — Privacy Policy

**Effective date:** [TBD on publication]
**Last updated:** 2026-04-25

> This Privacy Policy describes how the Ocio Platform processes personal data. The Ocio Platform powers several branded applications (each, an "**App**"). Each App can be used for booking, for community / peer connection, for content discovery, or for any combination of these. The set of Apps evolves over time; the App you are currently using is identifiable by its branding and domain. Capitalised terms not defined here have the meaning given in the Ocio Terms and Conditions.

## 1. Who we are

The controller of personal data processed via the Ocio Platform is:

**Apsara Software GmbH**
Mailing address: Hohlstrasse 210, 8004 Zürich, Switzerland
Email: contact@ocioapp.ai
Phone: +41 78 704 2572

(the "**Operator**", "**we**", "**us**", "**our**").

We act as **data controller** under the Swiss Federal Act on Data Protection ("**FADP**", revFADP in force since 1 September 2023) and, where the EU General Data Protection Regulation ("**GDPR**") applies, under GDPR Article 4(7).

**EU representative.** As of the Effective Date we have not appointed an EU representative under GDPR Art. 27 because our current processing does not target EU-based data subjects at meaningful scale. We will appoint a representative when this changes.

**Supervisory authorities.** You may lodge a complaint with the **Swiss Federal Data Protection and Information Commissioner ("FDPIC")** at edoeb.admin.ch, or, if you are in the EU/EEA, with the data-protection authority of your habitual residence or place of work.

## 2. Scope of this policy

2.1 This policy applies to personal data processed by the Operator in operating the Ocio Platform — including the customer-facing Apps, the operator administration interfaces, the backend services, and related communications.

2.2 This policy does **not** apply to:

(a) personal data that a Tenant (e.g. *Pingponglounge o. Hinnen, Spitzackerstrasse 17, 8057 Zürich*) processes **independently** of the Ocio Platform — for example, on-premises CCTV, door-access logs, paper sign-up sheets, in-house marketing lists, separate customer-relationship systems. The Tenant is a separate, independent controller for those activities and publishes its own privacy notice;
(b) third-party websites or services that you reach by following a link from the Ocio Platform; or
(c) personal data processed by Stripe, by your OAuth identity provider (where you sign in via Google/Apple/etc.), or by other third parties acting in their own controller capacity. Their privacy notices apply to their own processing.

## 3. The "Ocio Account" — how you are identified

When you sign up on any App, the Ocio Platform creates a single, portable **Ocio Account** that works across every App. You are identified externally by a stable **Profile Name** (e.g. `user_ab12cd34`); your internal account identifier is never exposed to other Users, Tenants, or third parties. You can update your Profile Name within the limits the Ocio Platform allows.

This means: if you sign up on one App today and visit another App tomorrow, the same Ocio Account works on both — but each Tenant only sees what the Ocio Platform exposes, never your raw account ID.

## 4. What personal data we collect

We collect only the data we need to operate the Ocio Platform. Categories below are **non-exhaustive**; specific fields evolve with product features.

### 4.1 Account data
- **Required at sign-up:** email address and password, *or* an OAuth identity (where supported by the relevant App).
- **Optional:** display name, first / last name, profile picture, Profile Name, locale.
- **Account state:** account creation date, last login, language preference, notification preferences.

We do **not** collect at sign-up: date of birth, gender, nationality, identity-document data, biometric data, sexual-orientation data, health data, religious data, political opinions. A Tenant may request such data for a specific activity (e.g. age verification for an alcohol-licensed venue) — when it does, that data flows under the Tenant's privacy notice, not this one, unless we explicitly store it on the Tenant's behalf.

### 4.2 Booking data
When you place a Booking on a Tenant's site, we record:
- the Catalog item booked (Facility, Instructor, Class) and the slot times;
- the Order state (`submitted`, `confirmed`, `cancelled`, `superseded`);
- the linked **Stripe payment intent ID** (no card data — see § 4.4);
- any **Access Token** (QR code) issued for the Booking, stored as a SHA-256 hash and, for re-display in your confirmation page and venue scanning, as a short-lived plaintext copy that expires when the Booking ends.

### 4.3 Community, connection, and content data
Where Apps expose community or peer-connection features, we may store:
- **Profile fields** you publish — display name, picture, interests, level, languages, preferred location, "about me" text, etc.;
- **Plans** you create, attend, are invited to, or decline; the Plan title, description, time, place, attendee list, RSVPs, and any associated discussion;
- **Chat messages** you send and receive (server-side, not end-to-end encrypted) — only on Apps where Chat is enabled;
- **Connections and Contacts** — mutual follows, accepted contact requests, contact-exchange records, "people you may know" interactions;
- **Member-Directory presence** — your visibility in a Tenant-operated directory, the search filters under which you appear, and any opt-out you have set;
- **Groups, Circles, or sub-communities** you create, join, leave, or moderate, including membership status and group descriptions;
- **Reviews, ratings, comments, and reactions** you submit about Tenants, Facilities, Instructors, Classes, Plans, Events, or other Content; and
- **Personal address book entries** — locations you save with a custom label (e.g. "Home", "Office") to fill in later. Address-book entries are private to you and never shared with other Users unless you explicitly use a sharing feature.

### 4.4 Aggregated and derived data
We process the data described above to derive aggregated and inferred attributes that improve your experience and the Ocio Platform overall:
- **Activity patterns** — when and how often you use the App, which features, in which Communities;
- **Interest profile** — sports, levels, languages, time preferences inferred from your Profile and behaviour;
- **Participation statistics** — Plans joined, Bookings made, Events attended, Classes taken;
- **Recommendations and matches** — Members, Plans, Events, or Classes the Ocio Platform may surface to you based on your interests and the activity of other Users;
- **Community / cohort statistics** — counts of Members in a Community, popularity of an Event, busy times for a Facility — anonymised and not traced back to individual Users.

You may at any time object to processing of derived data for personalisation per § 9.

### 4.5 Payment data — what we do **not** collect
We do **not** receive, store, or transmit your card number, CVV, IBAN, or any bank credential. Card data is sent directly from your browser/device to **Stripe**. We see only Stripe's tokens and identifiers (payment-intent ID, last-four digits for display, transaction status).

### 4.6 Device, network, and usage data
- IP address, approximate location derived from the IP, user agent, device model, operating system, language.
- Pages or screens visited, in-App actions, error logs, crash reports.
- Cookie identifiers and device-side storage keys (see the Cookie Policy).

### 4.7 Communications with us
Email, support tickets, and feedback you send to the contact in § 13.

### 4.8 Data from third parties
- **OAuth identity providers** (where you choose to sign in with Google, Apple, Facebook, GitHub, Twitter, Microsoft / Azure, or LinkedIn — only providers actually enabled by the Tenant): your email, name, and a stable identifier from that provider.
- **Stripe**: payment-intent metadata, fraud signals, dispute information.
- **Tenants**: Tenant-uploaded data about Members (e.g. pre-claim invitations matched on email).
- **Event-sourcing partners**: third-party Event listings; these are not personal data unless a User has been added as an attendee within an App.

## 5. Why we use your personal data and the legal basis

| Purpose | Lawful basis |
|---|---|
| Create and operate your Ocio Account; authenticate you. | GDPR Art. 6(1)(b) (contract); FADP Art. 31(2)(a). |
| Render a Tenant's Catalog and process your Bookings. | GDPR Art. 6(1)(b). |
| Process payments via Stripe. | GDPR Art. 6(1)(b) and 6(1)(c) (legal obligation: tax / accounting). |
| Issue and verify Access Tokens. | GDPR Art. 6(1)(b). |
| Send transactional emails (booking confirmations, password resets, security alerts). | GDPR Art. 6(1)(b). |
| Operate Chat, Plans, Profiles, Member Directories, Connections, and other community features. | GDPR Art. 6(1)(b) (community is a core feature you signed up for). |
| Generate Member, Plan, and Event recommendations and matches. | GDPR Art. 6(1)(f) (legitimate interest in helping Users find relevant people and activities), or 6(1)(a) consent where the App presents this as an opt-in. You can object at any time. |
| Compile aggregated and anonymised statistics about Communities, Tenants, and the Ocio Platform overall. | GDPR Art. 6(1)(f). |
| Display Events imported via Event Sourcing. | GDPR Art. 6(1)(f) (legitimate interest in offering a discovery surface). |
| Maintain security, prevent fraud and abuse, investigate reports. | GDPR Art. 6(1)(f). |
| Keep accounting and order records as required by Swiss CO art. 958f and parallel German HGB §257. | GDPR Art. 6(1)(c). |
| Comply with valid legal process and respond to authority requests. | GDPR Art. 6(1)(c). |
| Product analytics (Google Analytics 4). | GDPR Art. 6(1)(a) — consent given via the in-App cookie banner; revocable at any time. |
| Marketing emails about new Operator features. | GDPR Art. 6(1)(a) (consent), revocable at any time. |
| Defend or pursue legal claims. | GDPR Art. 6(1)(f). |

We do **not** carry out **automated decision-making producing legal or similarly significant effects on you** within the meaning of GDPR Art. 22. If we introduce such processing, we will notify you and provide the rights required by Art. 22.

## 6. Who we share personal data with

We share personal data only as described below.

### 6.1 Service providers (processors) acting on our instructions

| Recipient | Purpose | Country |
|---|---|---|
| **Stripe Payments Europe Ltd.** | Card processing, payouts to Tenants. Stripe acts as an independent controller for fraud prevention. | Ireland (EU); transactional metadata may be processed outside the EEA under Stripe's own SCCs. |
| **[TBD: Q3 — hosting provider]** | Primary hosting of the Ocio Platform backend (PostgreSQL, edge runtime, object storage). | Germany (EU). |
| **[TBD: Q4 — transactional email provider]** | Booking confirmations, password resets, security alerts. | EU. |
| **Google Ireland Ltd.** | Product analytics (Google Analytics 4) — loaded only after you accept analytics cookies on the in-App banner; configured with IP-anonymisation and without Google Signals or advertising integrations. | Ireland (EU); telemetry under Google's SCCs. |
| **OAuth identity providers** (Google / Apple / Facebook / GitHub / Twitter / Microsoft / LinkedIn) | Sign-in, only for Users who choose this option. Each provider acts as an independent controller for its own platform. | Provider-specific. |

We do not sell or rent personal data and we do not engage in cross-context behavioural advertising.

### 6.2 Tenants

When you use a Tenant's App, place a Booking, post in a Community, or join a Plan associated with a Tenant, the Tenant sees the data necessary to operate that interaction — for example, your Profile Name, display name, the Catalog item booked, the slot times, and the Order status. The Tenant **does not see** your email or phone number unless you explicitly share them via the Ocio Platform (e.g. by enabling contact exchange) or unless required by mandatory law.

The Tenant is an **independent controller** in respect of:
- on-premises processing (CCTV, door access, in-person interactions, paper records);
- the Tenant's own marketing list, separate CRM, or customer-relationship platforms;
- any communication or transaction that takes place outside the Ocio Platform.

For those activities, refer to the Tenant's own privacy notice.

### 6.3 Other Users

Other Users see only the parts of your Profile that you have published and the Content you choose to share — Public Plan listings, comments and reactions, Chat messages with the addressee, Member-Directory entries, mutual Connections, etc. Specifically:

- **Profile fields** are visible according to your privacy choices and the App's defaults.
- **Member Directory presence** is visible to other Members of the same Community when the Tenant operates a directory and you have not opted out.
- **Plans** you create that are Public are visible to all Members of the relevant Community; **Private Plans** are visible only to invited participants.
- **Chat messages** are visible to the User(s) you sent them to.
- **Email addresses, phone numbers, and other contact details** are **not** visible to other Users by default — they are exchanged only via an explicit contact-exchange action, by you publishing them on your Profile, or where required by law.
- **Internal identifiers** (your raw `user_id`) are never visible to other Users; only your stable Profile Name is exposed.
- **Payment data** is never visible to other Users.

### 6.4 Authorities and law-enforcement

We may disclose personal data to a competent authority where required by law, by valid legal process, or where reasonably necessary to (a) comply with applicable law; (b) enforce these terms; (c) prevent or investigate fraud or abuse; (d) protect the rights, property, or personal safety of any User, Tenant, the Operator, or the public; or (e) report suspected child exploitation per § 11.

### 6.5 Successors

In the event of a merger, acquisition, sale of assets, or insolvency, personal data may be transferred to a successor entity, subject to this policy continuing to apply.

## 7. International transfers and data residency

7.1 **Primary hosting in Germany (EU/EEA).** The Ocio Platform's primary servers are located in Germany. Switzerland and the EU/EEA mutually recognise each other as providing an adequate level of data protection, so transfers between them require no additional safeguard.

7.2 **Possible future relocation within the EU/EEA.** We may relocate the hosting environment to another country **within the EU/EEA** without further notice, provided the level of protection is not reduced. We will not relocate hosting outside the EU/EEA without updating this policy and, where applicable, putting Article 46 GDPR safeguards in place.

7.3 **Limited transfers outside the EEA.** Stripe and Google may process certain telemetry outside the EEA under their own GDPR SCCs. Aside from this, we do not currently transfer personal data outside Switzerland or the EU/EEA.

## 8. Retention

We keep personal data only for as long as we need it.

| Category | Retention |
|---|---|
| Account profile while account is active | For the lifetime of the Ocio Account. |
| Account profile after deletion | Up to 30 days for accidental-deletion recovery, then erased from primary systems; backups age out within 35 days. |
| Booking and payment records | **10 years** after the end of the calendar year of the transaction (Swiss CO art. 958f; German HGB §257 parallel). |
| Access Token plaintext | Until the booked slot ends, then erased. The hash is retained with the Order for the same 10-year accounting period. |
| Chat messages | Until the User or the Tenant deletes them, or until the relevant Community is deleted; backups age out within 35 days. |
| Logs and security telemetry | 90 days, except where a longer retention is needed for an open security or abuse investigation. |
| Marketing-consent records | Until you withdraw consent + 3 years to evidence the prior consent. |
| Inactive accounts | We may delete accounts that have been inactive for **3 consecutive years**, after prior notice by email. |

Where deletion is not technically possible without disrupting other Users (e.g. you appear in another User's chat history or attendee list), we **anonymise** rather than delete: your identifying fields are replaced with a non-identifying placeholder ("deleted account") so the other User's record remains intelligible.

## 9. Your rights

You have the following rights, subject to the conditions and exceptions of applicable law:

- **Access** — request a copy of the personal data we hold about you.
- **Rectification** — have inaccurate data corrected.
- **Erasure** ("right to be forgotten") — have your data deleted, subject to retention obligations in § 8.
- **Restriction** — restrict processing in certain situations.
- **Portability** — receive your data in a structured, commonly used, machine-readable format and transmit it to another controller.
- **Object** — object to processing based on legitimate interests, including profiling for marketing.
- **Withdraw consent** — at any time, with effect for the future only, where processing is based on consent.
- **No automated individual decisions with legal/similarly significant effects** — see § 5.
- **Lodge a complaint** with the FDPIC (Switzerland) or your local EU/EEA data-protection authority.

To exercise any of these rights, contact us at the address in § 13. We may need to verify your identity before responding. We aim to respond within **30 days** (extendable per GDPR Art. 12(3)).

## 10. Security

10.1 We apply technical and organisational measures appropriate to the risk, including:
- HTTPS/TLS in transit;
- password hashing using Supabase Auth (bcrypt / Argon2);
- row-level security (RLS) isolating each Tenant's data in the database;
- a least-privilege role-based permission model for Tenant staff (16-bit permission bitset, e.g. `MANAGE_ORDERS`, `MANAGE_CATALOG`, `MANAGE_PRICING`);
- SHA-256 hashing of Access Tokens for venue verification, with a short-lived plaintext copy retained only for legitimate display and scanning purposes;
- backup rotation;
- access logging and monitoring of administrator actions;
- vulnerability management and security updates.

10.2 No system can be guaranteed perfectly secure. We will notify you of personal-data breaches affecting your data when required by law (GDPR Art. 34, FADP Art. 24).

## 11. Children

11.1 The Ocio Platform is intended for Users **18 years or older**. We do not knowingly collect personal data of children under 18 without parental or guardian consent.

11.2 Where a Tenant offers activities for minors and supports parent/guardian-mediated registration, the parent or guardian assumes responsibility under the Ocio Terms and Conditions. The Operator processes the minor's data on behalf of the parent / guardian and the Tenant.

11.3 Reports of suspected child-safety violations (CSAM, grooming, sextortion, trafficking, sexualisation of minors) are handled per § 14 of the Ocio Terms and Conditions and reported to the appropriate authorities, including **clickandstop.ch** in Switzerland and, where applicable, the National Center for Missing and Exploited Children (NCMEC).

## 12. Changes to this policy

We may amend this Privacy Policy as our processing changes or as the law evolves. Material changes will be notified by email and/or in-App at least **30 days** before they take effect, except where a shorter notice period is required by law.

## 13. Contact

To exercise your rights or ask any question about this policy:

**Apsara Software GmbH**
Mailing address: Hohlstrasse 210, 8004 Zürich, Switzerland
Email: contact@ocioapp.ai
Phone: +41 78 704 2572

---

*Internal note (not for publication): see § 1 EU-representative analysis. Trigger to engage Prighter / VeraSafe / EDPO: first EU-domiciled Tenant goes live, or sustained ~500 EU monthly active users. Re-evaluate Stage at every release-train review.*
