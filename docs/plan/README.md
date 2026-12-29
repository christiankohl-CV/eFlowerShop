# Learning plan: a small shop on Azure

## Goal

Learn how an online shop works by taking this eShop copy and running one small, secure shop on Azure, built entirely with infrastructure as code, at low cost. It sells any kind of item, not only flowers.

| Document | Contents |
|---|---|
| [architecture.md](architecture.md) | The design and what must be fixed |
| [deployment.md](deployment.md) | Network diagram, security and cost in AUD |
| [roadmap.md](roadmap.md) | Small chunks in order, with the model for each |

## In and out of scope

| In | Later, only if wanted |
|---|---|
| One shop | Multi-tenancy, global admin, instance per shop |
| A dev environment | Production environment |
| Security fixes | Admin web and mobile app |
| Stripe in test mode | Braintree, couriers, delivery slots, guest checkout |
| Bicep and a deploy pipeline | Custom domains, managed firewall rules |

The earlier multi-tenant plan is in git history (`git log -- docs/plan`).

## Decision log

| # | Decision | Why |
|---|---|---|
| 1 | This is a learning project, not yet a product | No clients yet |
| 2 | One shop, any kind of item | Keeps it small and cheap |
| 3 | Business idea (Shopify partner or Azure consulting) is explored separately | Different goal; needs no code |
| 4 | Australia East region, prices in AUD | The shop is in Australia |
| 5 | Azure Front Door as the single entry point | Security |
| 6 | Front Door Standard | Own firewall rules are enough for learning |
| 7 | Dev site reachable from my IP address only | Keeps bots and strangers out |
| 8 | Delete the environment between sessions | Biggest saving |
| 9 | Bicep | Azure only, already familiar |

Proposed, not yet confirmed: Stripe first, dev environment only.

## Business track (no code)

- Ask about five local shop owners what they use now and what annoys them.
- If they want help, try their needs on a Shopify development store.
- Consider whether Azure and IaC consulting is the stronger offer.

## Before using this commercially

- Check the licences of Duende IdentityServer and MediatR 13.1.0 (RPL-1.5 or commercial).
- Revisit everything in the "Later" column.

## Open questions

1. Is there existing networking to connect to?
2. Do you have a domain name to use?
