---
title: Nestmatch PRD
date: November 29, 2026
---

## Problem and users

Nestmatch turns home searching into swiping, and every saved house into a lead for a realtor. It is built on the owner's multi-tenant SaaS framework (Next.js, Better Auth, Prisma on Neon, Stripe, Resend, Vercel), reusing it wherever it fits and extending it where another industry would need the same thing.

**The problem**

- **Buyers** face hundreds of listings with no sense of which fit or which are good value, and couples search in separate apps and text links at midnight.
- **Realtors** pay for leads that are stale, shared with many agents, and say nothing about what the buyer actually wants.
- **Brokers** have little say over how their realtors buy leads and pay referral fees.

**Users**

| User | Who they are | Pays? | What they get |
| --- | --- | --- | --- |
| Consumer | A home buyer; free to use; may work with one realtor | No | Swipe-based search, value badges, a shared household search, help from up to 4 local realtors if they ask |
| Family | A consumer's household (one family per consumer) | No | Lists of homes everyone saved, homes waiting on them, homes someone ruled out |
| Realtor | Independent professional, with or without a broker; verified license and MLS agent ID | Yes | Area leads (per lead or 20% of commission at closing), matches from their own clients, interest in their listings, a listings plugin add-on, reports |
| Broker | A company whose realtors are employees or independent contractors | Possibly (broker fee) | Approves the 20% model and plugin for its realtors, sees their activity, gets brokerage reports |
| Nestmatch staff | Platform admins | n/a | Verification, pricing and lead rules, MLS feeds, recruitment, compliance |

**Phases**

- **Prototype:** mobile website with real listings, tested with a few realtors and buyers.
- **Go-live:** public launch, including the app in the App Store and Google Play.
- **Later:** after launch.

