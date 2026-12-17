# ENSNAKE Affiliate System

An affiliate platform for ENSNAKE. Affiliates sign up, share referral links and earn commission on the activity of the players they bring in. Admins review payouts and manage affiliates.

## Features

- Affiliate sign-up and login (JWT sessions, hashed passwords)
- Referral link tracking: clicks, referred users, deposits and wagers
- Commission calculation with a configurable platform fee and commission rate
- Withdrawal requests and admin payout approval
- In-app notifications and email verification

## Tech stack

- Next.js + TypeScript
- Prisma ORM (SQLite for local development)
- Tailwind CSS and shadcn/ui

## Running locally

```bash
bun install
bun run db:push
bun run dev
```

---

Built by **Destiny Ajibade** · [github.com/Cyber-Destiny](https://github.com/Cyber-Destiny)
