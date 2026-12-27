# Architecture (proposed)

## 1. Starting point

The repo is eShop: .NET 10 and Aspire, with Catalog, Basket, Ordering, Identity, Webhooks services, order and payment processors, a Blazor storefront, and MAUI apps.

Reusable: service boundaries, the `IEventBus` abstraction, the ordering domain model, Aspire local development, tests.

Missing: tenancy, any admin UI, real payments, delivery, `infra/` code, production data services.

Must fix before real use (found by reading the code, not by running it):

| Severity | Issue | Where |
|---|---|---|
| Critical | The token signing **private key is committed** and shipped with the app. Anyone with it can forge any user. Treat it as public | `Identity.API/tempkey.jwk`, `Program.cs` |
| Critical | Any signed-in user can read, cancel or ship any order by ID; `UserId` and prices come from the request body | `Ordering.API/Apis/OrdersApi.cs` |
| Critical | Catalog create, update and delete need no sign-in, and the public mobile gateway forwards to them | `Catalog.API/Apis/CatalogApi.cs`, `eShop.AppHost/Extensions.cs` |
| Critical | Card number and security code are stored in plain text by Identity and put into tokens. Ordering passes them through, and logs them if the request ID is empty | `Identity.API` (`ApplicationUser.cs`, `ProfileService.cs`), `OrdersApi.cs` |
| High | OAuth client secrets are the literal `secret`, including inside the client apps | `Config.cs`, `WebApp`, `ClientApp` |
| High | Token audience and HTTPS checks are off; test users are seeded in every environment | `ServiceDefaults`, `UsersSeed.cs` |
| High | A failed event handler still acknowledges the message, so the event is lost. Consumers do not deduplicate | `EventBusRabbitMQ`, integration event handlers |
| High | A failed order can report success, and the storefront then empties the basket | `IdentifiedCommandHandler.cs`, `OrdersApi.cs`, `BasketState.cs` |
| Medium | Stock is checked but not reserved, so busy days can oversell | Catalog, Ordering |
| Medium | Webhooks can be pointed at any URL, including internal ones | `Webhooks.API` |
| Before launch | Payment is simulated; Postgres, Redis and RabbitMQ are containers | `PaymentProcessor`, `eShop.AppHost` |

### Licences

- **Duende IdentityServer 7.3.2** is under Duende's commercial licence. Check whether its free community edition covers this business.
- **MediatR 13.1.0** is dual licensed: RPL-1.5 (reciprocal) or commercial. The "Before license change" comment in `Directory.Packages.props` is wrong for this version. Version 12.5.0 is Apache-2.0. Options: downgrade, replace with plain handlers, or license it.

## 2. Multi-tenancy

| Model | Cost per tenant | Isolation | Adding a tenant |
|---|---|---|---|
| **A. Shared apps, shared databases, `TenantId` column (recommended)** | Very low | Enforced in code and database | A data row |
| B. Shared apps, database per tenant | Medium | Strong | Provision and migrate a database |
| C. Deployment per tenant | High | Strongest | Run infrastructure code |

Recommendation: A, designed so one large tenant could later move to B.

- **Resolve** the tenant from the host name (`rosie.ourdomain.com` or a custom domain).
- **Carry** it in the access token, in service calls, and in every integration event.
- **Enforce** it twice: EF Core global query filters and PostgreSQL row-level security.
- **Separate** cache keys, image storage paths and logs by tenant.
- **Test** that tenant A cannot read or change tenant B's data, in every service.
- A new **Tenant service** owns tenants, domains, branding, feature flags and provider settings.

Places where filtering alone fails, to settle in the tenancy design:

- Catalog and Identity use pooled database contexts, so the tenant must be set per request, not in the constructor.
- Row-level security needs the tenant set per connection, and an app database role that does not own the tables.
- Event handlers have no web request: every event must carry the tenant.
- The order processor queries all orders with raw SQL and needs a deliberate cross-tenant role.
- Unique indexes (user names, buyers, request IDs) must include the tenant.
- Webhook subscribers are selected by event type only, so they would receive every shop's events.
- One shared sign-in host shares its session across shops unless the tenant is checked.
- Sign-in clients and redirect addresses are fixed in code, so a new shop would need a deployment.

