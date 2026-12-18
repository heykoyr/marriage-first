# Marriage First

**A matchmaking web app for adults who want to marry, designed so that trust is built into the product's rules rather than added to its interface.**

Live at **[marriagefirst.app](https://marriagefirst.app)** · Recently launched · No members yet

![Discover, discovery preferences, a mutual match and a conversation in the Marriage First web app](images/app-overview.png)

<sub>Screens from the running app with fictional test profiles. The test profiles use temporary stock photos, which are blurred here.</sub>

---

## The problem

General dating apps reward volume: endless swiping, low-effort openers and profiles that say little about what someone actually wants. People looking for marriage have to work out who is serious, filter for values that matter to them (faith, family, where to live) and protect themselves from deception, all in a product that wasn't built for that.

Marriage First starts from three working hypotheses. None of them is validated yet (see [Status and limits](#status-and-limits)):

1. People who want marriage prefer an **eligible, explainable pool** to either random swiping or fully assigned matches.
2. Stating intent, values and timing up front **reduces mismatched conversations**.
3. For commitment-minded people, **visible safety and privacy matter more than engagement mechanics**.

The product boundaries are deliberate. It is for adults aged 18 and over, of any faith or none, anywhere in the world. It never promises marriage and never assigns partners: people choose, and the system recommends.

## My role

I'm the product designer and founder. I own the product strategy, the UX and visual design, the design system, every product and policy decision, and acceptance testing. I also run the operation: administration, moderation and the regulatory work.

**The code was built mainly by AI coding agents working from my specifications.** I wrote the product specs, design authority documents and numbered acceptance criteria. I set the constraints the agents had to respect, reviewed their output in real browsers and on devices, and approved or sent back each release. The working method is part of the project:

- **A decision log** of 35+ dated, owner-approved decisions, each with its reasoning and what would change it.
- **A design authority document** (tokens, type scale, components and governance) that the build checks automatically.
- **Specialist agent roles** for product, UX, trust and safety, privacy, QA and accessibility. They review independently, and no agent may mark a hypothesis as validated.
- **Evidence rules:** no invented research, metrics, testimonials or member activity. Major visual refinements were recorded with before-and-after screenshots at six screen widths, in Chromium and WebKit.

From first commit (23 Oct 2026) to a live product with real accounts, verification and moderation took about seven weeks and roughly 430 commits.

## Key design decisions

Each decision below is enforced in the product, not just described in copy.

| Problem | Decision | How it's enforced |
|---|---|---|
| Unwanted messages are the main harm in dating products | **Nobody can message anyone without mutual interest.** Interest is expressed, accepted or declined; only a match opens a chat. | Postgres functions check mutual eligibility and blocks before an interest is written. A message can only be sent within an active match, and a block between the two people stops it. Row-level security denies everything else by default. |
| Compatibility percentages imply science that doesn't exist | **No match scores.** For You orders people by a plain points total (shared values 2 each, shared faith 3, preferred age 2, same country 3, same city 1, openness to distance up to 2). | The ranking is a database function, and the product explains suggestions in plain words. |
| Filters can silently empty the pool | **Dealbreakers are kept separate from preferences.** Age can be a strict dealbreaker or not. Values "help order your matches and never rule anyone out." "My country first" ranks local people first without hiding international ones; only "Choose specific countries" filters. | Choosing specific countries is the only hard location filter, and it is never widened automatically. |
| Faith and identity are sensitive and easily mis-inferred | **Faith, nationality and partner gender are optional and self-declared.** Nothing is inferred from photos, names or location. | Sensitive fields need explicit consent to be stored and used. Partner gender is chosen independently of your own. |
| Precise data creates real-world risk | **Privacy by default.** Location is city and country, with no GPS or distance. Date of birth stays private and only the age is shown. Daily answers are private unless shared. | Profile, chat and verification media sit in private storage behind short-lived signed links; chat media links expire in 2–5 minutes. |
| Low-effort, high-volume outreach | **You must add a photo before expressing interest, and a more complete profile allows more interests.** | The app checks these rules before an interest is sent. |
| Fake profiles | **Optional selfie verification with manual review**, a verified badge, and an option to discover verified profiles only. | Verification selfies are deleted after a decision and excluded from backups. |

## Product tour

**Onboarding: three screens, with privacy explained at the point of entry**

![Onboarding: about you, who you'd like to meet, and adding a first photo](images/onboarding.png)

**Connecting: a photo is required before interest, profiles are read in full, matches start from received interest, and report and block are always one tap away**

![Photo requirement before interest, profile sheet, Likes, and the conversation menu with Report and Block](images/connection.png)

**The five tabs: Discover (Explore grid), Daily, Chats, Profile**

![Explore grid, Daily conversation prompts and activities, Chats empty state, and the Profile tab with completion suggestions](images/tabs.png)

Daily replaces the usual feed with one shared question and two short activities per day (one edition per day, in UTC). Answers stay private unless you choose to share them, and you can compare answers with a match only if you have both chosen to share.

**Public website**

![Marriage First homepage on desktop](images/homepage-desktop.jpg)

<sub>The homepage uses licensed stock photography. The people shown are not members.</sub>

Also built but not shown here: Edit and Preview profile, photo/video/voice profile media, chat with photos, video and voice messages, notifications and web push, a moderation and administration console with an audit trail, account deletion, and regional pricing for an optional membership (built and tested in sandbox, switched off).

## How it works

```mermaid
flowchart LR
  subgraph Device["Member's device"]
    B["Web app (PWA)<br/>secure session cookie"]
  end
  subgraph CF["Cloudflare"]
    W["Next.js on Workers<br/>validation, media re-encoding,<br/>access checks"]
    T["Turnstile bot check"]
    E["Email sending<br/>(sign-in codes)"]
    R2["R2: encrypted backups"]
  end
  subgraph SB["Supabase (EU)"]
    A["Auth + Postgres<br/>row-level security,<br/>consent and block rules, audit log"]
    S["Private storage<br/>short-lived signed links"]
  end
  B --> W
  B -.-> T
  W --> A
  W --> S
  A --> E
  A -. weekly snapshot,<br/>tested restore .-> R2
```

Two parts of the design matter most to the product:

- **Safety rules run in the database.** Blocks, mutual consent, eligibility and moderation removals are enforced by Postgres functions and row-level security (35 migrations, 40 policies), so a broken screen can't bypass them.
- **The same interface runs on two kinds of data.** Product screens are shared between real member accounts and a local fictional data set used for design review and tests. Build-time checks guarantee the fictional data never appears on the live site.

| Layer | Choice |
|---|---|
| Front end | Next.js 16 (App Router), React 19, strict TypeScript, Tailwind CSS 4, mobile-first PWA |
| Back end | Supabase: Auth (email code and Google), Postgres, Storage |
| Hosting | Cloudflare Workers (built with vinext); Vercel kept as a standby |
| Quality | 146 unit test files, 91 Playwright browser specs on Chromium and WebKit, axe accessibility checks, database tests for access rules, automated design-token and production-boundary checks |
| Operations | Weekly encrypted backups with automated restore tests, sanitized error logging, an admin and moderation console with audit trail |

## Design system

One typeface (Onest), a white canvas, one accent colour (raspberry `#E30B5C`), pill-shaped controls and a fixed mobile type scale (24px page titles down to 11px timestamps). Touch targets are at least 44px and form inputs at least 16px, and user zoom stays enabled. The tokens live in a single design authority document, and an automated check fails if the code drifts from it.

## Status and limits

- **Live with real accounts, no members yet.** There are no usage, retention or outcome numbers, and this page claims none. Registration is controlled by a server-side switch (closed, invite-only or open) checked on every new account.
- **No user research has been done yet.** The hypotheses above are untested. Research protocols are written, but no interviews have taken place.
- **Payments are built but switched off** until there is commercial approval and real demand.
- **English only at launch.** Draft translations exist but are not offered.
- **Moderation is founder-run.** Adding a second moderator is a documented condition for growth.
- Compliance groundwork includes a data protection impact assessment, a UK Article 27 representative and UK Online Safety Act assessments. None of these is a claim of regulatory approval.

## About this repository

The product source code is private. This repository is a public showcase of the project. I'm happy to walk through the code, the decision log or the design documentation on request.

Images © Marriage First. All rights reserved.
