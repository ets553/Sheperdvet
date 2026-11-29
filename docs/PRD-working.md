# Nestmatch PRD: working notes

Built on the owner's multi-tenant Next.js SaaS framework. Sections are agreed one at a time.
Status values: **Built**, **On roadmap (ID)**, **New**, **Check** (owner to verify in the framework code).
Buckets: **Framework**, **Framework + settings** (usually the A4 real-estate template), **Product**.

## Vocabulary

| Term | Meaning | Pays? |
|---|---|---|
| Consumer | A home buyer using Nestmatch for free. May work with one realtor. | No |
| Family | A consumer's household. One lead per family. | No |
| Realtor | Independent professional; may or may not belong to a broker. Has relationships with consumers. Buys leads. | Yes |
| Broker | A company with realtors as employees or independent contractors. Approves the 20% pricing model. May pay for its realtors. | Possibly (broker fee) |
| House | A listing shown in the app. A framework asset, linked many-to-many to consumers (saved, removed) and to its listing agent. | n/a |
| Lead area | ZIP code, school district or city; the same terms consumers search with. | n/a |

## Lead types

| Type | Who gets it | Unit | Payment | Cap |
|---|---|---|---|---|
| Match | The consumer's own realtor | Family saves any house | Free notification | n/a |
| Area lead | Buyer's agents who bought the area | One family × one area | Admin-set price per lead (placeholder $30, discounts possible) or 20% of commission at closing with nothing up front (broker approves) | 4 realtors per consumer |
| Listing interest | The listing agent | One family × one listing | Non-subscribers: anonymised data for all saves. Subscribers (per realtor): contact details of savers who opted in to listing-agent contact; counts toward the cap of 4. Introduction to a represented saver's realtor (assumed subscribers only). | Shared cap of 4 |

Contact details in any lead include only family members who each consented.

## Decisions