Clickable storyboards: [buyer app](https://claude.ai/artifact/FCfxdSMzAr8R5dFCrCFC6L), [public website](https://claude.ai/artifact/DRn48tEczg4XCcpqKbQVYq), [realtor portal](https://claude.ai/artifact/FaUW2vEmoutLpMcZeFkHHB), [admin console](https://claude.ai/artifact/SnRWFY7hwXoP8gwJyH8Qxk).

## Vocabulary and lead model

A lead is created when a family saves a house; who gets it, and what they pay, depends on whether the family already has a realtor and who listed the house.

| Term | Meaning | In the framework |
| --- | --- | --- |
| Consumer | A free home buyer | Consumer account |
| Family | The consumer's household; one per consumer | Family, with roles |
| Realtor | Independent professional who buys leads | Business |
| Broker | Company realtors work for; approves the 20% model | A second kind of business, linked to realtors by affiliation |
| House | A listing shown in the app | One asset per house, owned by the listing agent's business (Nestmatch Realty holds it until that realtor joins) |
| Lead area | ZIP code, school district or city | Matching subscription criteria |

**Lead types**

| Lead type | Who gets it | Unit | Payment | Cap |
| --- | --- | --- | --- | --- |
| Match | The family's own realtor | Family saves any house | Free notification | n/a |
| Area lead | Buyer's agents subscribed to the area, taken in turns | One family × one area | Prepaid credits at an admin-set price per lead (example $30, discounts possible), or 20% of the realtor's commission at closing with nothing up front (broker approves; invoiced to the broker for now) | Up to 4 realtors per consumer (admin setting) |
| Listing interest | The listing agent | One family × one listing | Free plan: anonymised data for all saves. Listing agent subscription (per realtor): contact details of savers who opted in, counted toward the cap | Shared with area leads |
| Introduction | Listing agent and the buyer's own realtor | A represented buyer saves the listing | Part of the listing agent subscription | n/a |

Rules that apply to every lead:

- The consumer asked to be connected ("Connect me with up to 4 local realtors"); the exact wording, time and channels are stored.
- Contact details include only family members who each agreed.
- A buyer who already has a realtor is never sold to another realtor.
- "Why?" reasons are never shown to any business.

## User journeys

Six journeys, taken from the storyboards and updated with the decisions in this PRD.

**1. Consumer: from first visit to first leads**

1. Lands on the website or opens the app; searches by ZIP code, city or school district.
2. Answers four questions without an account: home type, where, features, price and financing.
3. "Save your search": signs in with Apple, Google, Facebook or an email link; adds phone and move timeline.
4. Answers: working with a realtor? If yes, finds or invites them (saves become matches). If no: "Connect me with up to 4 local realtors", with separate opt-in for calls and texts, or "just browsing". Then invites anyone they're searching with.
5. A 5-second thinking screen, then swipes: left saves ("House saved"), right removes ("House removed"). Each card shows a value badge (go-live).
6. Is told which realtors received their details; can withdraw consent at any time.

**2. Household: deciding together**

1. A partner accepts the email invite and joins the family with a role (partner, family, viewer).
2. Each swipes on their own; the household sees Common (everyone saved), Waiting on you (a partner saved, you haven't seen) and Denied (someone removed). A setting turns "one no rules it out" into "mark it split".
3. "Review what Sam saved" puts a partner's saves first in the deck.
4. If one member adds a realtor, the others are asked whether to share their saves too.

**3. Buyer's agent: buying and working area leads**

1. Signs up, enters license number and MLS agent ID, asks to join their broker; Nestmatch verifies them.
2. Picks lead areas and, per area, per-lead pricing or 20% of commission (needs broker approval); tops up prepaid credits; sets a weekly cap.
3. Gets a push alert when a lead arrives (shared with up to 4 realtors, taken in turns), sees contact details, consent wording, house profile and saved homes, and a reply timer.
4. Moves the lead through stages with private notes; requests a refund within 7 days if the details are bad (returned as credits).
5. Gets matches free when their own clients save houses; sees their households' lists.

**4. Listing agent: interest in their listings**

1. Their listings arrive from the MLS feed and are matched to them by MLS agent ID.
2. On the free plan, sees anonymised interest for every save (counts, budgets, timelines, household size).
3. With the listing agent subscription, also gets contact details of savers who opted in, and is introduced to the realtor of any represented saver.
4. Can buy the listings plugin add-on: an eye-catching plugin of all their listings for their own website (needs broker approval and MLS sign-off).

**5. Broker: overseeing realtors**

1. Signs up as a broker; accepts realtors' requests to affiliate.
2. Approves the 20% model and plugin requests per realtor.
3. Sees realtors' activity and reply times; receives a brokerage report by email on a schedule. Paying for realtors comes later.

**6. Nestmatch staff: running the marketplace**

1. Verifies realtors and brokers.
2. Sets per-lead prices by area, discounts, the 20% rate, add-on prices, the realtor cap and the allocation rule.
3. Watches MLS feeds; works the recruitment list of listing agents not yet on Nestmatch, ranked by buyer interest.
4. Handles refunds, privacy requests, consent records; every look at a consumer's contact details needs a logged reason.

## Feature list

Every storyboard feature, sorted by area. Bucket: Framework (other industries need it too), Framework + settings (generic mechanism, real-estate details in the A4 template), Product (real-estate lead generation only). Status: Built, On roadmap, or New.

| Area | Feature | Bucket | Status | Roadmap item | Priority |
| --- | --- | --- | --- | --- | --- |
| Core | Realtors as businesses; assistants as members or viewers | Framework | Built | — | Prototype (assistants Later) |
| Core | Brokers as a second kind of business | Framework | New | NEW-6 | Go-live |
| Core | Realtor–broker affiliation; broker approvals | Framework | New | NEW-5 | Go-live |
| Core | Consumers (self-signup), families with roles, family invites | Framework | Built | — | Prototype |
| Core | Consumer–realtor connections, started by either side | Framework | Built | — | Prototype |
| Core | Brokered connections: consent to up to 4 realtors, consent record, consumer told who | Framework | New | NEW-1 | Prototype |
| Core | Houses as assets owned by the listing agent's business | Framework + settings | New | NEW-9, A4 | Prototype |
| Core | Swipe history: who saved or removed which house, when | Product | New | — | Prototype |
| Core | Industry wording and house catalog | Framework + settings | On roadmap | A2, A4 | Prototype |
| Buyer app | Interview: home type, where, features, price (before sign-in) | Framework + settings | Built (profile fields); flow New | NEW-15, A4 | Prototype |
| Buyer app | "Save your search": Apple, Google, Facebook or email link | Framework | Built (Google, email); New (Apple, Facebook) | NEW-16 | Prototype (Apple, Facebook Go-live) |
| Buyer app | Step 6: realtor? / up to 4 realtors with consent / household | Framework + settings | Built / New | NEW-1, NEW-15 | Prototype |
| Buyer app | Admin-editable interview and consent wording | Framework | New | NEW-15 | Go-live |
| Buyer app | Thinking screen; swipe deck; pop-ups; wrap-up | Product | New | — | Prototype |
| Buyer app | Saving creates a lead (match, area lead, listing interest) | Product | New | — | Prototype |
| Buyer app | Household lists, veto setting, review partner's saves | Product | New | — | Prototype |
| Buyer app | Value badge on cards | Product | New | — | Go-live |
| Buyer app | New-match email alerts | Framework | On roadmap | B1, B2 | Go-live |
| Buyer app | App in the App Store and Google Play (app shell), push, in-app account deletion | Framework | New | NEW-16, NEW-17, NEW-18, PWA | Go-live |
| Buyer app | "Why?" reasons, family picks, rethink goals | Product | New | — | Later |
| Buyer app | Text alerts | Framework | New | NEW-14 | Later |
| Website | Public site shell: home, pricing, legal, contact | Framework + settings | New | NEW-22, A2, A4 | Prototype |
| Website | Listing search, filters, map, MLS credits | Product | New | — | Prototype |
| Website | Listing page; "Ask about this home" creates a consumer, claimed by email link | Framework + Product | New | NEW-20, NEW-1 | Prototype |
| Website | "Is it a good price?" with comparable sales | Product | New | — | Go-live |
| Website | For agents page with current pricing; broker sign-up | Framework + settings | New | NEW-22, NEW-12, NEW-6 | Go-live |
| Website | Privacy choices and data requests | Framework | New | NEW-19, B6, NEW-18 | Go-live |
| Website | Search-engine-ready listing pages | Framework | New | NEW-21 | Go-live |
| Website | Accessibility (WCAG 2.1 AA) | Framework | New | NEW-30 | Go-live |
| Realtor portal | Verification of license and MLS agent ID | Framework | New | NEW-24 | Prototype (by hand); Go-live |
| Realtor portal | Today view with reply timers | Product | New | — | Prototype |
| Realtor portal | Leads: contact, consent, profile, "shared with N of 4" | Framework + Product | Built / New | NEW-1 | Prototype |
| Realtor portal | Lead stages, private notes, activity history | Framework + settings | New | NEW-23 | Prototype |
| Realtor portal | Clients and households, share prompt, send a home | Framework + Product | Built / New | — | Prototype |
| Realtor portal | My listings: anonymised interest (free), opted-in contacts (subscription) | Framework + Product | Built (plans) / New | NEW-9 | Prototype |
| Realtor portal | Introductions to represented buyers' realtors | Product | New | — | Go-live |
| Realtor portal | Buy leads by area; per-lead or 20%; pause | Framework + settings | New | NEW-7, NEW-12, NEW-5 | Prototype (free); Go-live (paid) |
| Realtor portal | Prepaid credits, weekly cap, refunds as credits | Framework | New | NEW-12, A3 | Go-live |
| Realtor portal | Push alerts for new leads in the app | Framework | New | NEW-17, B2 | Go-live |
| Realtor portal | Listings plugin add-on, optional hosted page | Framework + Product | New | NEW-25 | Go-live |
| Realtor portal | Pricing tool for listings | Product | New | — | Go-live |
| Realtor portal | Reports with email schedule | Framework + Product | New | NEW-26, B1 | Go-live |
| Broker workspace | Affiliated realtors, approvals, brokerage report | Framework | New | NEW-5, NEW-26 | Go-live |
| Broker workspace | Pay for realtors (broker fee) | Framework | New | NEW-11 | Later |
| Admin | Realtors and brokers, CSV export, audit log | Framework | Built | — | Prototype |
| Admin | Verification queue | Framework + Product | New | NEW-24 | Prototype (by hand); Go-live |
| Admin | Leads ledger with routing trace; lead rules (cap, rotation, locked rules) | Product + Framework | New | NEW-1 | Prototype |
| Admin | Pricing: per-lead by area, discounts, 20% rate, add-on prices | Framework + settings | New | NEW-12 | Go-live |
| Admin | Refunds and disputes | Framework + Product | New | NEW-12 | Go-live |
| Admin | Recruitment list and invites to join | Framework + Product | New | NEW-31, B8 | Prototype (list); Go-live (invites) |
| Admin | Consumers with reason-logged contact view; sign in as a user | Framework | New / On roadmap | NEW-28, B6 | Go-live |
| Admin | Business metrics including usage revenue | Framework | On roadmap | B7 | Go-live |
| Admin | Privacy request queue; consent records | Framework | New | NEW-19, NEW-1 | Go-live (consent records Prototype) |
| Admin | Vendors and ads | Framework + Product | Future | Advertising spec | Later |
| Billing | Listing agent subscription; plugin add-on | Framework | Built | — | Go-live |
| Billing | Sales tax; failed-payment reminders | Framework | On roadmap | A3 | Go-live |
| Billing | 20% fees at closing, invoiced to the broker for now | Framework + Product | New | NEW-8 | Later |
| Billing | Catch unreported closings with MLS sold data | Product | New | — | Later |
| MLS | Feed import every few hours; display rules; photos | Product | New / On roadmap | B1 | Prototype |
| MLS | Feed monitoring | Framework + Product | On roadmap | B9 | Go-live |
| MLS | Plugin broker approval and MLS sign-off | Framework + Product | New | NEW-5 | Go-live |
| Value ratings | Bought estimates; thresholds; no badge when unreliable | Product | New | — | Go-live |
| Compliance | Fair housing rules in matching and ranking | Product | New | — | Prototype |

## Framework changes the product needs

26 additions go back to the framework roadmap: 7 for the prototype, 14 for go-live, 5 later. Five more turned out to exist already (consumer self-signup, family roles, plan gating and free plan, paid add-ons, staff roles). Better Auth (A1b) is done.

| ID | Addition | Why it's generic | Priority |
| --- | --- | --- | --- |
| NEW-1 | Brokered connections with a cap: consumer consents up front to up to N businesses of a kind; consent record with exact wording, time and channels; platform creates the connections; consumer told who; withdrawing stops future ones | Any marketplace or lead-gen product | Prototype |
| NEW-7 | Consumer matching subscriptions: businesses subscribe to consumers whose criteria match (area) | Lead generation; ties to the Advertising spec | Prototype |
| NEW-9 | Business-owned assets that consumers can view | Inventory, rentals, events | Prototype |
| NEW-15 | Configurable consumer onboarding: steps, wording, options, branching, versioned consent text; admin editing at go-live | Every industry template needs an intake flow | Prototype |
| NEW-20 | Consumers created from a public form, claimed by email link | Contact forms in any industry | Prototype |
| NEW-22 | Public site shell: landing, pricing from plans, legal, contact | Every product needs a front door | Prototype |
| NEW-23 | Basic CRM on connections: stages, private notes, activity history | Any product managing consumer relationships | Prototype |
| NEW-5 | Business affiliations with parent approvals | Franchises, agencies, contractors | Go-live |
| NEW-6 | More than one kind of business per product | Two-sided B2B products | Go-live |
| NEW-12 | Usage charges: admin-set prices, discounts, spending caps, refunds and credits, prepaid credit balance | Any usage-billed product | Go-live |
| NEW-16 | Sign in with Apple and Facebook, account linking, Apple relay email, Meta data deletion callback | Any product with an iPhone app | Go-live |
| NEW-17 | App shell support: push notifications, sign-in links that open in the app (with PWA promoted to the roadmap) | Any product in the app stores | Go-live |
| NEW-18 | In-app account deletion | App store requirement | Go-live |
| NEW-19 | Privacy requests and choices with deadlines; Global Privacy Control | Consumer products in privacy-law states | Go-live |
| NEW-21 | Search-engine-ready public pages | Catalog and marketplace products | Go-live |
| NEW-24 | Business verification set by platform admins (by hand in the prototype) | Any marketplace | Go-live |
| NEW-25 | Embeddable widgets and public business pages with custom domains | Catalog and inventory products | Go-live |
| NEW-26 | Scheduled email reports, also managed by admins | Any B2B product | Go-live |
| NEW-28 | Reason-logged staff access to personal data and sign-in-as | Any product holding consumer data | Go-live |
| NEW-30 | Accessibility baseline (WCAG 2.1 AA) | Every product | Go-live |
| NEW-31 | Platform invites to create a business, with tracked links (list in the prototype) | B2B products recruiting customers | Go-live |
| NEW-2 | Assignment and member-scoped visibility | CRM products with teams | Later |
| NEW-8 | One-off invoices for amounts known later | Success fees, commissions | Later |
| NEW-11 | Sponsored billing: a parent business pays for its affiliates | Franchises, agencies | Later |
| NEW-13 | Detailed sharing settings (share some data, not all) | Privacy-sensitive products | Later |
| NEW-14 | SMS to consumers and members, with opt-out | Any consumer product | Later |

Notes for existing roadmap items: B2 notifications must cover consumers, not only business members; B7 business metrics must include usage revenue from A3, not only subscriptions.

The app shell and sign-in items already have a ready-to-paste request (app-shell-and-social-login.md); the full list has one too (all-framework-items.md), both in the repository's docs/framework-requests folder.

## Decisions log

The 44 decisions agreed while mapping the storyboards to the framework, in the order they were made.

| # | Decision |
| --- | --- |
| D1 | Realtors get consumer contact details as part of a lead; consent is given up front. |
| D2 | A house shown in the app is a framework asset. |
| D3 | One lead per family. |
| D4 | Two buying models: area leads (buyer's agents) and listing interest (listing agents). |
| D5 | Listing agents on the free plan see anonymised data for all saves on their listings. |
| D6 | Subscribing listing agents get opted-in savers' contact details, counted toward the cap. |
| D7 | Family leads include only members who each consented. |
| D8 | Listing agent subscription is priced per realtor. |
| D9 | Possible broker fee: a broker pays for its realtors' service without using it. |
| D10 | Lead prices are set by admins; discounts must be possible. |
| D11 | Each realtor is a framework business; a broker is a separate business realtors affiliate with. |
| D12 | A consumer belongs to one family only. |
| D13 | "Why?" reasons are never shown to any business. |
| D14 | Interview steps 1–4 work without an account; sign-in at step 5. |
| D15 | Step 6 is three questions (realtor? up to 4 realtors with consent? household?); lender removed; all of it configurable. |
| D16 | Email alerts first; text later. |
| D17 | "Why?" reasons, family picks and rethink goals are Later. |
| D18 | Prototype as a mobile website; go-live as the same site in an App Store / Google Play app shell; purchases stay on the website. |
| D19 | The listing form creates a consumer without sign-in, claimed by email link. |
| D20 | The form's consent wording names the up-to-4-realtors rule. |
| D21 | Listing pages are indexable by search engines at go-live, within MLS rules. |
| D22 | The For agents page shows the current pricing, from admin settings. |
| D23 | Privacy choices page at go-live. |
| D24 | Realtor and broker workspaces are separate; no lead routing inside a brokerage. |
| D25 | Realtors see only the household members who agreed to share; others are prompted. |
| D26 | Realtors are verified before buying leads or receiving listing contacts. |
| D27 | Realtors use the same app for push alerts; text later. |
| D28 | The listings plugin is a paid add-on at go-live. |
| D29 | Realtor and broker reports with email scheduling at go-live. |
| D30 | The admin console is rebuilt around realtors and brokers, verification, new pricing and lead rules. |
| D31 | Staff need a logged reason to see consumer contact details or sign in as a user. |
| D32 | Vendors, ads and market data are Later, on the Advertising spec. |
| D33 | Business metrics include usage revenue. |
| D34 | Staff permission levels exist but everyone has full access for now. |
| D35 | Lead allocation rotates for now; the rule is an admin setting. |
| D36 | Realtors pay for leads from prepaid credits. |
| D37 | 20% fees are invoiced to the broker and received by Nestmatch Realty, for now; who is invoiced is a setting. |
| D38 | Unreported closings are caught later with MLS sold data. |
| D39 | Listing agents not on Nestmatch go on a recruitment list; their houses are held by Nestmatch Realty until they join. |
| D40 | The listings plugin needs broker approval and tracked MLS sign-off. |
| D41 | Whether MLS licences allow selling leads created from listings is unknown; ask each MLS. |
| D42 | Value estimates are bought from a property-data provider for go-live. |
| D43 | The connect step is worded as the consumer's own request. |
| D44 | No attorney review before go-live (owner's decision). |

## Open questions and accepted risks

**Open questions**

- Lead allocation: which options beyond rotation (reply speed, first come, random), and when?
- 20% fees: invoiced to the broker for now; what will it change to?
- Do MLS licences allow using listings to create leads that are sold? Ask each MLS before go-live.
- Is the introduction to a represented buyer's realtor free, or for subscribers only?
- Broker fee: price and what it includes.
- Swipe direction: keep left = save, or test right = save with users?
- Example prices to replace: per-lead price by area, listing agent subscription, plugin add-on.
- Confirm one sign-in can belong to both a broker business and a realtor business (broker-owners who sell).

**Accepted risks (no attorney review before go-live, D44)**

| Risk | Why it matters | Mitigation in the product |
| --- | --- | --- |
| Call and text consent wording | Telemarketing law allows per-message damages for calls or texts without proper written consent | Exact wording, time and channels stored per consumer (NEW-1); separate opt-in for calls and texts |
| Selling leads under state privacy laws | Paying for a consumer's details can count as a "sale" that consumers may opt out of | Connect step worded as the consumer's own request (D43); privacy choices and Global Privacy Control (NEW-19) |
| Referral fee structure | Most states only allow brokers to share commissions | 20% fees routed through Nestmatch Realty to the broker (D37) |
| MLS licence terms | Some licences limit uses beyond showing listings to consumers | Ask each MLS in writing (D41); display rules enforced everywhere |
| Realtor conduct | Realtors contacting consumers is outside Nestmatch's direct control | Realtor terms of service; verification (NEW-24) |
