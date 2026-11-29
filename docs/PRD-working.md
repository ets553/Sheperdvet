# Nestmatch PRD: working notes

Built on the owner's multi-tenant Next.js SaaS framework. Sections are agreed one at a time.

- **Status:** Built · On roadmap (ID) · New · Check (owner to verify in the framework code)
- **Bucket:** Framework · Framework + settings (usually the A4 real-estate template) · Product
- **Priority:** Prototype (mobile website with real data, tested with a few realtors and buyers) · Go-live (needed before public launch) · Later

## Vocabulary

| Term | Meaning | Pays? |
|---|---|---|
| Consumer | A home buyer using Nestmatch for free. May work with one realtor. | No |
| Family | A consumer's household. One family per consumer. One lead per family. | No |
| Realtor | Independent professional; may or may not belong to a broker. Has relationships with consumers. Buys leads. A framework business. | Yes |
| Broker | A company with realtors as employees or independent contractors. Approves the 20% pricing model. May pay for its realtors. A second kind of framework business. | Possibly (broker fee) |
| House | A listing shown in the app. One framework asset per house, owned by the listing agent's business. | n/a |
| Lead area | ZIP code, school district or city; the same terms consumers search with. | n/a |

## Lead types

| Type | Who gets it | Unit | Payment | Cap |
|---|---|---|---|---|
| Match | The consumer's own realtor | Family saves any house | Free notification | n/a |
| Area lead | Buyer's agents who bought the area | One family × one area | Admin-set price per lead (placeholder $30, discounts possible) or 20% of commission at closing with nothing up front (broker approves) | 4 realtors per consumer (admin-set) |
| Listing interest | The listing agent | One family × one listing | Free plan: anonymised data for all saves. Subscription (per realtor): contact details of savers who opted in to listing-agent contact, counted toward the cap; introduction to a represented saver's realtor (assumed subscribers only). | Shared cap |

Contact details in any lead include only family members who each consented.

## Decisions

