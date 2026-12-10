<div align="center">

# Bucky

**Earn Buckies for the things you already do online, then cash them out.**

Surveys · Offers · Games · Videos → PayPal and gift cards

</div>

---

## About

Bucky is a rewards platform. Members earn **Buckies** by completing surveys, partner offers, games and videos, and
cash them out to PayPal or gift cards (100 Buckies = USD 1). Every reward and cash-out is recorded in an append-only
ledger and passes fraud checks before any money moves.

The platform is in active development and not yet open to the public.

## Repositories

| Repository | What it holds |
| --- | --- |
| [**bucky-platform**](https://github.com/BuckyEarn/bucky-platform) | Integration workspace: architecture docs, decision records and a Docker Compose stack that runs everything locally. Pulls in the three repositories below as submodules. |
| [**bucky-backend**](https://github.com/BuckyEarn/bucky-backend) | Node.js and TypeScript services on Fastify: gateway, identity, financial and partners, with shared packages for config, logging, events and messaging. |
| [**bucky-frontend**](https://github.com/BuckyEarn/bucky-frontend) | Next.js apps: **Earn** (the member site) and **Admin** (the staff console), plus the shared design system. |
| [**bucky-infrastructure**](https://github.com/BuckyEarn/bucky-infrastructure) | Ansible, Helm charts, Kubernetes manifests and runbooks for our own servers. |

## Stack

| Area | Tools |
| --- | --- |
| Backend | Node.js, TypeScript, Fastify, PostgreSQL, RabbitMQ, Redis |
| Frontend | Next.js, React, TanStack Query |
| Infrastructure | Docker, K3s, Helm, Argo CD, Ansible |
| Tooling | pnpm, Turborepo, Vitest, Playwright, GitHub Actions |

## Getting started

```bash
git clone --recurse-submodules https://github.com/BuckyEarn/bucky-platform.git
cd bucky-platform
node scripts/local.mjs up
```

This starts the whole platform locally in Docker. See the
[development guide](https://github.com/BuckyEarn/bucky-platform/blob/main/docs/development.md) for prerequisites
and details.

## Security

Please don't open public issues for security problems. Contact the maintainers privately instead.
