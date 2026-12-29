# Roadmap

One chunk at a time, each leaving the app working.

**Models:** Sonnet builds. Opus designs the harder chunks and reviews anything involving sign-in or money. Haiku handles small mechanical edits. Switch with `/model`.

| # | Chunk | Done when | Model |
|---|---|---|---|
| **1** | **Get it running** | | |
| 1.1 | Run it locally and place an order | It works, and you have seen each service in the Aspire dashboard | Sonnet |
| 1.2 | Tidy CI, remove `ci.yml`, point `package-lock.json` at the public npm registry | Green check on a branch | Sonnet |
| 1.3 | Add CLAUDE.md with build and test commands | | Haiku |
| **2** | **Make it safe** | | |
| 2.1 | Replace the committed signing key | Key gone from the code | Sonnet, Opus review |
| 2.2 | Real secrets, audience and HTTPS checks, no known passwords outside local | No secrets in code | Sonnet, Opus review |
| 2.3 | Admin role; protect product changes | Anonymous changes rejected | Sonnet |
| 2.4 | Users reach only their own orders | Tests prove it | Sonnet |
| 2.5 | Prices come from the catalog | Client prices ignored | Sonnet |
| 2.6 | Remove card data everywhere | Orders still work | Opus design, Sonnet build |
| **3** | **Put it on Azure** | | |
| 3.1 | Budget alert, resource group, GitHub OIDC sign-in | Pipeline can deploy | Sonnet |
| 3.2 | Bicep: VNet, NSG, private DNS, registry, identities, Key Vault, logging | Deployed | Sonnet |
| 3.3 | Bicep: PostgreSQL with the vector extension | Deployed | Sonnet |
| 3.4 | Health checks and settings needed outside local | Services start cleanly in containers | Sonnet |
| 3.5 | Bicep: Container Apps and deploy pipeline, apps not yet public | An order works on Azure | Sonnet, Opus review |
| 3.6 | Bicep: Front Door, WAF rules, header check | Direct access to the apps is refused | Sonnet, Opus review |
| 3.7 | Tear down and rebuild; stop and start | Both work from one command | Sonnet |
| **4** | **Take payment** | | |
| 4.1 | Design the new order flow | Agreed | Opus |
| 4.2 | Honest order errors; lost events retried and dead-lettered | Failures are visible | Sonnet |
| 4.3 | Stripe test checkout and webhook | Test order paid | Sonnet, Opus review |
| **5** | **Make it yours** | | |
| 5.1 | Your shop name, look and products | | Sonnet |

**Progress**

- 1.1 done in a cloud session: build succeeds, 123 tests pass, and the 4 browser tests pass, including placing an order (payment simulated).
- Found on the way: `package-lock.json` points at a Microsoft package feed, and Identity downloads front-end files from `cdnjs` at build time.

**Optional next steps**, each a separate lesson: a product admin page, Service Bus instead of RabbitMQ, a prod environment, Braintree, multi-tenancy.