## 3. Identity and roles

Roles: platform admin, shop owner, shop staff, customer.

| Option | For | Against |
|---|---|---|
| Keep Duende + ASP.NET Identity | Already wired in | Licence; we run it |
| OpenIddict + ASP.NET Identity | Open source, full control of per-shop accounts | Migration work; we run it |
| Entra External ID | Managed; core offering free to 50,000 monthly users | One directory across shops, so per-shop customer accounts are awkward |

Open decision. It depends on whether a customer's account at one shop must be separate from their account at another.

## 4. Payments

- One `IPaymentProvider` interface; the tenant's settings pick Stripe or Braintree.
- Card details go straight from the browser to the provider (Stripe Payment Element, Braintree hosted fields). We keep only provider tokens.
- Recommended: each shop brings its own merchant account, with keys in Key Vault. The alternative, a platform account that pays shops out (Stripe Connect), lets us take a fee but adds onboarding and legal duties.
- Verified webhooks, idempotency keys and refunds.
- Capture at checkout and refund if needed. Card authorisations expire after days, and flowers are often ordered weeks ahead.
- The order flow must change: today payment happens after the customer has left, creating an order returns no ID, and there is no refunded or delivery state, currency, tax or delivery fee.

## 5. Delivery

- One `IDeliveryProvider` interface, chosen per tenant.
- Build first: shop's own delivery zones and fees, delivery date and time slot, order cut-off time, pickup.
- Add courier APIs after that, once the country is known.
- Flower specifics: buyer differs from recipient, card message, delivery instructions, seasonal peaks.

## 6. Admin

- One Blazor admin web app. Platform pages and shop pages are separated by role.
- **Platform:** create, suspend and configure tenants; usage and cost per tenant.
- **Shop:** products, images, stock, orders, delivery settings, branding, staff.
- **App:** make the web admin responsive and installable first. Add a MAUI Blazor Hybrid app sharing the same components when push notifications or the camera are needed.

**Cost management.** Shared infrastructure has no true per-tenant Azure bill. Record usage per tenant (orders, storage, requests) and allocate the Azure cost by that. Charging shops a subscription is a separate, later feature.

## 7. Azure

| Need | Service | Cost lever |
|---|---|---|
| Services | Container Apps | Scale to zero in dev |
| Data | PostgreSQL Flexible Server | Burstable size; stop dev when idle |
| Events | Service Bus (needs a new `IEventBus` implementation; keep RabbitMQ locally) | Basic has no topics, so Standard |
| Cache | Azure Managed Redis | Smallest size; container in dev |
| Images | Blob Storage | |
| Secrets | Key Vault + managed identities | |
| Edge | Front Door with firewall for prod | A fixed monthly cost; skip in dev |
| Telemetry | Application Insights | Sampling and daily cap |

To settle before writing Bicep, because they are costly to change: the private network layout, and the Front Door tier (Premium costs much more and is likely needed for private origins).

Running more than one copy also needs: health endpoints outside Development, shared Data Protection keys and sticky sessions for the Blazor storefront, per-copy notification queues, and at least one order processor always running.

Security: managed identities instead of passwords, private networking for data in prod, separate resource groups (ideally subscriptions) for dev and prod, backups with a tested restore, budget alerts. Check each price in the Azure calculator before committing.

## 8. Infrastructure as code and delivery

- **Bicep** recommended: Azure only, no state file to protect. Choose Terraform if you want other clouds or already know it.
- `infra/modules/`, `infra/main.bicep`, `infra/env/dev.bicepparam`, `infra/env/prod.bicepparam`, using Azure Verified Modules.
- GitHub Actions signs in with OIDC (no stored credentials). Merge deploys to dev; prod needs an approval and runs `what-if` first.
- Database migrations run as a deployment step, not at service start-up.
- Aspire stays for local development. `ci.yml` is Microsoft's internal pipeline and should be removed.

## 9. Also needed before launch

Tax/VAT, privacy (export, deletion, retention, including recipients' data), an audit log of admin actions, tenant suspension and removal, per-tenant rate limits, password reset and staff invites (none exist today), and dependency and secret scanning.
