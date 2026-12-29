# Deployment, network and cost

Design for the dev environment in **Australia East**.

## Diagram

```mermaid
flowchart TB
    you([You and visitors])
    stripe([Stripe webhooks])
    gh([GitHub Actions])

    fd["Front Door Standard + WAF<br/>single entry point, HTTPS only, IP allow list"]

    you -->|HTTPS| fd
    stripe -->|HTTPS, webhook path only| fd

    subgraph rg["Resource group: rg-shop-dev-aue"]
        subgraph vnet["VNet 10.20.0.0/22"]
            subgraph snetaca["snet-apps 10.20.0.0/24 (NSG: inbound from Front Door only)"]
                subgraph aca["Container Apps environment"]
                    web["Storefront<br/>external ingress"]
                    idp["Identity<br/>external ingress"]
                    apis["Catalog, Basket, Ordering<br/>internal ingress"]
                    workers["Order and payment processors<br/>no ingress"]
                    data["Redis, RabbitMQ<br/>internal TCP"]
                end
            end
            subgraph snetpg["snet-db 10.20.1.0/28 (delegated)"]
                pg[("PostgreSQL Flexible Server<br/>no public access")]
            end
            subgraph snetpe["snet-endpoints 10.20.2.0/27"]
                pekv["Private endpoint"]
            end
        end
    end

    subgraph keep["Resource group: rg-shop-keep-aue (not deleted)"]
        kv["Key Vault<br/>public access off"]
        acr["Container Registry Basic<br/>managed identity pull"]
        logs["Log Analytics and Application Insights"]
    end

    fd --> web
    fd --> idp
    web --> apis
    web --> idp
    apis --> data
    workers --> data
    apis --> pg
    idp --> pg
    workers --> pg
    aca --> pekv --> kv
    acr -->|images| aca
    aca -->|telemetry| logs
    gh -->|OIDC: deploy Bicep, push images| rg
```

Private DNS zones resolve PostgreSQL and Key Vault inside the VNet. The order processor reads the database; the payment processor only uses events.

## Deleting between sessions

| Resource group | Holds | Between sessions |
|---|---|---|
| `rg-shop-dev-aue` | Network, Front Door, Container Apps, PostgreSQL, private endpoint | Deleted |
| `rg-shop-keep-aue` | Registry, Key Vault (including the signing key and secrets), logs, budget | Kept |

- Database contents are lost on each delete, so the services must seed sample data on start.
- A manual GitHub Actions workflow creates the environment, and another deletes it.
- Your IP address is passed to Bicep as a deployment value, not committed. Redeploy the firewall rule if your address changes.

## How it is secured

| Layer | Control |
|---|---|
| Entry | Only Front Door is meant to be reached. The NSG allows the `AzureFrontDoor.Backend` service tag, and the apps check the `X-Azure-FDID` header so another Front Door cannot be used |
| Who can see the site | WAF rule allowing only your IP address, with an exception for the Stripe webhook path, which is verified by signature |
| Data | PostgreSQL has no public address; Key Vault only through its private endpoint |
| Identities | Managed identities for registry, Key Vault and database; no stored Azure credentials in GitHub |

To solve when building: the storefront and APIs also call Identity from the server side. With its public address those calls go through Front Door, so they need an internal address or an allow rule for the environment's outbound IP.

Limits of this choice: Front Door Standard has custom WAF rules but no Microsoft-managed rule sets, and Container Registry Basic cannot use a private endpoint.

## Cost estimate, AUD per month, excluding GST

Unit prices are from the Azure retail price API for Australia East, December 2026. Usage is assumed.

| Item | Always on | About 60 hours a month, deleted in between |
|---|---|---|
| Container Apps: 9 apps at 0.25 vCPU, 0.5 GiB | 105 (idle) to 360 (all busy) | about 20 |
| Front Door Standard | 53 plus traffic | about 5 |
| PostgreSQL B1ms with 32 GB | 35 | about 3 |
| Container Registry Basic | 8 | 8 |
| Private endpoint and DNS zones | 13 | about 2 |
| Load balancer and public IPs for a VNet environment (to confirm) | up to 40 | about 4 |
| Logs (first 5 GB free, then about 5 per GB) | 0 | 0 |
| **Total** | **about 210 to 510** | **about 40 to 50** |

- Container Apps figures deduct the monthly free grant (180,000 vCPU-seconds and 360,000 GiB-seconds).
- The 60-hour column assumes the environment is deleted between sessions; the registry stays.
- **Front Door Premium** adds managed WAF rules and private connections to the apps. Its base fee is 497 a month, and the private endpoint on the Container Apps environment adds about 110. Not recommended for learning.
- Deleting Front Door means its `azurefd.net` address can change on rebuild, and it takes some minutes to start serving.

## To confirm

- Whether deployment can write secrets to a Key Vault with public access off.

- "My networking": is there an existing network, VPN or DNS that this must connect to? If so, its address ranges must not overlap `10.20.0.0/22`.
- Do you have a domain name to use?