| # | Decision |
|---|---|
| D1 | Realtors get consumer contact details as part of a lead: consent is given up front. |
| D2 | A house shown in the app is a framework asset. |
| D3 | One lead per family. |
| D4 | Two buying models: area leads (buyer's agents) and listing interest (listing agents). |
| D5 | Non-subscribing listing agents see anonymised data for all saves on their listings. |
| D6 | Subscribing listing agents get opt-in savers' contact details, counted toward the cap. |
| D7 | Family leads include only members who each consented. |
| D8 | Listing agent subscription priced per realtor. |
| D9 | Possible broker fee: a broker pays for its realtors' service without using it. |
| D10 | Lead prices are set by admins; discounts must be possible. |
| D11 | Each realtor is a framework business; a broker is a separate business that realtors affiliate with. |
| D12 | A consumer belongs to one family only (storyboard change: no multi-household membership; a helper joins as a viewer). |
| D13 | "Why?" reasons are never shown to any business (product rule, since framework sharing is all or nothing). |
| D14 | Interview steps 1–4 work without an account; sign-in comes at step 5 ("Save your search"). |
| D15 | Step 6 becomes three questions: working with a realtor? want up to 4 realtors to help (with consent)? searching with anyone? Lender option dropped. Questions, order, options, branching, consent wording and the cap are configuration, not code (NEW-15). |
| D16 | Email alerts first; text messages later. |
| D17 | "Why?" reasons, family picks and rethink goals are Later. |
| D18 | Prototype runs as a mobile website. Go-live ships the same site inside an App Store / Google Play app shell (option B). Consumer app stays free; all realtor purchases stay on the website. |

## Section 0: core model (agreed)

| Concept | Framework piece | Bucket | Status | Priority |
|---|---|---|---|---|
| Realtor | Business | Framework | Built | Prototype |
| Realtor's assistant | Member / Viewer in the realtor's business | Framework | Built | Later |
| Broker | A second kind of business | Framework | New (NEW-6) | Go-live |
| Realtor belongs to broker; broker approves 20% model | Business affiliation with parent approvals | Framework | New (NEW-5) | Go-live |
| Broker pays for its realtors | Sponsored billing | Framework | New (NEW-11) | Later |
| Consumer | Consumer account (self-signup with no business) | Framework | Built | Prototype |
| Family | Families with roles; one family per consumer; invite by email | Framework | Built | Prototype |
| Consumer ↔ realtor relationship | Consent-based connection; either side can start it | Framework | Built | Prototype |
| What a connected realtor sees | All-or-nothing sharing; "Why?" reasons never shown to businesses (product rule) | Framework + Product | Built; detailed sharing New (NEW-13) | Prototype |
| Open lead sold to up to 4 realtors | Brokered connections with a cap and consent record | Framework | New (NEW-1) | Prototype |
| Buy leads by area | Consumer matching subscriptions | Framework + settings | New (NEW-7) | Prototype |
| House | One asset per house, owned by its listing agent's business | Framework + settings (A4 catalog) | Built mechanism; business ownership New (NEW-9) | Prototype |
| Who saved or removed a house, and when | Product table: consumer, family, house, saved/removed, timestamp | Product | New | Prototype |
| Houses from the MLS feed | Scheduled import job | Product, on B1 | B1 on roadmap | Prototype |
| House profile | Consumer profile fields | Framework + settings | Built | Prototype |
| Listing agent subscription; free tier | Plan feature gating; free plan | Framework | Built | Go-live |
| Per-lead price | Usage-based billing with admin-set prices | Framework | On roadmap (A3); price list New (NEW-12) | Go-live |
| Discounts | Coupons (subscriptions); discounts on lead charges | Framework | On roadmap (A3); usage discounts New (NEW-12) | Go-live |
| 20% at closing | One-off invoices | Framework | New (NEW-8, under A3) | Later |
| Match notification | Email; in-app notifications | Framework | Email Built; in-app On roadmap (B2) | Prototype |
| Industry wording | Rename + real-estate template | Framework + settings | On roadmap (A2, A4) | Prototype |

## Section 1: buyer app (agreed)

| # | Feature | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| 1 | Home type (icon tiles, multi-select) | Asset catalog types; consumer profile fields | Framework + settings | Built | A4 | Prototype |
| 2 | Where (ZIP, city, school district, radius) | Profile fields; area lookup | Framework + settings; Product | Fields Built; lookup New | A4 | Prototype |
| 3 | Features (beds, baths, garage, must-haves) | Profile fields matching house attributes | Framework + settings | Built | A4 | Prototype |
| 4 | Price range and financing; payment estimate | Profile fields; estimate in product | Framework + settings; Product | Built; estimate New | A4 | Prototype |
| 1–4 | Interview before sign-in (kept in browser) | n/a | Product | New | n/a | Prototype |
| 5 | "Save your search": sign in, phone, timeline | Consumer sign-up (magic link, Google); profile fields | Framework | Built | n/a | Prototype |
| 6a | "Working with a realtor?": find or invite them | Consumer-started connection | Framework | Built | n/a | Prototype |
| 6b | "Want up to 4 realtors to help?" with consent wording | Brokered connections; consent record | Framework | New | NEW-1 | Prototype |
| 6c | "Searching with anyone?": invite family | Family invite by email, with role | Framework | Built | n/a | Prototype |
| 1–6 | Configurable steps, wording, options, branching, consent versions, cap | Configurable consumer onboarding | Framework + settings | New | NEW-15 | Prototype (defaults); admin editing Go-live |
| 7 | Thinking screen | n/a | Product | New | n/a | Prototype |
| 8 | Swipe deck (save or remove, pop-ups) | Business-owned assets; swipe history in product | Framework + Product | Assets Built; ownership New | NEW-9 | Prototype |
| 8a | Saving creates a lead (match, area lead, listing interest) | Product rules on connections and families | Product | New | n/a | Prototype |
| 8b | Match notification to the consumer's realtor | Email; in-app later | Framework | Email Built; in-app On roadmap | B2 | Prototype |
| 8c | Value badge on cards | n/a | Product | New (Section 5) | n/a | Go-live |
| 9 | "Why?" reasons (private) | n/a | Product | New | D13 | Later |
| 10 | Wrap-up screen | n/a | Product | New | n/a | Prototype |
| 11 | Household lists (Common, Waiting on you, Denied, Split) | Calculated from family members' swipes | Product on framework families | Families Built; lists New | n/a | Prototype |
| 11a | Veto setting per family | Product setting keyed to the family | Product | New | n/a | Prototype |
| 12 | Review what your partner saved | n/a | Product | New | n/a | Prototype |
| 13 | Family picks vs. picks for you | Preference learning | Product | New | n/a | Later |
| 14 | Rethink your goals | Profile fields; comparison in product | Framework + Product | Fields Built; check-in New | n/a | Later |
| 14a | New matching homes alert (email) | Scheduled jobs; notifications | Framework | On roadmap | B1, B2 | Go-live |
| 15 | Text message alerts | SMS | Framework | New | NEW-14 | Later |
| 16 | App in the App Store and Google Play (app shell) | Shell support, push, in-app sign-in links; Sign in with Apple and Facebook; in-app account deletion | Framework | New | NEW-16, NEW-17, NEW-18, PWA | Go-live |
| 17 | Industry wording | Rename; template | Framework + settings | On roadmap | A2, A4 | Prototype |

Storyboard changes from Section 1: move sign-in to step 5; rebuild step 6 as three questions with a consent screen; remove the lender option; remove "Keep it private" (replaced by "just browsing", which sells no leads).

## Framework roadmap additions (to take back to the framework repo)

| ID | Addition | Generic because | Priority | Status |
|---|---|---|---|---|
| NEW-1 | Brokered connections with a cap: up-front consent to up to N businesses of a kind; a consent record storing the exact wording, date and time, and channels (phone, text, email); platform creates connections; consumer told who | Any marketplace or lead-gen product | Prototype | New |
| NEW-2 | Assignment and member-scoped visibility | Any CRM-style product with teams | Later | New |
| NEW-5 | Business affiliations with parent approvals | Franchises, agencies, independent contractors | Go-live | New |
| NEW-6 | More than one kind of business per product | Two-sided B2B products | Go-live | New (possibly part of A4) |
| NEW-7 | Consumer matching subscriptions | Lead-gen, related to Advertising spec | Prototype | New |
| NEW-8 | One-off invoices for amounts known later | Success fees, commissions | Later | New (A3) |
| NEW-9 | Business-owned assets: an asset that belongs to a business rather than one consumer, viewable by consumers. Removed if the framework already allows it. | Inventory, rentals, events | Prototype | New |
| NEW-11 | Sponsored billing: parent business pays for affiliates | Franchises, agencies | Later | New |
| NEW-12 | Admin-managed prices for usage charges; discounts on usage charges | Any usage-billed product | Go-live | New (A3) |
| NEW-13 | Detailed sharing settings: share some data with a business, not all | Privacy-sensitive products | Later | New |
| NEW-14 | SMS messages to consumers, with opt-out handling | Any consumer-facing product | Later | New |
| NEW-15 | Configurable consumer onboarding: steps, questions, options, branching, versioned consent wording; defaults from the industry template; editable by platform admins | Every industry template needs an intake flow | Prototype (defaults); Go-live (admin editing) | New (relates to A4) |
| NEW-16 | Sign in with Apple and Facebook (Better Auth providers), with account linking, Apple private relay email, and Meta's data deletion callback. Apple requires an equivalent option when an iPhone app offers Google or Facebook sign-in. | Any product with an iPhone app | Go-live | New (A1b Better Auth is done) |
| NEW-17 | App shell support: push notifications, sign-in links that open inside the app | Any product shipping to app stores | Go-live | New (with PWA) |
| NEW-18 | In-app account deletion for consumers and members (Apple requirement), with confirmation, email receipt and audit log | Any product with an app | Go-live | New (relates to B6) |
| PWA | Promote from nice-to-have to roadmap; groundwork for NEW-17 | Any consumer product | Go-live | On roadmap (nice to have) |
| B2 note | Notifications must cover consumers, not only business members | Any product with consumers | Prototype (email) | Confirm with B2 scope |

A1b (Better Auth) is done. Framework request sent: docs/framework-requests/app-shell-and-social-login.md

Removed as already built: NEW-3 (consumer self-signup), NEW-4 (family roles, one family), NEW-10 (plan gating, free plan).

## Checks for the owner

All answered. Self-signup: yes. Family roles: yes, one family only. Plan gating and free plan: yes. Coupons on usage: no. Sharing: all or nothing. Consumer profile fields: "sure" (read as yes). Assets: one copy per house, with who saved it and when (swipe history kept in the product). Consent record: assumed not stored today; covered by NEW-1. Consumers can start connections: yes. Family invite by email: yes.

## Open questions (product)

- Percentage fees: invoiced to the broker or the realtor? Attorney to confirm broker-to-broker rules per state.
- Is the introduction to a represented saver's realtor free or subscribers-only?
- Broker fee: price and what it includes.
- Swipe direction: keep left = save, or test right = save?

## Sections

- [x] 0. Core model
- [x] 1. Buyer app
- [ ] 2. Public website
- [ ] 3. Realtor portal
- [ ] 4. Admin console
- [ ] 5. Cross-cutting: billing, MLS feeds, value ratings, compliance
- [ ] 6. Assemble the PRD
