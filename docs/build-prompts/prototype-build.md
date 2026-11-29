# Build prompt: Nestmatch prototype

Prompt for a coding session (Claude Code) in the Nestmatch product repository. Before starting, copy these files into that repository's `docs/` folder: `docs/PRD.md`, `docs/PRD-working.md`, `docs/framework-requests/all-framework-items.md`, and the four storyboards in `storyboard/` (`index.html` buyer app, `website.html`, `agent.html` realtor portal, `admin.html`). Paste everything below the line.

---

You're building the **prototype** of Nestmatch, a real-estate lead-generation product, on top of my multi-tenant SaaS framework (Next.js 16, React 19, Prisma + Postgres on Neon, Better Auth, Stripe, Resend, Vercel). This repository was created from that framework.

## Read first

1. `docs/PRD.md`: the product requirements. The feature table marks every feature with a bucket (Framework / Framework + settings / Product), a status (Built / On roadmap / New) and a priority (**Prototype** / Go-live / Later).
2. `docs/PRD-working.md`: the same content with every decision (D1–D44) and the reasoning.
3. `docs/framework-requests/all-framework-items.md`: the 26 framework additions (NEW-1 … NEW-31) requested from the framework repo.
4. The storyboards in `docs/storyboard/`: clickable HTML mock-ups. Open them in a browser. They show screens, wording and flows, but they are mock-ups, not code to copy.
5. The framework's own code and docs in this repo, so you reuse what exists (consumers, families, connections with consent, businesses, members and roles, assets catalog, plans and add-ons, audit log, admin console, emails).

## Scope: Prototype only

The prototype is a **mobile-first website** with **real listing data**, tested with a few realtors and buyers. Build only rows marked **Prototype** in the PRD feature table. Explicitly out of scope: payments for leads (deliver them free, but record what would have been charged), value badges, the app-store shell, Apple/Facebook sign-in, push, SMS, the listings plugin, reports, broker workspace, privacy request queue, "Why?" reasons, family picks, rethink goals, vendors and ads.

## Architecture

