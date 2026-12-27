# Design

Keep eShop's services as they are. Changing its structure is not needed to learn from it.

## Fix before the site is reachable on the internet

Found by reading the code, not by running it.

| Issue | Where |
|---|---|
| The token signing private key is committed to the repo. Treat it as public | `Identity.API/tempkey.jwk`, `Program.cs` |
| Any signed-in user can read, cancel or ship any order; user ID and prices come from the request | `Ordering.API/Apis/OrdersApi.cs` |
| Product create, update and delete need no sign-in | `Catalog.API/Apis/CatalogApi.cs` |
| Card number and security code are stored in plain text, put into tokens and sometimes logged | `Identity.API`, `OrdersApi.cs` |
| Client secrets are the literal `secret`; token audience and HTTPS checks are off | `Config.cs`, client apps, `ServiceDefaults` |
| Test users with a known password are seeded everywhere | `UsersSeed.cs` |

## Known weaknesses

- A failed event handler still acknowledges the message, so the event is lost.
- A failed order can report success, and the basket is then emptied.
- Payment is simulated, and happens after the customer has left. Real checkout needs the order flow changed.

## Azure, kept cheap

The network, security and costs are in [deployment.md](deployment.md).

| Need | Choice for dev | Cost note |
|---|---|---|
| Services | Container Apps | Order processor and event consumers must stay running |
| Database | PostgreSQL Flexible Server, smallest burstable | Stop it when idle; Azure restarts it after 7 days |
| Cache and events | Redis and RabbitMQ as containers | No code change; data can be lost, which is fine in dev |
| Images of services | Container Registry, Basic | Small fixed fee |
| Secrets | Key Vault with managed identities | |
| Logs | Application Insights with a daily cap | |

The biggest saving is deleting the whole environment when you are not using it and rebuilding it from code. Set a budget alert first. Check prices in the Azure calculator.

## Infrastructure as code

- `infra/main.bicep`, `infra/modules/`, `infra/env/dev.bicepparam`, using Azure Verified Modules.
- A prod environment is then another parameter file, plus hardening.
- GitHub Actions signs in to Azure with OIDC, so no credentials are stored.
- Aspire stays for running locally.

## Payments

Stripe's hosted checkout page, in test mode. Card details never reach our code. A webhook confirms payment.