| # | Decision |
|---|---|
| D1 | Realtors get consumer contact details as part of a lead: consent is given up front. |
| D2 | A house shown in the app is a framework asset, linked many-to-many to consumers. |
| D3 | One lead per family. |
| D4 | Two buying models: area leads (buyer's agents) and listing interest (listing agents). |
| D5 | Non-subscribing listing agents see anonymised data for all saves on their listings. |
| D6 | Subscribing listing agents get opt-in savers' contact details, counted toward the cap of 4. |
| D7 | Family leads include only members who each consented. |
| D8 | Listing agent subscription priced per realtor. |
| D9 | Possible broker fee: a broker pays for its realtors' service without using it. |
| D10 | Lead prices are set by admins; discounts must be possible. |
| D11 | Each realtor is a framework business; a broker is a separate business that realtors affiliate with. |
| D12 | A consumer belongs to one family only (storyboard change: no multi-household membership; a helper joins as a viewer). |
| D13 | "Why?" reasons are never shown to any business (product rule, since framework sharing is all or nothing). Proposed. |

## Section 0: core model (agreed)

| Concept | Framework piece | Bucket | Status | Priority |
|---|---|---|---|---|
| Realtor | Business | Framework | Built | MVP |
| Realtor's assistant | Member / Viewer in the realtor's business | Framework | Built | Later |
| Broker | A second kind of business | Framework | New (NEW-6) | MVP |
| Realtor belongs to broker; broker approves 20% model | Business affiliation with parent approvals | Framework | New (NEW-5) | MVP |
| Broker pays for its realtors | Sponsored billing | Framework | New (NEW-11) | Later |
| Consumer | Consumer account (self-signup with no business) | Framework | Built | MVP |
| Family | Families with roles; one family per consumer | Framework | Built | MVP |
| Consumer ↔ realtor relationship | Consent-based connection | Framework | Built | MVP |
| Open lead sold to up to 4 realtors | Brokered connections with a cap | Framework | New (NEW-1) | MVP |
| Buy leads by area | Consumer matching subscriptions | Framework + settings | New (NEW-7) | MVP |
| House | One asset per house, owned by its listing agent's business | Framework + settings (A4 catalog) | Built mechanism; business ownership New (NEW-9) | MVP |
| Who saved or removed a house, and when | Product table: consumer, family, house, saved/removed, timestamp | Product | New | MVP |
| What a connected realtor sees | All-or-nothing sharing; "Why?" reasons never shown to businesses (product rule) | Framework + Product | Built; detailed sharing New (NEW-13, Later) | MVP |
| Houses from the MLS feed | Scheduled import job | Product, on B1 | B1 on roadmap | MVP |
| House profile | Consumer profile fields (owner answered "sure"; read as existing) | Framework + settings | Built (confirm) | MVP |
| Listing agent subscription; free tier for non-subscribers | Plan feature gating; free plan | Framework | Built | MVP |
| Per-lead price | Usage-based billing with admin-set prices | Framework | On roadmap (A3); price list New (NEW-12) | MVP |
| Discounts | Coupons (subscriptions); discounts on lead charges | Framework | On roadmap (A3); usage discounts New (NEW-12) | MVP |
| 20% at closing | One-off invoices | Framework | New (NEW-8, under A3) | Later |
| Match notification | Notifications + email | Framework | On roadmap (B2); email Built | MVP |
| Industry wording | Rename + real-estate template | Framework + settings | On roadmap (A4) | MVP |

## Framework roadmap additions (to take back to the framework repo)

| ID | Addition | Generic because | Priority | Status |
|---|---|---|---|---|
| NEW-1 | Brokered connections with a cap: up-front consent to up to N businesses of a kind; a consent record storing the exact wording, date and time, and channels (phone, text, email); platform creates connections; consumer told who | Any marketplace or lead-gen product | MVP | New |
| NEW-2 | Assignment and member-scoped visibility | Any CRM-style product with teams | Later | New |
| NEW-5 | Business affiliations with parent approvals | Franchises, agencies, independent contractors | MVP | New |
| NEW-6 | More than one kind of business per product | Two-sided B2B products | MVP | New (possibly part of A4) |
| NEW-7 | Consumer matching subscriptions | Lead-gen, related to Advertising spec | MVP | New |
| NEW-8 | One-off invoices for amounts known later | Success fees, commissions | Later | New (A3) |
| NEW-9 | Business-owned assets: an asset that belongs to a business (the listing agent) rather than one consumer, viewable by consumers. Removed if the framework already allows it. | Inventory, rentals, events | MVP | New |
| NEW-11 | Sponsored billing: parent business pays for affiliates | Franchises, agencies | Later | New |
| NEW-12 | Admin-managed prices for usage charges; discounts on usage charges | Any usage-billed product | MVP | New (A3) |
| NEW-13 | Detailed sharing settings: share some data with a business, not all | Privacy-sensitive products | Later | New |

Removed as already built: NEW-3 (consumer self-signup), NEW-4 (family roles, one family), NEW-10 (plan gating, free plan).

## Checks for the owner

All answered. Self-signup: yes. Family roles: yes, one family only. Plan gating and free plan: yes. Coupons on usage: no. Sharing: all or nothing. Consumer profile fields: "sure" (read as yes). Assets: one copy per house, with who saved it and when (swipe history kept in the product). Consent record: assumed not stored today; covered by NEW-1.

## Open questions (product)

- Percentage fees: invoiced to the broker or the realtor? Attorney to confirm broker-to-broker rules per state.
- Is the introduction to a represented saver's realtor free or subscribers-only?
- Broker fee: price and what it includes.

## Sections

- [x] 0. Core model
- [ ] 1. Buyer app
- [ ] 2. Public website
- [ ] 3. Realtor portal
- [ ] 4. Admin console
- [ ] 5. Cross-cutting: billing, MLS feeds, value ratings, compliance
- [ ] 6. Assemble the PRD
