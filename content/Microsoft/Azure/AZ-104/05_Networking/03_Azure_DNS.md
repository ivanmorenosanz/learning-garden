---
tags: [azure, az-104, networking, dns, private-dns]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 29.01–29.03, 29.07–29.08
  - https://learn.microsoft.com/en-us/azure/dns/dns-overview
  - https://learn.microsoft.com/en-us/azure/dns/private-dns-overview
  - https://learn.microsoft.com/en-us/azure/dns/dns-zones-records
---

# 03 — Azure DNS and Private DNS

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** Azure DNS hosts public and private zones on Azure's global anycast network, so names resolve fast and can point at Azure resources with **alias records** that follow IP changes.

## 1. DNS record types you must know

| Type | Maps | Example |
|---|---|---|
| **A** | Name → IPv4 | `www` → `20.1.2.3` |
| **AAAA** | Name → IPv6 | `www` → `2001:db8::1` |
| **CNAME** | Name → another name | `shop` → `app.azurewebsites.net` |
| **MX** | Mail server | `@` → `mail.contoso.com` (priority 10) |
| **TXT** | Arbitrary text / verification | `asuid.www` → verification ID |
| **NS** | Delegation | `contoso.com` → Azure name servers |
| **SOA** | Zone authority | Created automatically |
| **SRV** | Service location | `_sip._tls` |
| **CAA** | Certificate authority authorisation | `@` → `letsencrypt.org` |
| **PTR** | Reverse lookup | `3.2.1.20.in-addr.arpa` |

## 2. Public DNS zones

- Hosted by Azure DNS on **anycast** name servers (port 53).
- Azure assigns **4 name servers** per zone (e.g. `ns1-02.azure-dns.com`).
- You can host **one zone per domain** and delegate subdomains.
- Zones are **global** resources (not regional), though you choose a resource group.

### Delegation

To make Azure DNS authoritative for `contoso.com`:

1. Create the zone in Azure DNS.
2. Copy the four Azure name servers.
3. At your **registrar**, replace the NS records with the Azure name servers.
4. Verify with `nslookup -type=NS contoso.com` or `dig NS contoso.com`.

> [!warning] Delegation happens at the registrar
> Creating the zone in Azure does nothing until the parent zone/registrar points NS records at Azure. This is the most common "Azure DNS isn't working" cause.

### Alias records

Alias records are an Azure DNS extension:

- Point an **A/AAAA/CNAME** at an Azure resource (public IP, Traffic Manager, CDN, Front Door, App Service).
- The record **follows the resource's IP** if it changes.
- Can be used at the **zone apex** (`contoso.com`), where a normal CNAME is not allowed.
- Can point to another record set in the same zone.

```bash
az network dns zone create --resource-group rg-shop-prod --name contoso.com

az network dns record-set a add-record \
  --resource-group rg-shop-prod \
  --zone-name contoso.com \
  --record-set-name www \
  --ipv4-address 20.1.2.3

# Alias to a public IP resource
az network dns record-set a create \
  --resource-group rg-shop-prod \
  --zone-name contoso.com \
  --name app \
  --target-resource <public-ip-id>
```

## 3. Private DNS zones

Private zones resolve names **only inside linked VNets** — no internet exposure.

- Zone name is arbitrary (e.g. `internal.contoso.com`) or a **privatelink** zone for private endpoints.
- Link each VNet that needs resolution.
- **Autoregistration** creates A records for VMs in a linked VNet. Multiple VNets can register into one zone, but **each VNet can auto-register into only one private zone**. Other links to that VNet must be resolution-only.
- Resolution requires a VNet link (registration or resolution). **Azure-provided DNS** checks linked private zones; a **custom DNS server replaces that path** and must forward queries to Azure DNS or a Private DNS Resolver.
- Registration is driven by Azure networking, not the guest OS DNS suffix. It creates records only for the VM's primary NIC and private IP; public IPs, extra NICs, non-VM resources and PTR records are not auto-registered.

```bash
az network private-dns zone create \
  --resource-group rg-shop-prod \
  --name internal.contoso.com

az network private-dns link vnet create \
  --resource-group rg-shop-prod \
  --zone-name internal.contoso.com \
  --name link-prod \
  --virtual-network vnet-shop-prod \
  --registration-enabled true

az network private-dns record-set a add-record \
  --resource-group rg-shop-prod \
  --zone-name internal.contoso.com \
  --record-set-name api \
  --ipv4-address 10.10.2.10
```

### Private endpoint DNS

Private endpoints use a **privatelink** zone:

| Service | Zone |
|---|---|
| Blob | `privatelink.blob.core.windows.net` |
| File | `privatelink.file.core.windows.net` |
| SQL | `privatelink.database.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| App Service | `privatelink.azurewebsites.net` |
| ACR | `privatelink.azurecr.io` |

The endpoint creates a CNAME from the public name to `<name>.privatelink...`, and an A record in the private zone points to the private IP. Link the zone to every VNet that must resolve it.

> [!tip] Expert corner — registration versus resolution
> A **registration link** writes VM A records; a **resolution link** only lets clients query the zone. The restriction is **one registration zone per VNet**, not one registration VNet per zone. This is the direction exam candidates most often reverse (dump Q365).
>
> If a NIC or VNet specifies a custom DNS server, Azure private-zone resolution is bypassed unless that server forwards the query. Dump Q430 tests exactly this: an authoritative custom DNS server can answer one name and return NXDOMAIN for another rather than falling through to the private zone.

> [!tip] Expert corner — split-horizon DNS
> The same name can resolve publicly to a public IP and privately to a private IP, depending on where the query comes from. This is normal: the public zone has the public record; the private zone overrides inside linked VNets. Keep both in sync when IPs change.

## 4. Hybrid DNS

On-premises clients need to resolve Azure private zones, and Azure VMs need to resolve on-prem names.

Options:

| Option | How |
|---|---|
| **Conditional forwarders** | On-prem DNS forwards `internal.contoso.com` to Azure DNS (168.63.129.16) over VPN/ExpressRoute |
| **Private DNS Resolver** | Inbound endpoint (on-prem → Azure) and outbound endpoint (Azure → on-prem) |
| **DNS forwarding ruleset** | Rules for domain → target DNS servers, linked to VNets |
| **Custom DNS servers** | Set VNet DNS to your own DNS servers (e.g. domain controllers) |

```mermaid
flowchart LR
  ONP["On-prem DNS"] -->|conditional forwarder| IN["Resolver inbound endpoint<br/>10.10.0.4"]
  IN --> PZ["Private DNS zone"]
  AZ["Azure VM"] --> OUT["Resolver outbound endpoint"]
  OUT -->|forward| ONP
```

## 5. Azure-provided DNS

Every VNet gets Azure's DNS at **168.63.129.16**:

- Resolves Azure internal names and public names.
- Does **not** resolve your private zones unless they are linked to the VNet.
- Is not a substitute for Active Directory DNS (domain controllers need custom DNS pointing at each other).

You can override per VNet or per NIC with **custom DNS servers**. Changes require a reboot/redeploy of VMs to take effect.

## 6. DNS for App Service and other PaaS

| Target | Record |
|---|---|
| Subdomain (`www.contoso.com`) | CNAME → `app.azurewebsites.net` + TXT `asuid.www` |
| Apex (`contoso.com`) | A → app inbound IP + TXT `asuid` |
| Verification | TXT record with the domain verification ID |
| TLS | App Service managed cert or bring-your-own |

For Azure Front Door, Traffic Manager and CDN, use alias records where supported.

## Exam traps

| Trap | Reality |
|---|---|
| "Creating a zone makes Azure authoritative." | You must delegate NS at the registrar. |
| "CNAME can be used at the apex." | Not with standard DNS; use an **alias** A/AAAA record. |
| "Alias is a standard DNS record type." | It is an Azure DNS feature layered on A/AAAA/CNAME. |
| "Private zones resolve from the internet." | Only from linked VNets. |
| "Autoregistration can be enabled on many VNet links." | A zone can have many registration VNets, but **one VNet can register into only one private zone**. |
| "Azure-provided DNS resolves private zones automatically." | Only if the zone is linked to the VNet and the VNet/NIC still uses Azure-provided DNS. |
| "Custom DNS still falls back to linked private zones." | It does not. The custom resolver must forward the zone to Azure DNS/Private DNS Resolver. |
| "Changing VNet DNS takes effect immediately." | VMs may need a restart/redeploy. |
| "Private endpoint DNS works without a private zone." | You need the privatelink zone + VNet link (or custom DNS). |

## Exercises

### Exercise 1 — Delegate a domain
You created `contoso.com` in Azure DNS but `www.contoso.com` still resolves to the old host. What is wrong?

> [!success]- Solution
> The registrar's NS records still point to the old DNS provider. Copy the four Azure name servers from the zone and replace the NS records at the registrar; wait for TTL/propagation. Verify with `dig NS contoso.com` and `dig www.contoso.com`. Also check that the A/CNAME record exists in the Azure zone.

### Exercise 2 — Private endpoint
A VM must reach `stshopprod001.blob.core.windows.net` over a private endpoint. What DNS configuration is required?

> [!success]- Solution
> Create/link the **`privatelink.blob.core.windows.net`** private zone to the VM's VNet, and let the private endpoint create the A record (`stshopprod001` → private IP). The public name resolves via CNAME to the privatelink name, which resolves privately. If the VM uses custom DNS, forward the privatelink zone to Azure DNS (168.63.129.16) or use a Private DNS Resolver inbound endpoint.

### Exercise 3 — Split horizon
Internal users must reach `app.contoso.com` at `10.10.2.10`, external users at `20.1.2.3`. How?

> [!success]- Solution
> Host the public zone `contoso.com` with an A record `app` → `20.1.2.3`. Create a private zone `contoso.com` (same name) linked to the internal VNet with `app` → `10.10.2.10`. Inside the VNet, the private zone takes precedence; outside, the public zone answers. Keep both records updated.

### Exercise 4 — Hybrid resolution
On-prem servers must resolve `internal.contoso.com` hosted in Azure Private DNS. What do you deploy?

> [!success]- Solution
> Either configure on-prem DNS **conditional forwarders** for `internal.contoso.com` to `168.63.129.16` over VPN/ExpressRoute, or deploy **Azure Private DNS Resolver** with an **inbound endpoint** in the VNet and forward to that IP. For the reverse direction (Azure → on-prem), add an **outbound endpoint** + forwarding ruleset. Ensure routing and firewall rules allow UDP/TCP 53.

## References

- [Azure DNS overview](https://learn.microsoft.com/en-us/azure/dns/dns-overview)
- [DNS zones and records](https://learn.microsoft.com/en-us/azure/dns/dns-zones-records)
- [Delegate a domain](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)
- [Alias records](https://learn.microsoft.com/en-us/azure/dns/dns-alias)
- [Private DNS overview](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview)
- [Private DNS autoregistration](https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration)
- [Private DNS Resolver](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview)
- [Private endpoint DNS](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
