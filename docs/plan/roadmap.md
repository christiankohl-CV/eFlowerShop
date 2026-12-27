# Roadmap

Each chunk is one branch and pull request, leaves the app working, and has tests. Order may change after the interview.

## Models

API prices per million tokens (input / output), as of December 2026. Subscription plans count usage differently.

| Model | Price | Use for |
|---|---|---|
| Opus 5.6 | $4 / $20 | Design, tenancy, identity, payments, security review |
| Sonnet 5.6 | $2 / $10 | Default for building features, tests, Bicep |
| Haiku 5.5 | $0.10 / $0.50 | Renames, deletions, seed data, small doc edits |
| Fable 5.2 | $8 / $40 | Only when a problem resists Opus |

Switch with `/model`. Good pattern: Opus writes the chunk's short design, Sonnet builds it, Opus reviews anything touching isolation, money or identity.

## Chunks

| # | Chunk | Done when | Model |
|---|---|---|---|
| **0** | **Decide** | | |
| 0.1 | Interview and decision log | Blocking questions answered (1, 2, 3, 6, 9, 16, 17) | Opus |
| 0.2 | Network and edge design, Azure cost estimate | Monthly figures agreed | Opus |
| **1** | **Clean base** | | |
| 1.1 | Build and run tests as they are | Known-good baseline | Sonnet |
| 1.2 | Remove unused sample parts, add CLAUDE.md | Builds and tests pass | Sonnet |
| 1.3 | Trim existing CI workflows, drop `ci.yml`, add secret and dependency scanning | Green check required | Sonnet |
| 1.4 | Resolve MediatR and identity choices | Decision applied | Opus decide, Sonnet build |
| **2** | **Close security and correctness gaps** | | |
| 2.1 | Replace the committed signing key | Key gone; new keys persisted | Sonnet, Opus review |
| 2.2 | Real client secrets, mobile as public client, audience and HTTPS checks, no seeded users outside dev | No secrets in code | Sonnet, Opus review |
| 2.3 | Basic admin role; authorize catalog writes | Anonymous and customer writes rejected | Sonnet |
| 2.4 | Order ownership checks | Users reach only their own orders | Sonnet |
| 2.5 | Server-side pricing | Client prices ignored | Sonnet |
| 2.6 | Remove card data from Identity | Not stored or in tokens | Sonnet |
| 2.7 | Remove card data from Ordering and clients; link buyer directly | Orders still have a buyer | Sonnet, Opus review |
| 2.8 | Honest order errors and idempotency | Failures reported; basket kept | Sonnet |
| **3** | **Reliable events** | | |
| 3.1 | Event envelope (tenant, correlation ID, version) | Agreed and applied | Opus design, Sonnet build |
| 3.2 | Outbox relay, deduplication, retry, dead-letter | Failures redelivered, not lost | Opus design, Sonnet build |
| **4** | **Dev environment** | | |
| 4.1 | Cloud readiness: health, migrations as a step, storefront scale-out, telemetry | Runs with two copies | Sonnet |
| 4.2 | Bicep base: network, identities, Key Vault, registry, monitoring | Deployed | Sonnet, Opus review |
| 4.3 | Data services | Services connect | Sonnet |
| 4.4 | Service Bus event bus | Order flow works | Sonnet |
| 4.5 | Deploy pipeline | Merge deploys to dev | Sonnet |
| **5** | **Multi-tenancy** | | |
| 5.1 | Tenancy and identity design | Agreed | Opus |
| 5.2 | Tenant context, row-level security, two-shop test harness | Harness passes | Opus |
| 5.3 | Tenant service and host-name resolution | Two shops resolve | Sonnet |
| 5.4 | Tenant and staff membership model | | Sonnet |
| 5.5 | Sign-in clients and addresses from the database | New shop needs no deploy | Sonnet, Opus review |
| 5.6 | Tenant claim and enforcement | Cross-shop use rejected | Opus |
| 5.7-5.10 | Isolate Catalog, Basket, events, then Ordering (one each); record usage per tenant | Cross-tenant tests pass | Sonnet, Opus review |
| 5.11 | Isolate or remove webhooks | | Sonnet |
| **6** | **Email and accounts** | | |
| 6.1 | Transactional email | | Sonnet |
| 6.2 | Registration, password reset, staff invites | | Sonnet, Opus review |
| **7** | **Admin web** | | |
| 7.1 | Shell and sign-in with MFA | Roles see only their pages | Sonnet |
| 7.2 | Platform: create, configure, suspend a tenant (subdomain) | New shop live | Sonnet |
| 7.3 | Product options and add-ons | | Opus design, Sonnet build |
| 7.4 | Shop: products and images | | Sonnet |
| 7.5 | Shop: orders, staff, audit log | | Sonnet |
| **8** | **Order, delivery, payment** | | |
| 8.1 | Order model and state design | Agreed | Opus |
| 8.2 | Recipient, card message, currency, tax | | Sonnet |
| 8.3 | Delivery zones and fees | | Sonnet |
| 8.4 | Delivery dates, cut-off, capacity, stock reservation, pickup | No overselling | Sonnet |
| 8.5 | Order states; create returns an ID | | Sonnet, Opus review |
| 8.6 | Payment records, webhooks, deduplication | | Sonnet, Opus review |
| 8.7 | Stripe checkout | Test order paid | Sonnet, Opus review |
| 8.8 | Refunds | Test order refunded | Sonnet |
| **9** | **Storefront** | | |
| 9.1 | Per-shop theme and branding | Two shops look different | Sonnet |
| 9.2 | Guest basket | | Sonnet |
| 9.3 | Guest order | No account needed | Sonnet, Opus review |
| **10** | **Production** | | |
| 10.1 | Prod Bicep and edge | Deployed with approval | Sonnet, Opus review |
| 10.2 | Custom domains | | Sonnet |
| 10.3 | Privacy tools, rate limits | | Sonnet |
| 10.4 | Security review, load test, restore drill, alerts | Findings closed | Opus |
| **11** | **Later** | | |
| 11.1 | Braintree | Same tests pass | Sonnet |
| 11.2 | Courier providers | Booked in sandbox | Sonnet |
| 11.3 | Admin app (MAUI Hybrid) | | Sonnet |
| 11.4 | Cost per tenant view | | Sonnet |
| 11.5 | Subscription billing for shops | | Opus design, Sonnet build |

A first real shop needs phases 1-10. Phases 2 and 3 are worth doing even if other plans change.