- **One codebase and one deployment** for buyers, realtors and Nestmatch staff, with separate entry points (public site and buyer app at the root, realtor workspace under the business routes, admin in the framework admin console).
- **Heavy and scheduled work runs in background jobs**, not in web requests: MLS import, lead allocation, alert emails. Use the framework's B1 background jobs if it exists; if not, use Vercel Cron routes behind a small job interface so they can move to B1 later.
- **Framework vs product.** Product-only code lives in a clear product area (for example `src/product/` or the repo's equivalent). Do not edit framework internals to add product features.
- **Framework gaps.** These framework items are needed for the prototype: NEW-1 (brokered connections with a cap and consent record), NEW-7 (matching subscriptions by area), NEW-9 (business-owned assets), NEW-15 (configurable onboarding), NEW-20 (consumer created from a public form), NEW-22 (public site shell), NEW-23 (basic CRM on connections). For each one, first check whether the framework already has it. If it doesn't, **stop and tell me** before building anything. I'll either get it built in the framework repo or approve a thin product-side version behind an interface named after the item (for example `brokeredConnections`), marked `TODO(NEW-1): replace with framework`.

## Domain rules (must hold everywhere)

- Consumers are free. Realtors are framework **businesses** (each realtor is their own business). Brokers come later.
- **One family per consumer; one lead per family.** If two members save the same house, it's one lead.
- Lead types:
  - **Match:** the family's own realtor (an existing connection) is notified when they save a house. Free.
  - **Area lead:** a family with no realtor that asked to be connected becomes one lead per family × area (ZIP code, school district or city). Delivered to **at most 4 realtors** (admin setting) subscribed to that area, chosen by **rotation**. Skip realtors who are paused, unverified, or over their weekly cap. In the prototype nothing is charged, but record the price that would apply.
  - **Listing interest:** the listing agent of the saved house. Without a subscription they see **anonymised** interest only (counts, budget ranges, timelines, household size). Contact details go only to subscribers, and only for buyers who opted in to listing-agent contact; these count toward the cap of 4.
- **A buyer who already has a realtor is never delivered to another realtor.**
- Contact details in a lead include only family members who each consented.
- Every delivery requires a **consent record**: the exact wording shown (versioned), date and time, and channels (email, phone, text). Calls and texts need a separate opt-in. Withdrawing consent stops future deliveries.
- "Why?" reasons (later) are never shown to any business.
- Realtors must be **verified** (license number, MLS agent ID) before receiving leads or listing contacts. In the prototype, an admin sets this by hand.
- **Fair housing:** matching, ranking and lead areas must never use protected characteristics or stand-ins for them. Add a test that fails if consumer protected attributes ever enter matching.
- **MLS display rules:** every listing shows the listing brokerage, MLS number and disclaimer; respect opt-out flags; never alter listing content.

## Milestones (one pull request each; plan before code)

0. **Plan.** Read everything, then write `docs/prototype-plan.md`: which framework pieces you'll reuse, which framework gaps you found, a proposed Prisma schema for the product tables, and the milestone breakdown below with estimates. **Wait for my approval before writing code.**
1. **Branding and catalog.** Configure name, colours and wording (Consumer, Family, Realtor, House). Define the house catalog: types condo / attached / free standing / multi-family, plus beds, baths, garage, price, square feet, features.
2. **Listings.** An MLS import job behind an adapter interface (RESO Web API shape), plus a fixture loader with about 500 realistic sample listings for one market, since live MLS access isn't confirmed (D41). Houses are framework assets owned by the listing agent's business, or by a "Nestmatch Realty" platform business until that realtor joins. Store MLS number, source, listing agent MLS ID, listing brokerage, status, photos (URLs), and opt-out flags. Track last-seen time and mark houses removed from the feed.
3. **Buyer onboarding.** Interview steps 1–4 without an account (kept in the browser). Step 5 "Save your search": sign in with Google or an email link; phone and move timeline. Step 6, three questions: working with a realtor (find or invite them: a connection)? If not, "Connect me with up to 4 local realtors" (consent screen with versioned wording and a separate call/text opt-in) or "just browsing". Then searching with anyone (family invite with role). Steps, wording and branching come from configuration (NEW-15 or its stand-in).
4. **Swipe deck.** Matching query from the profile, the thinking screen, swipe left to save and right to remove (match the storyboard), "House saved" / "House removed" pop-ups with the lead hint, wrap-up screen. Store every swipe: consumer, family, house, action, time.
5. **Lead engine.** On save, decide match / area lead / listing interest; enforce the rules above. Make it idempotent and family-deduplicated. Allocation runs as a background job with a rotation cursor per area and a full routing trace stored per lead. Match notifications by email (Resend). **This is the core of the product: test it thoroughly** (unit tests for every rule, plus an end-to-end test from swipe to delivery).
6. **Households.** Common / Waiting on you / Denied / Split lists calculated from members' swipes; veto setting per family; "Review what your partner saved" first in the deck; when one member adds a realtor, prompt the others to share.
7. **Realtor workspace (prototype parts).** Sign-up with license number and MLS agent ID; verification status shown; Today with reply timers; leads list and detail (contact, consent wording, profile, saved homes, "shared with N of 4"); stages, private notes and activity (NEW-23); clients and households (only members who shared); My listings with anonymised interest; buy leads by area (free in the prototype, with a weekly cap and pause).
8. **Public site (prototype parts).** Home page with hero search that starts the interview; listing search and listing page with MLS credits; "Ask about this home" form that creates a consumer with consent and an email link to claim the account (NEW-20); footer with license line, Equal Housing Opportunity and fair housing statement.
9. **Admin (prototype parts).** Verification by hand; leads ledger with routing trace; lead rules (cap, rotation as the only active option); consent records view; recruitment list of listing agents not on Nestmatch ranked by saves (no invites yet). Use the framework audit log for every admin action.

## Quality bar

- Mobile-first and accessible (keyboard, labels, contrast; aim for WCAG 2.1 AA).
- Tests for every lead rule, consent, the cap, rotation, family dedupe, "never sell a represented buyer", the fair housing guard and MLS display rules. Keep the framework's existing tests passing.
- Seed script with sample realtors, consumers, families and listings so the whole flow can be demoed.
- Keep `docs/PRD-working.md` current: if a decision changes or a question comes up, add it with the next D-number and ask me.

## How to work with me

- Plan first (milestone 0); don't write code until I approve the plan.
- One milestone per pull request, with a short summary, screenshots of new screens on a phone-sized viewport, and test results.
- If something in the PRD is ambiguous or conflicts with the framework, ask; don't guess. Mark anything you're unsure exists in the framework as "Check" and I'll verify it.
