<h1 align="center">Douglas Alvarino</h1>
<h3 align="center">Backend & payments engineer. I build the money movement marketplaces run on.</h3>

<p align="center">
  <b>Tampa, FL · Remote</b> · Open to senior backend and payments roles
  <br/>
  <a href="https://www.dalvarino.net">Portfolio & case studies</a> ·
  <a href="https://www.linkedin.com/in/dalvarino">LinkedIn</a> ·
  <a href="mailto:alvarino@usf.edu">Email</a>
</p>

---

### By the numbers

| | |
|---|---|
| **$9.7M+** | processed through the marketplace I run engineering for |
| **24,000+** | bookings on the platform |
| **1 engineer** | me: sole engineer on the whole platform, web, mobile, and backend |
| **~94%** | of the production payment-core code, by git blame |
| **180+** | merged PRs at JamJuice |
| **≤ 1** | charge per recipient per booking, enforced on every path to Stripe |

---

### What I do

I'm a founding full-stack engineer at [JamJuice](https://jamjuice.com), a live-music booking marketplace that has processed **$9.7M+ across 24,000+ bookings**. I started as one of two engineers and am now the sole engineer. I own the whole platform and designed its payments: Stripe Connect payouts, ACH, automated organization billing, and fee logic.

- **Payout engine.** I designed it as a ledger driven by an explicit state machine. Every money state change is a compare-and-set transition the database checks. Stripe calls are idempotent, and webhook reconciliation runs inside database transactions.
- **One charge per recipient, by construction.** Offers get replaced and line-ups change while bank payments are still settling. One shared check runs on every path that can reach Stripe, and anything ambiguous is parked for a human instead of charged.
- **Reliable side effects.** I built a transactional notification outbox: the receipt commits with the charge, delivery is deduplicated per channel, and repeated failures dead-letter with an alert.
- **Production ownership.** I'm the primary maintainer of our Inngest job layer (billing, payments, notifications, exports) and handle Sentry triage, Stripe investigations, and CI/CD. Risky money paths ship behind kill switches after a shadow run.
- **Volume.** 180+ merged PRs across the Next.js web app, Expo/React Native mobile app, and Node.js/MongoDB backend. By git blame, I wrote about 94% of the payment-core code in production.

#### The payout state machine

Every payout lives in one of eight states. The database only accepts moves on this allow-list, so a racing job, a duplicate webhook, or a crash mid-charge can't push money into a state it shouldn't be in.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending
    pending --> submitting: claim + idempotent Stripe call
    submitting --> processing: ACH accepted
    submitting --> paid
    processing --> paid: settled
    paid --> refunded
    submitting --> failed
    processing --> failed
    failed --> processing: Stripe resumes the same charge (only exception)
    submitting --> canceled
    processing --> canceled
    pending --> needs_review: money already in flight
    submitting --> needs_review: ambiguous answer, fail closed
    processing --> needs_review
    paid --> needs_review
    refunded --> [*]
    canceled --> [*]
    needs_review --> [*]
```

The full write-ups, with the failure modes and how each one is handled, are on [dalvarino.net](https://www.dalvarino.net).

---

### Other work

- **[Only Followers](https://onlyfollowers.org)**: creator subscription platform; I was the only engineer through launch. Stripe Connect subscriptions, one-time video unlocks, and live donations, each with its own fee path and per-creator revenue split. Includes a reconciliation audit that cross-checks every payment against the earnings ledger.
- **Aspire Consult LLC**: my consultancy (2024–2026). I built and shipped production software for clients in regulated cannabis (METRC compliance workflows), creator media, and interior design ([Styloop](https://styloop.ai), Stripe Connect payments on client proposals).
- **[SwipeToAdopt.org](https://swipetoadopt.org)**: Rust (Axum) + React pet adoption app, used by about 1,300 people.
- **[MLB Elo ratings](https://github.com/AspireVenom/EloSystem)**: Elo and Bayesian team ratings in Python/PyTorch, with backtesting; about 72% prediction accuracy.

---

### Stack

**Daily:** TypeScript · Node.js · Next.js · React / React Native (Expo) · MongoDB · PostgreSQL (Prisma) · Stripe Connect · Inngest · Sentry · GitHub Actions · Vercel

**Also:** Rust (Axum) · Python · PyTorch

---

### How I work

- **Money paths fail closed.** If the system can't prove a charge is safe, a person decides.
- **Correctness lives in the database.** Invariants are enforced by queries and transitions, not by every caller remembering the rules.
- **Ship risky changes in stages.** Shadow runs, dry-run backfills, and kill switches before full rollout.
- **Boring tech, good tests.** I choose what's easy to operate and test the edge cases that cost money.

---

### GitHub activity

Most of my work is in private repos, so these count private contributions.

<p align="center">
  <img
    src="https://github-readme-stats-omega-nine-40.vercel.app/api?username=AspireVenom&count_private=true&show_icons=true&theme=neon&hide_border=true&hide_rank=true&hide=stars,issues,contribs&v=7"
    alt="GitHub stats"
  />
  <img
    src="https://github-readme-stats-omega-nine-40.vercel.app/api/top-langs?username=AspireVenom&layout=compact&theme=neon&hide_border=true&hide=html,css,scss,less,shell,dockerfile,makefile,batchfile,powershell,hack,cython,ejs,mdx&size_weight=0.5&count_weight=0.5&v=6"
    alt="Top languages"
  />
  <br/>
  <img
    src="https://github-readme-streak-gules.vercel.app?user=Aspirevenom&theme=dark-smoky&hide_border=true&mode=weekly"
    alt="GitHub weekly streak"
  />
</p>
