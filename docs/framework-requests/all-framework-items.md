# Framework request: all additions from the Nestmatch PRD

Prompt for the SaaS starter (framework) chat. Paste everything below the line. Items NEW-16, NEW-17 and NEW-18 are covered in more detail in `app-shell-and-social-login.md`.

---

I'm building a product on this framework (a real-estate lead-generation marketplace: free consumers, realtors as paying businesses, brokers as a second kind of business). Mapping it onto the framework produced 26 additions that I believe are generic: other products in other industries would need them too. Please review each one, tell me whether anything already exists, propose where it fits on the roadmap (an existing item ID or a new one), and suggest an order of work.

Rules:
- Keep everything product-agnostic. Industry details (names, fields, rules, prices, the cap of 4) belong in an industry template (A4) or configuration, never in framework code.
- Everything new is off by default for products that don't use it.
- Don't break existing behaviour or the test suite; add tests for each addition.
- Better Auth (A1b) is already done.

Already confirmed to exist (no work needed): consumer self-signup with no business; family roles with one family per consumer and invites by email; consumer-started connections; business profile fields; plan feature gating and a free plan; paid add-ons on a plan; platform staff roles; audit log; CSV export.

## Needed for the prototype

1. **NEW-1 Brokered connections with a cap.** A consumer consents up front to be connected to up to N businesses of a kind (for example, "up to 4 local providers in my area"). Store a consent record: the exact wording shown (versioned), date and time, and channels agreed (phone, text, email). The platform creates the connections within that consent, tells the consumer which businesses were connected, and stops creating new ones if the consumer withdraws (and notifies the businesses already connected). N is a setting.
2. **NEW-7 Consumer matching subscriptions.** A business subscribes to consumers whose criteria match (for example, an area), with an allocation rule when more businesses want a consumer than the cap allows (start with rotation; make the rule pluggable), skipping businesses that are paused, over their spending cap or out of credit.
3. **NEW-9 Business-owned assets.** An asset can belong to a business (inventory) instead of a single consumer, be viewable by consumers, and move to another business. Consumer interactions with it (saved, removed, with timestamps) can live in the product.
4. **NEW-15 Configurable consumer onboarding.** An intake flow defined as configuration: steps, questions, options, order, branching, and versioned consent wording. Defaults come from the industry template; answers can be collected before sign-in and saved to the consumer profile after. Admin editing UI is needed for go-live.
5. **NEW-20 Consumers created from a public form.** A public enquiry form creates a consumer record with consent saved; the person claims the account by email link and can't sign in until then. One-at-a-time version of B3.
6. **NEW-22 Public site shell.** There are no public pages today. Add a landing page, a pricing page generated from the configured plans and add-ons, legal pages (from A2) and a contact page, with content from the rebrand file and industry template.
7. **NEW-23 Basic CRM on connections.** For each connection, a business can set a stage (stage names configurable per template), keep private notes, and see an activity history.

## Needed for go-live

8. **NEW-5 Business affiliations with parent approvals.** A business can request to affiliate with a parent business; the parent accepts or removes affiliates, approves selected settings for them (which settings is configurable), and sees agreed reports. An affiliate keeps its own data if it leaves.
9. **NEW-6 More than one kind of business per product.** For example, "Realtor" and "Broker", each with its own sign-up, screens, plans and permissions. One sign-in may belong to businesses of different kinds and switch between them.
10. **NEW-12 Usage charges.** Admin-managed prices for usage items (with variation, for example by area), discounts on usage charges (coupons don't apply to usage today), spending caps per period, refunds returned as credits, and a prepaid credit balance with top-ups and low-balance reminders. Extends A3.
11. **NEW-16 Sign in with Apple and Facebook** (see `app-shell-and-social-login.md`).
12. **NEW-17 App shell support and push notifications** (see `app-shell-and-social-login.md`); promote PWA from nice-to-have to the roadmap.
13. **NEW-18 In-app account deletion** (see `app-shell-and-social-login.md`).
14. **NEW-19 Privacy requests and choices.** Consumers ask to see, correct or delete their data; each request gets an ID and a legal deadline based on the person's state; an admin queue; a "Don't sell or share my information" choice; honour the Global Privacy Control browser signal as an opt-out of selling, except where the consumer explicitly asked to be connected. Uses B6 and NEW-18.
15. **NEW-21 Search-engine-ready public pages.** Sitemap, page titles and structured data for public assets.
16. **NEW-24 Business verification.** A verification status only platform admins can set (with the evidence checked), required before selected actions. Prototype can set it by hand; go-live needs an admin queue.
17. **NEW-25 Embeddable widgets and public business pages.** A business embeds a widget showing its public assets on any website (theming, allowed domains, leads go to that business), plus an optional hosted page with a custom domain. Sold as a paid add-on.
18. **NEW-26 Scheduled email reports.** A business picks a report, frequency, time, time zone and recipients; platform admins can manage schedules on a business's behalf; uses B1.
19. **NEW-28 Reason-logged staff access.** Personal details are hidden from platform staff by default; viewing them, or signing in as a user (B6), requires a reason that is written to the audit log.
20. **NEW-30 Accessibility baseline.** WCAG 2.1 AA for framework components and public pages.
21. **NEW-31 Platform invites to create a business.** Platform admins send tracked sign-up links to prospective businesses (relates to the referrals nice-to-have). A prospect list is enough for the prototype.

## Later

22. **NEW-2 Assignment and member-scoped visibility.** Assign a connection to a member; roles see "mine" or "everyone".
23. **NEW-8 One-off invoices for amounts known later** (success fees, commissions), billed to a chosen business. Extends A3.
24. **NEW-11 Sponsored billing.** A parent business pays for its affiliates' plans or usage. Builds on NEW-5.
25. **NEW-13 Detailed sharing settings.** Sharing with a business is all or nothing today; allow sharing some data, not all.
26. **NEW-14 SMS** to consumers and members, with opt-out handling (STOP) and consent checks.

## Notes on existing roadmap items

- **B2 notifications** must cover consumers, not only business members, and include push (NEW-17) as a channel.
- **B7 business metrics** must include usage revenue from A3, not only subscription revenue.

Please reply with:
- For each item: exists already / partly / new, the roadmap ID you'd give it, and rough effort.
- A proposed order of work, prototype items first.
- Any item you think is product-specific rather than framework, and why.
