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
| D19 | The listing page's "Ask about this home" form creates a consumer without sign-in; they claim the account by email link (NEW-20). |
| D20 | The form's consent wording comes from the editable consent text and names the up-to-4-realtors rule (may include the listing agent). |
| D21 | Listing pages are indexable by search engines at go-live, within MLS rules (Section 5). |
| D22 | The For agents page shows the current pricing model, with prices from admin settings (NEW-12). |
| D23 | Privacy choices page at go-live (NEW-19). |
| D24 | The realtor portal splits into a realtor workspace and a broker workspace (no role switch). In-brokerage lead routing is dropped: leads are sold to individual realtors. |
| D25 | Realtors see household members' saves only for members who agreed; when one member adds a realtor, the others are prompted to share too (product prompt, no framework change). |
| D26 | Realtors must be verified (license, MLS agent ID) before buying leads or receiving listing contacts (NEW-24). Prototype: admins set it by hand. |
| D27 | Realtors use the same app as consumers (option B shell) to get push alerts for new leads; text messages are a later fallback. |
| D28 | Realtor listings plugin is a paid add-on: an eye-catching embeddable plugin showing all of a realtor's listings (swipe, value badges, leads to that realtor), plus an optional hosted page. Important; Go-live. |
| D29 | Realtor and broker reports, with email scheduling, are needed for go-live. |
| D30 | The admin console is rebuilt around realtors and brokers: verification queue, admin-set per-lead prices, the 20% rate, add-on prices, lead rules (cap of 4, locked rules); no exclusivity or in-brokerage routing. |
| D31 | Staff see consumers' personal details, or sign in as a user, only after giving a reason that is logged (NEW-28). |
| D32 | Vendors, ads and market data are Later, built on the framework's Advertising spec. |
| D33 | Business metrics (B7) must include usage revenue from leads, not only subscriptions. |
| D34 | Staff permission levels exist in the framework but aren't needed yet; every staff member has full access for now. |
| D35 | Which realtors get a lead when more than 4 want the area: rotate for now. The rule is an admin setting so other options (reply speed, first come, random) can be added later. |
| D36 | Realtors pay for leads from prepaid credits; each lead draws down the balance. |
| D37 | 20% fees are invoiced to the realtor's broker and received by Nestmatch Realty, for now. Expected to change, so who is invoiced is a setting. |
| D38 | Unreported closings are caught later by matching MLS sold records to leads. |
| D39 | Houses whose listing agent isn't on Nestmatch go on a recruitment list: listing agents ranked by buyer interest, invited to join. Until they join and are verified, the house is held by the Nestmatch Realty business. |
| D40 | The listings plugin needs the realtor's broker to approve it and MLS sign-off tracked by admins. |
| D41 | Whether MLS licences allow using listings to create sold leads is unknown; to be asked of each MLS before go-live. |
| D42 | Value estimates are bought from a property-data provider for go-live. |
| D43 | Step 6b is worded as the consumer's own request to be connected. |
| D44 | No attorney review is planned before go-live (owner's decision). |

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

## Section 2: public website (agreed)

The framework has no public pages today, not even a landing page (owner confirmed). NEW-22 adds the public site shell.

| # | Page or feature | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| 1 | Home page: headline, how it works, households, value badges, markets | Public site shell; copy from the real-estate template; brand from the rebrand file | Framework + settings | New | NEW-22, A2, A4 | Prototype |
| 1a | Hero search that starts the interview with the location filled in | Configurable onboarding entered with a pre-filled answer | Framework + settings | New | NEW-15 | Prototype |
| 1b | "Start matching" and "Agent sign in" | Consumer sign-up; member sign-in | Framework | Built | n/a | Prototype |
| 2 | Listing search with filters, value filter, map | Houses are assets; search, filters, map in product | Product | New | NEW-9 | Prototype (value filter Go-live) |
| 2a | MLS credit and disclaimer on every listing | MLS display rules | Product | New (Section 5) | n/a | Prototype |
| 3 | Listing page: photos, facts, features, payment estimate | Asset attributes; photos | Framework + Product | Attributes Built; photos On roadmap | B4 | Prototype |
| 3a | "Is it a good price?": estimate and comparable sales | Value ratings | Product | New (Section 5) | n/a | Go-live |
| 3b | "Ask about this home" form with separate call/text opt-in | Consumer created from a public form; consent record; lead rules | Framework + Product | New | NEW-20, NEW-1, NEW-15 | Prototype |
| 4 | For agents page: lead types, plans, FAQ, "Join as an agent" | Public pricing page generated from configured plans; realtor business sign-up; admin-set lead prices | Framework + settings | Sign-up Built; pricing page New | NEW-22, NEW-12, A4 | Go-live |
| 4a | Broker sign-up | Second kind of business | Framework | New | NEW-6 | Go-live |
| 4b | "Book a demo" | Link to a scheduling tool | Product | New | n/a | Later |
| 5 | Privacy choices: don't sell or share; see, correct or delete my data, with deadlines; browser privacy signals | Privacy request queue; data export; account deletion | Framework | New | NEW-19, B6, NEW-18 | Go-live |
| 6 | Footer: license line, Equal Housing Opportunity, fair housing statement, legal pages | Public site shell; legal pages from the rebrand file; real-estate text from the template | Framework + settings | New / On roadmap | NEW-22, A2, A4 | Prototype |
| 7 | Search engines index listing pages | Sitemap, page titles, structured data for public assets | Framework | New | NEW-21 | Go-live |

Storyboard changes from Section 2: form consent wording names the up-to-4-realtors rule; For agents page uses the current pricing model (no 30-day exclusivity, no $60–$95 range, no 25–35% referral); public pages indexable at go-live.

## Section 3: realtor portal (agreed)

### Realtor workspace

| # | Feature | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| 1 | Realtor sign-up: license number, MLS agent ID, lead areas, ask to join a broker | Business sign-up; business profile fields; affiliation request | Framework + settings | Sign-up and profile fields Built; affiliation New | NEW-5 | Prototype |
| 1a | Realtor verification before buying leads or claiming listings | Business verification status set by platform admins | Framework | New | NEW-24 | Prototype (by hand); Go-live (workflow) |
| 2 | Today: leads waiting with reply timers, activity feed, numbers | Product views; notifications | Product + Framework | New; in-app On roadmap | B2 | Prototype |
| 3 | Leads list and detail: contact, profile, saved homes, consent wording | Connection; consent record | Framework | Built; consent record New | NEW-1 | Prototype |
| 3a | "Shared with up to 4 realtors" on each lead | Brokered connection cap | Framework + Product | New | NEW-1 | Prototype |
| 3b | Lead stages, private notes, activity history | Basic CRM on connections | Framework + settings | New | NEW-23 | Prototype |
| 3c | Refund request within 7 days | Refunds/credits on usage charges | Framework + Product | New | NEW-12 | Go-live |
| 3d | Introduction to a represented buyer's realtor (listing agent subscribers) | Product record between two realtor businesses | Product | New | D6 | Go-live |
| 4 | Clients and households: lists, members, send a home | Connections; families; household lists; share prompt (D25) | Framework + Product | Built; lists New | n/a | Prototype |
| 4a | Where they differ; goals history | Preference learning | Product | New | D17 | Later |
| 5 | My listings: anonymised saves (free), opted-in contacts (subscription) | Business-owned assets; plan gating | Framework + Product | Gating Built; ownership New | NEW-9 | Prototype |
| 5a | Listings matched to the realtor by MLS agent ID | Feed import and matching | Product | New (Section 5) | B1 | Prototype |
| 5b | Pricing tool; show-estimate switch | Value ratings | Product | New (Section 5) | n/a | Go-live |
| 6 | Buy leads: areas, per-lead or 20% model, pause | Matching subscriptions; admin-set prices | Framework + settings | New | NEW-7, NEW-12 | Prototype (free); Go-live (paid) |
| 6a | Weekly budget cap | Spending caps on usage charges | Framework | New | NEW-12 | Go-live |
| 6b | 20% model (broker approval, signed referral agreement) | Affiliation approvals; agreement in product | Framework + Product | New | NEW-5 | Go-live |
| 6c | Charges and invoices | Stripe customer portal; usage line items | Framework | Built; usage On roadmap | A3 | Go-live |
| 7 | New-lead alerts | Email now; push via app shell; text later | Framework | Email Built; push New; text New | B2, NEW-17, NEW-14 | Prototype (email); Go-live (push) |
| 8 | Listings plugin (paid add-on): embeddable plugin with all the realtor's listings, swipe, value badges, leads to the realtor; optional hosted page with custom domain | Embeddable widgets and public business pages; add-on billing | Framework + Product (plugin, MLS display rules) | New; add-on billing Built | NEW-25 | Go-live |
| 9 | Reports and email schedule | Scheduled email reports; background jobs | Framework + Product (report content) | New; jobs On roadmap | NEW-26, B1 | Go-live |
| 10 | Assistant access | Member / Viewer | Framework | Built | n/a | Later |

### Broker workspace

| # | Feature | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| 11 | Broker sign-up | Second kind of business | Framework | New | NEW-6 | Go-live |
| 12 | Affiliated realtors: accept, remove, activity, response times | Affiliations; parent-visible reports | Framework | New | NEW-5 | Go-live |
| 13 | Approve the 20% model per realtor | Affiliation approvals | Framework + Product | New | NEW-5 | Go-live |
| 14 | Brokerage report, emailed on a schedule | Scheduled email reports | Framework | New | NEW-26 | Go-live |
| 15 | Pay for realtors' service (broker fee) | Sponsored billing | Framework | New | NEW-11 | Later |

Storyboard changes from Section 3: separate realtor and broker workspaces (no role switch); remove in-brokerage routing; replace 30-day exclusivity with "shared with up to 4 realtors"; add verification at sign-up; household view shows only members who shared; "My website" becomes the paid listings plugin add-on.

## Section 4: admin console (agreed)

| # | Feature | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| 1 | Overview: subscription numbers (recurring revenue, churn, sign-ups) | Business metrics, including usage revenue (D33) | Framework | On roadmap | B7 | Go-live |
| 1a | Overview: lead numbers (created, sold, matches, lead and add-on revenue, interview-to-lead funnel) | Product dashboards; usage revenue | Product + Framework | New; usage On roadmap | A3 | Prototype (counts); Go-live (revenue) |
| 1b | Needs attention list | Product rules | Product | New | n/a | Go-live |
| 2 | Realtors and brokers: list, plan, add-ons, affiliations, spend; CSV export | Platform admin console; affiliations | Framework | Console Built; affiliations New | NEW-5, NEW-6 | Prototype |
| 2a | Verification queue: license and MLS agent ID | Business verification | Framework + Product | New | NEW-24 | Prototype (by hand); Go-live (queue) |
| 2b | Pause a realtor's lead buying | Product setting on a business | Product | New | n/a | Go-live |
| 2c | Sign in as a user (support) | Support tooling; reason logged | Framework | On roadmap | B6, NEW-28 | Go-live |
| 3 | Consumers: profile, family, connections, consent; contact hidden until a reason is logged | Admin console; reason-logged access | Framework | Console Built; reason logging New | NEW-28 | Go-live |
| 4 | Reports: build and schedule realtor and broker reports on their behalf | Scheduled email reports, admin-managed | Framework + Product | New | NEW-26 | Go-live |
| 5 | Leads ledger: every lead, routing trace, which realtors bought it | Product; brokered connections | Product + Framework | New | NEW-1 | Prototype |
| 5a | Refunds and disputes | Refunds and credits on usage charges | Framework + Product | New | NEW-12 | Go-live |
| 5b | Record a closing for the 20% model and invoice it | One-off invoices | Framework + Product | New | NEW-8 | Later |
| 6 | Pricing: per-lead price by area, discounts, 20% rate, subscription and plugin add-on prices | Admin-set usage prices; plan and add-on prices | Framework + settings | Plans Built; usage prices New | NEW-12 | Go-live |
| 6a | Lead rules: realtor cap (4); locked rules (consent required; represented buyers never sold) | Brokered connection cap; product rules | Framework + Product | New | NEW-1 | Prototype |
| 6b | Interview and consent editor | Configurable onboarding | Framework | New | NEW-15 | Go-live |
| 7 | MLS feeds: health, refresh, compliance checks | Product on background jobs and monitoring | Product | New (Section 5) | B1, B9 | Prototype |
| 8 | Value ratings: thresholds, minimum comparable sales | Product | Product | New (Section 5) | n/a | Go-live |
| 9 | Vendors and ads | Advertising spec | Framework + Product | Future | Advertising spec | Later |
| 10 | Privacy requests with deadlines | Privacy requests | Framework | New | NEW-19 | Go-live |
| 10a | Consent records admin view | Consent record | Framework | New | NEW-1 | Prototype |
| 10b | Audit log | Audit log | Framework | Built | n/a | Prototype |
| 11 | Staff permission levels | Platform staff roles | Framework | Built (not used yet, D34) | n/a | Later |

Storyboard changes from Section 4: tenants become realtors and brokers; add verification queue; pricing becomes per-lead prices, 20% rate and add-on prices; lead rules show the cap and locked rules; remove exclusivity and in-brokerage routing; vendors and ads marked Later.

## Section 5: cross-cutting (agreed)

### 5A. Lead billing

| # | Step | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| A1 | Realtor picks areas and a model per area; 20% needs broker approval and signed referral agreement | Matching subscriptions; affiliation approvals | Framework + Product | New | NEW-7, NEW-5 | Prototype (free); Go-live (paid) |
| A2 | Which realtors get a lead: rotation, as a replaceable admin setting (D35) | Product rule | Product | New | n/a | Prototype |
| A3 | Skip realtors at their weekly budget cap | Spending caps | Framework | New | NEW-12 | Go-live |
| A4 | Prepaid credits; each delivered lead draws down admin price minus discount (D36) | Usage billing; credit balance; admin prices | Framework | On roadmap / New | A3, NEW-12 | Go-live |
| A5 | Low balance and failed top-ups: reminders, then pause buying | Failed-payment emails; reminders | Framework | Email Built; reminders On roadmap | A3 | Go-live |
| A6 | Refunds within 7 days, returned as credits | Refunds and credits | Framework + Product | New | NEW-12 | Go-live |
| A7 | 20% model: fee = commission × 20%, invoiced to the broker for now (setting) | One-off invoices | Framework + Product | New | NEW-8 | Later |
| A8 | Closing statement upload | File uploads | Framework | On roadmap | B4 | Later |
| A9 | Catch unreported closings with MLS sold data | Product | Product | New | n/a | Later |
| A10 | Listing agent subscription; plugin add-on | Plans and add-ons | Framework | Built | n/a | Go-live |
| A11 | Sales tax | Tax | Framework | On roadmap | A3 | Go-live |
| A12 | Broker pays for its realtors | Sponsored billing | Framework | New | NEW-11 | Later |

### 5B. MLS listing feeds

| # | Piece | Framework pieces | Bucket | Status | Roadmap | Priority |
|---|---|---|---|---|---|---|
| B1 | Access to each MLS through Nestmatch Realty's membership | Product | Product | New | n/a | Prototype |
| B2 | Import every few hours into house assets | Background jobs; business-owned assets | Framework + Product | On roadmap / New | B1, NEW-9 | Prototype |
| B3 | Feed health monitoring | Operations | Framework + Product | On roadmap | B9 | Go-live |
| B4 | Recruitment list: listing agents not on Nestmatch, ranked by buyer interest, invited to join; their houses held by Nestmatch Realty meanwhile (D39) | Platform invites to create a business; email deliverability | Framework + Product | New | NEW-31, B8 | Prototype (list); Go-live (invites) |
| B5 | House moves to the listing agent's business when they join and are verified | Verification; asset ownership | Framework + Product | New | NEW-24, NEW-9 | Prototype |
| B6 | Display rules everywhere (brokerage shown, disclaimer, refresh limits, opt-outs, no edits) | Product | Product | New | n/a | Prototype |
| B7 | Listing photos as the MLS allows | Product | Product | New | n/a | Prototype |
| B8 | Plugin needs broker approval and tracked MLS sign-off (D40) | Affiliations; product workflow | Framework + Product | New | NEW-5 | Go-live |
| B9 | Sold data feed for value ratings and closing checks | Product | Product | New | n/a | Go-live |

### 5C. Value ratings

All product; estimates bought from a property-data provider for go-live (D42). Thresholds and minimum comparable sales are admin settings; no badge when sales are too few or the listing broker opts out; "estimate", never "appraisal"; "Room to negotiate", never "Overpriced"; fewer badges in states that don't disclose sale prices. Priority: Go-live.

### 5D. Compliance

| # | Area | What the product does | Framework pieces | Status | Priority |
|---|---|---|---|---|---|
| D1 | Call and text consent | Separate opt-in; exact wording stored; consumer told which realtors got their details; withdrawing consent stops future sales and tells connected realtors | NEW-1 | New | Prototype |
| D2 | State privacy laws and selling leads | Step 6b worded as the consumer's own request (D43) | NEW-15, NEW-19 | New | Prototype |
| D3 | Browser privacy signals | Treated as opt-out of selling, except where the consumer explicitly asked to be connected | NEW-19 | New | Go-live |
| D4 | Referral fees | 20% model through Nestmatch Realty, broker to broker; per-lead prices fixed | Product | New | Go-live |
| D5 | Fair housing | No protected traits or stand-ins in matching, ranking, areas or preference learning | Product | New | Prototype |
| D6 | Realtors' conduct | Realtor terms of service | A2 legal pages | On roadmap | Go-live |
| D7 | Accessibility | WCAG 2.1 AA for public site and app | NEW-30 | New | Go-live |
| D8 | Records | Audit log; consent records | Built / NEW-1 | Built / New | Prototype |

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
| NEW-12 | Usage charges: admin-set prices, discounts, spending caps per period, refunds and credits, prepaid credit balance | Any usage-billed product | Go-live | New (A3) |
| NEW-13 | Detailed sharing settings: share some data with a business, not all | Privacy-sensitive products | Later | New |
| NEW-14 | SMS messages to consumers, with opt-out handling | Any consumer-facing product | Later | New |
| NEW-15 | Configurable consumer onboarding: steps, questions, options, branching, versioned consent wording; defaults from the industry template; editable by platform admins | Every industry template needs an intake flow | Prototype (defaults); Go-live (admin editing) | New (relates to A4) |
| NEW-16 | Sign in with Apple and Facebook (Better Auth providers), with account linking, Apple private relay email, and Meta's data deletion callback. Apple requires an equivalent option when an iPhone app offers Google or Facebook sign-in. | Any product with an iPhone app | Go-live | New (A1b Better Auth is done) |
| NEW-17 | App shell support: push notifications, sign-in links that open inside the app | Any product shipping to app stores | Go-live | New (with PWA) |
| NEW-18 | In-app account deletion for consumers and members (Apple requirement), with confirmation, email receipt and audit log | Any product with an app | Go-live | New (relates to B6) |
| NEW-19 | Privacy requests and choices: consumers ask to see, correct or delete their data; requests get an ID and legal deadline; admin queue; "Don't sell or share" switch; honour Global Privacy Control | Any product with consumers in privacy-law states | Go-live | New (uses B6, NEW-18) |
| NEW-20 | Consumers created from a public form: consent saved; account claimed by email link (one-at-a-time version of B3) | Contact and enquiry forms in any industry | Prototype | New (relates to B3) |
| NEW-21 | Search-engine-ready public pages: sitemap, page titles, structured data for public assets | Catalog and marketplace products | Go-live | New |
| NEW-22 | Public site shell: landing page, pricing page generated from configured plans, legal pages, contact page; content from the rebrand file and industry template | Every product needs a public front door | Prototype | New (A2 and A4 fill it) |
| NEW-23 | Basic CRM on connections: configurable stages, private notes, activity history | Any product where businesses manage consumer relationships | Prototype | New |
| NEW-24 | Business verification: a status only platform admins can set, required before selected actions | Any marketplace | Prototype (by hand); Go-live (workflow) | New |
| NEW-25 | Embeddable widgets and public business pages: a business embeds a widget of its public assets on any website (theming, allowed domains), plus an optional hosted page with custom domain | Catalog and inventory products | Go-live | New |
| NEW-26 | Scheduled email reports: a business picks a report, frequency, time and recipients; platform admins can manage schedules on a business's behalf | Any B2B product | Go-live | New (uses B1) |
| NEW-28 | Reason-logged staff access: personal details hidden from staff by default; viewing them or signing in as a user requires a reason written to the audit log | Any product holding consumer data | Go-live | New (pairs with B6) |
| NEW-30 | Accessibility baseline (WCAG 2.1 AA) for framework components and public pages | Every product | Go-live | New |
| NEW-31 | Platform invites to create a business: tracked sign-up links sent by platform admins to prospective customers | Any B2B product recruiting customers | Prototype (list); Go-live (invites) | New (relates to referrals, nice to have) |
| NEW-1 note | Withdrawing consent stops future connections and notifies businesses already connected | Lead-gen products | Prototype | Note on NEW-1 |
| NEW-19 note | Global Privacy Control is an opt-out of selling, except where the consumer explicitly asked to be connected | Consumer products | Go-live | Note on NEW-19 |
| B7 note | Business metrics include usage revenue (A3), not only subscriptions | Usage-billed products | Go-live | Note for B7 |
| PWA | Promote from nice-to-have to roadmap; groundwork for NEW-17 | Any consumer product | Go-live | On roadmap (nice to have) |
| B2 note | Notifications must cover consumers, not only business members | Any product with consumers | Prototype (email) | Confirm with B2 scope |

A1b (Better Auth) is done. Framework request sent: docs/framework-requests/app-shell-and-social-login.md

Removed as already built: NEW-3 (consumer self-signup), NEW-4 (family roles, one family), NEW-10 (plan gating, free plan), NEW-27 (paid add-ons on a plan), NEW-29 (platform staff roles; not used yet).

## Checks for the owner

All answered. Self-signup: yes. Family roles: yes, one family only. Plan gating and free plan: yes. Coupons on usage: no. Sharing: all or nothing. Consumer profile fields: "sure" (read as yes). Assets: one copy per house, with who saved it and when (swipe history kept in the product). Consent record: assumed not stored today; covered by NEW-1. Consumers can start connections: yes. Family invite by email: yes. Public pages: none exist yet, including no landing page.

## Checks still open

None. Section 3 answers: a broker-owner can also sell as a realtor (assumed one sign-in can belong to both their broker business and realtor business and switch between them; if not, add a framework item); businesses can have extra profile fields; plans support paid add-ons.

## Open questions (product)

- Lead allocation: which options beyond rotation (reply speed, first come, random) and when.
- 20% fees: invoiced to the broker for now; the owner expects this to change.
- Do MLS licences allow using listings to create sold leads? Ask each MLS before go-live.
- Is the introduction to a represented saver's realtor free or subscribers-only?
- Broker fee: price and what it includes.
- Swipe direction: keep left = save, or test right = save?
- Risk accepted without attorney review (D44): call and text consent wording, whether selling leads is a "sale" in each launch state, referral fee structure, MLS licence terms, realtor terms of service.

## Sections

- [x] 0. Core model
- [x] 1. Buyer app
- [x] 2. Public website
- [x] 3. Realtor portal
- [x] 4. Admin console
- [x] 5. Cross-cutting: billing, MLS feeds, value ratings, compliance
- [x] 6. Assemble the PRD (docs/PRD.md, docs/Nestmatch-PRD.docx, Google Doc, Claude Doc)
