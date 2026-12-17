---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "DNS zones and records"
questions: 16
entries: 16
qnums: [195, 203, 245, 258, 296, 301, 310, 324, 331, 335, 365, 430, 431, 434, 507, 582]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# DNS zones and records

**16 questions** · Dump Q195–Q582 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q507

---

## Q195 - dns-zone-azure-cli

Your company has an Azure subscription named Subscription1.

The company also has two on-premises servers named Server1 and Server2 that run Windows Server 2016.

Server1 is configured as a DNS server that has a primary DNS zone named adatum.com. Adatum.com contains **1,000 DNS records**.

You manage Server1 and Subscription1 from Server2. Server2 has the following tools installed:
- The DNS Manager console
- Azure PowerShell
- Azure CLI 2.0

You need to move the adatum.com zone to an **Azure DNS zone** in Subscription1. The solution must **minimize administrative effort**.

What should you use?

- **A.** Azure CLI
- **B.** Azure PowerShell
- **C.** the Azure portal
- **D.** the DNS Manager console

**A.** Azure CLI
**Why:** Azure DNS supports **zone-file import/export via the Azure CLI**: export the adatum.com zone from the Windows DNS server to a zone file, then run `az network dns zone import -g <rg> -n adatum.com -f <zonefile>` — one command creates the zone and all 1,000 record sets. This is the key differentiator: **zone-file import/export cmdlets are not available in Azure PowerShell**, the portal requires hundreds of manual record entries (no bulk zone-file flow at the time this item was written), and the DNS Manager console cannot create anything in Azure.

- **B.** Azure PowerShell can create individual record sets, but it has **no zone-file import/export cmdlets** — recreating 1,000 records would require custom scripting far beyond a native command.
- **C.** The Azure portal can only create records manually (no bulk zone import in the exam timeframe); 1,000 records by hand is maximal administrative effort.
- **D.** The DNS Manager console manages Windows DNS only — it has no awareness of Azure DNS.

- [Import and export a domain zone file (Azure DNS, CLI)](https://learn.microsoft.com/en-us/azure/dns/dns-import-export)
- [az network dns zone — import/export commands](https://learn.microsoft.com/en-us/cli/azure/network/dns/zone)

---

## Q203 - aad-custom-domain-mx-record

You have an Azure Active Directory (Azure AD) tenant named contosocloud.onmicrosoft.com.

Your company has a public DNS zone for contoso.com.

You add contoso.com as a custom domain name to Azure AD.

You need to ensure that Azure can verify the domain name.

Which type of DNS record should you create?

- **A.** MX
- **B.** NSEC
- **C.** PTR
- **D.** RRSIG

**A.** MX

**Why:** When you add a custom domain to Azure AD (Microsoft Entra ID), Azure asks you to create a **TXT or MX record** at your DNS provider (registrar) to prove ownership. When Azure finds the record, the domain is verified. Among the given options, only MX is a verification record type Azure accepts. (If the tenant already uses the domain name for Office 365/Microsoft 365, a TXT record is typically used instead.)

- **B.** NSEC — a DNSSEC record used for authenticated denial of existence; not used for domain verification.
- **C.** PTR — a reverse-DNS record mapping IP addresses to names; not used for domain verification.
- **D.** RRSIG — a DNSSEC signature record; not used for domain verification.

- https://learn.microsoft.com/en-us/entra/identity/enterprise-users/add-custom-domain
- https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/add-custom-domain

---

## Q245 - dns-service-vnet-peering

You have the Azure virtual machines shown in the following table.

| Name | IP address | Connected to |
| --- | --- | --- |
| VM1 | 10.1.0.4 | VNET1/Subnet1 |
| VM2 | 10.1.1.4 | VNET1/Subnet2 |
| VM3 | 172.16.0.4 | VNET2/SubnetA |
| VM4 | 10.2.0.8 | VNET3/SubnetB |

![[140_19199842-a5c1-4984-99dd-fe6b98af8fbf.png]]

A DNS service is installed on VM1.
You configure the DNS servers settings for each virtual network as shown in the following exhibit (custom DNS server 10.1.0.4 on each VNet).

![[141_7497a2d6-c079-4eef-913b-af6f553820d4.png]]

You need to ensure that all the virtual machines can resolve DNS names by using the DNS service on VM1.
What should you do?

- **A.** Configure a conditional forwarder on VM1
- **B.** Add service endpoints on VNET1
- **C.** Add service endpoints on VNET2 and VNET3
- **D.** Configure peering between VNET1, VNET2, and VNET3

**D. Configure peering between VNET1, VNET2, and VNET3**
**Why:** The DNS server setting on each VNet already points every VM to 10.1.0.4 (VM1). The remaining problem is pure **IP connectivity**: VM3 (VNET2, 172.16.0.4) and VM4 (VNET3, 10.2.0.8) cannot reach 10.1.0.4 in VNET1 because the VNets are isolated. **VNet peering** between VNET1, VNET2, and VNET3 provides the routing needed for the DNS queries to reach VM1. After changing DNS settings, VMs may need a restart/lease renewal, but connectivity is the prerequisite.

- **A.** Conditional forwarders on VM1 control which upstream DNS servers VM1 forwards *its own* unresolved queries to; they do nothing to make VM3/VM4 able to reach VM1.
- **B.** Service endpoints extend connectivity from a VNet to **Azure PaaS services** (e.g., Storage, SQL) over the Azure backbone — they do not provide VM-to-VM connectivity between VNets.
- **C.** Same as B — service endpoints are for PaaS, not for reaching a DNS server running on a VM in another VNet.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

---

## Q258 - private-dns-autoregistration

You have Azure virtual machines that run Windows Server 2019 and are configured as shown in the following table.

| Name | Private IP address | Public IP address | Virtual network name | DNS suffix configured in Windows Server |
| --- | --- | --- | --- | --- |
| VM1 | 10.1.0.4 | 52.188.85.63 | VNET1 | Adatum.com |
| VM2 | 10.1.0.5 | 13.92.168.13 | VNET1 | Contoso.com |

![[160_d7b3ba51-e243-47ee-98b8-8191520cf100.png]]

You create a private Azure DNS zone named adatum.com. You configure the adatum.com zone to allow auto registration from VNET1.
Which A records will be added to the adatum.com zone for each virtual machine? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[161_940ab67b-8edd-4f35-a48a-dd8d93fa86fc.png]]

**A records for VM1:**

| Option | Correct |
| --- | --- |
| None | ❌ |
| **Private IP address only** | ✅ |
| Public IP address only | ❌ |
| Private IP address and public IP address | ❌ |

**A records for VM2:**

| Option | Correct |
| --- | --- |
| None | ❌ |
| **Private IP address only** | ✅ |
| Public IP address only | ❌ |
| Private IP address and public IP address | ❌ |

**VM1: Private IP address only. VM2: Private IP address only.**
**Why:** When a VNet is linked to a private DNS zone with **auto-registration** enabled, Azure automatically creates an **A record per VM pointing to its private IP address** — the record name is the VM's hostname in the zone (e.g., `vm1.adatum.com`). Public IPs are never auto-registered. The guest-configured DNS suffix is irrelevant: per the Azure Private DNS FAQ, **the Azure DHCP service ignores the VM's DNS suffix when registering**, so even VM2 (Windows suffix Contoso.com) is registered in the linked adatum.com zone with its private IP 10.1.0.5.

- **"None":** both VMs sit in VNET1, which is the (auto-)registration virtual network, so both are registered — records exist.
- **"Public IP address only" / "Private IP address and public IP address":** auto-registration only creates records for the **private** IPs; public IPs are not registered in private zones.
- **The VM2 suffix mismatch trap:** the FAQ explicitly states the DHCP service ignores the VM's primary DNS suffix — VM2 registers in adatum.com regardless of its Contoso.com suffix.

- https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration
- https://learn.microsoft.com/en-us/azure/dns/dns-faq-private
- https://learn.microsoft.com/en-us/azure/dns/private-dns-overview

---

## Q296 - private-zone-autoregistration

You have an Azure subscription. The subscription contains virtual machines that run Windows Server 2016 and are configured as shown in the following table.

![[204_f182c188-7d97-46b9-b820-695f97ab8b09.png]]

| Name | Virtual network | DNS suffix configured in Windows Server |
|---|---|---|
| VM1 | VNET2 | Contoso.com |
| VM2 | VNET2 | None |
| VM3 | VNET2 | Adatum.com |

You create a **public** Azure DNS zone named adatum.com and a **private** Azure DNS zone named contoso.com.
You create a virtual network link for contoso.com as shown in the following exhibit.

![[205_f62bb8ed-3162-4bab-9fa9-8242cbb76a89.png]]

(Link `link1`: zone **contoso.com**, linked to virtual network **VNET2**, state Completed, and **Enable auto registration** ✔)

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

- **Statement 1: Yes.** The contoso.com private zone is linked to VNET2 with **auto-registration enabled**. Auto-registration automatically creates/updates/deletes **A records (hostname → private IP)** in the linked private zone for every VM in that VNet — including VM1, regardless of the Windows DNS suffix configured inside the guest OS (the suffix is a red herring; Azure DNS registers the VM's hostname against the linked zone).
- **Statement 2: Yes.** VM2 is in VNET2 as well, so its A record is auto-created in contoso.com when it starts — no Windows DNS suffix is required.
- **Statement 3: No.** adatum.com is a **public** zone: public Azure DNS zones have no virtual network links and no auto-registration capability. Nothing registers VM3 into adatum.com (VM3's actual registration happens in contoso.com via the VNET2 link).

- https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration
- https://learn.microsoft.com/en-us/azure/dns/private-dns-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

---

## Q301 - dns-zones-link-register

You have an Azure virtual machine that runs Windows Server 2019 and has the following configurations:
- Name: VM1
- Location: West US
- Connected to: VNET1
- Private IP address: 10.1.0.4
- Public IP addresses: 52.186.85.63
- DNS suffix in Windows Server: Adatum.com

You create the Azure DNS zones shown in the following table.

![[212_4d75b0f4-2b6e-4e27-b595-72db672fa21a.png]]

| Name | Type | Location |
|---|---|---|
| Adatum.pri | Private | West Europe |
| Contoso.pri | Private | Central US |
| Adatum.com | Public | West Europe |
| Contoso.com | Public | North Europe |

You need to identify which DNS zones you can link to VNET1 and the DNS zones to which VM1 can automatically register.
Which zones should you identify?

- **Box 1: The private zones only.** **Virtual network links exist only for private Azure DNS zones.** Both private zones — Adatum.pri (West Europe) and Contoso.pri (Central US) — can be linked to VNET1: a private zone can be linked to a VNet in any Azure region (the zone's "Location" is metadata; private zones are global). Public zones (adatum.com, contoso.com) can never be linked to a VNet.
- **Box 2: The private zones only.** **Auto-registration is a private-zone capability** enabled on the virtual network link: with auto-registration, Azure DNS creates an A record (VM hostname → private IP, e.g., vm1 → 10.1.0.4) in the linked private zone for each VM in the VNet. VM1's Windows DNS suffix (Adatum.com) is a distractor — registration is driven by the linked zone, and public zones don't support auto-registration at all.

- **Adatum.com only** — adatum.com is public; it can't be VNet-linked nor auto-register.
- **Adatum.pri and adatum.com only** — wrongly excludes Contoso.pri (linkable, any region) and wrongly includes a public zone.
- **The public zones only** — public zones support neither VNet links nor auto-registration.

- https://learn.microsoft.com/en-us/azure/dns/private-dns-overview
- https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration
- https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links

---

## Q310 - private-dns-registration-vnet

You have an Azure subscription that contains the resources in the following table:

![[223_241dd44d-8ae6-44d2-881d-9cecd31010eb.png]]

| Name | Type |
|---|---|
| VMRG | Resource group |
| VNet1 | Virtual network |
| VNet2 | Virtual network |
| VM5 | Virtual machine connected to VNet1 |
| VM6 | Virtual machine connected to VNet2 |

In Azure, you create a private DNS zone named adatum.com. You set the **registration virtual network to VNet2**. The adatum.com zone is configured as shown in the following exhibit:

![[224_bead9fdd-089f-4184-bd27-9f215fd330ca.png]]

(Zone records: SOA `@`; A `vm1` → 10.1.0.4; A `vm9` → 10.1.0.12; name servers are Azure-provided.)

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

- **Statement 1: No.** Azure DNS auto-registration only creates A records for VMs in the **registration virtual network**, which is **VNet2**. VM5 is connected to **VNet1**, so its A record is not registered in adatum.com.
- **Statement 2: No.** DNS resolution against the zone works from VMs in **linked virtual networks** (registration VNets also act as resolution VNets). VNet1 is not linked to adatum.com at all (neither registration nor resolution), so VM5 cannot resolve VM9.adatum.com.
- **Statement 3: Yes.** VM6 is in VNet2 — the registration virtual network. By default a registration VNet also acts as a resolution VNet, and an **A record for VM9 (10.1.0.12)** exists in the zone — so VM6 resolves VM9.adatum.com.

- https://learn.microsoft.com/en-us/azure/dns/private-dns-overview
- https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration
- https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links

---

## Q324 - delegate-subdomain-ns-record

You have an Azure DNS zone named adatum.com.
You need to delegate a subdomain named research.adatum.com to a different DNS server in Azure.
What should you do?

- **A.** Create an NS record named research in the adatum.com zone.
- **B.** Create a PTR record named research in the adatum.com zone.
- **C.** Modify the SOA record of adatum.com.
- **D.** Create an A record named *.research in the adatum.com zone.

**A.** Create an NS record named research in the adatum.com zone.
**Why:** Subdomain delegation is performed with **NS records** in the parent zone. Creating an NS record named `research` in `adatum.com` tells resolvers that queries for `research.adatum.com` must be directed to the name servers of the delegated (child) zone hosted on the other DNS server — exactly how DNS delegation works. The child zone can then be hosted in Azure DNS (or elsewhere) with its own name servers.

- **B.** PTR records are for **reverse** (IP → name) lookups; they cannot delegate a zone.
- **C.** The SOA record of `adatum.com` describes the parent zone's own name server and serial; changing it delegates nothing.
- **D.** A wildcard A record (`*.research`) only maps names to IP addresses within the parent zone; it does not transfer authority for the subdomain to another DNS server.

- [Delegate an Azure DNS subdomain](https://learn.microsoft.com/en-us/azure/dns/delegate-subdomain)
- [Delegate a domain to Azure DNS](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)

---

## Q331 - custom-domain-user-suffix

You have an Azure Active Directory (Azure AD) tenant that has the contoso.onmicrosoft.com domain name.
You have a domain name of contoso.com registered at a third-party registrar.
You need to ensure that you can create Azure AD users that have names containing a suffix of @contoso.com.
Which three actions should you perform in sequence?
To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**Sequence: 1. Add a custom name → 2. Add a record to the public contoso.com DNS zone → 3. Verify the domain.**
**Why:** Custom domain names in Microsoft Entra ID (Azure AD) are added in three canonical steps: (1) **add the custom domain name** to the directory — Azure AD generates a unique DNS verification entry; (2) **add the DNS record** (TXT or MX) to the public DNS zone for `contoso.com` at your registrar/DNS host; (3) **verify** the domain in Azure AD, which reads the record and activates the domain. Only after verification can you create users with a `@contoso.com` UPN suffix. Adding a tenant, branding, or creating an Azure DNS zone does not verify ownership of an externally registered domain.

- [Add your custom domain name to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/fundamentals/add-custom-domain)
- [Delegate a domain to Azure DNS](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)

---

## Q335 - public-zone-name-servers

You have Azure virtual machines that run Windows Server 2019 and are configured as shown in the following table.
*(Exhibit — VM1 in VNET1 with Azure-provided DNS — not included in this export)*
You create a public Azure DNS zone named adatum.com and a private Azure DNS zone named contoso.com.
For contoso.com, you create a virtual network link named link1 as shown in the exhibit.
*(Exhibit — link1 links the private zone contoso.com to VNET1 with auto-registration enabled — not included in this export)*
You discover that VM1 can resolve names in contoso.com but cannot resolve names in adatum.com. VM1 can resolve other hosts on the Internet.
You need to ensure that VM1 can resolve host names in adatum.com.
What should you do?

- **A.** Update the DNS suffix on VM1 to be adatum.com
- **B.** Configure the name servers for adatum.com at the domain registrar
- **C.** Create an SRV record in the contoso.com zone
- **D.** Modify the Access control (IAM) settings for link1

**B.** Configure the name servers for adatum.com at the domain registrar
**Why:** VM1 uses Azure-provided name resolution (168.63.129.16). The **private** zone contoso.com is authoritative inside Azure because it is linked to VNET1 — hence VM1 resolves it. The **public** zone adatum.com is only authoritative when the domain's **name servers at the registrar point to the Azure DNS name servers**; otherwise the Azure resolver follows the public delegation to the registrar's servers (which don't hold the records), while "other hosts on the Internet" still resolve normally. Updating the NS records at the registrar makes Azure DNS authoritative for adatum.com, and VM1 will resolve it.

- **A.** A DNS *suffix* on the client only affects unqualified name queries (appending the suffix) — it doesn't change delegation for the zone and wouldn't fix resolution of FQDNs in adatum.com.
- **C.** SRV records advertise services (e.g., domain controllers) within a zone; creating one in contoso.com does nothing for adatum.com resolution.
- **D.** Access control (IAM) on a virtual network link controls management permissions (who can edit the link), not DNS resolution behavior.

- [Delegate a domain to Azure DNS (update name servers)](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)
- [Scopes for private Azure DNS zones (virtual network links)](https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone)
- [Name resolution for resources in Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances)

---

## Q365 - private-dns-links-autoregistration

You have an Azure subscription that contains the virtual networks shown in the following table.

![[487_06a17bd4-cbbc-432a-87b5-ad85141b6b62.png]]

The subscription contains the private DNS zones shown in the following table.

![[486_7e7783b1-01eb-48d9-b55e-3c8f62a6efef.png]]

You add virtual network links to the private DNS zones as shown in the following table.

![[485_8f2c6102-315a-4bdc-8c0e-59b97e3bd8b3.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[278_cbd345ba-0152-4169-8309-b782dc4117f9.png]]

**Yes, Yes, Yes.**

**Why:** Per Microsoft Learn: a private DNS zone can have multiple *registration* virtual networks, but every virtual network can only have **one registration zone**; a VNet can additionally have many *resolution* zones (links without auto-registration).
- **Statement 1 (Yes):** Enabling auto-registration on Link2 makes VNET2 the registration VNet for Zone2.com. VNET2 currently has no registration zone (Link2's auto-registration is No), so this is allowed.
- **Statement 2 (Yes):** Adding a link between VNET1 and Zone3.com without auto-registration creates a *resolution* link. A VNet can have multiple resolution zones, so VNET1 (already registered to Zone1.com via Link1) may also be linked to Zone3.com.
- **Statement 3 (Yes):** A new link from VNET2 to Zone1.com with auto-registration would make VNET2 the registration VNet for Zone1.com. VNET2 has no registration zone yet (each statement is evaluated against the original state), and Zone1.com can have multiple registration VNets — so this is allowed. Note the region/location values do not matter: private DNS zones are global resources.

- **Statement 1 = No:** would assume auto-registration can only be set when the link is first created — false; the link's `isAutoRegistrationEnabled` property can be updated afterwards (portal/PowerShell).
- **Statement 2 = No:** would assume a VNet linked to a zone with auto-registration cannot link to any other zone — false; the restriction applies only to *registration* zones (one per VNet), not resolution links.
- **Statement 3 = No:** would assume VNET2's existing Link2 blocks auto-registration, or that statement 1's change carries over. Evaluated independently, VNET2 has no registration zone, so auto-registration on the new Zone1.com link succeeds. (If Link2's auto-registration *had* been enabled first, Azure returns: "A virtual network can only be linked to 1 Private DNS zone(s) with auto-registration enabled.")

- https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links
- https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-dns-limits

---

## Q430 - private-dns-resolution-servers

You have an Azure subscription that contains the virtual networks shown in the following table.

| Name | Peered with | DNS server |
|---|---|---|
| VNET1 | VNET2 | Default (Azure-provided) |
| VNET2 | VNET1 | 10.10.0.4 |

![[508_4c319849-b9ab-4c26-9ca2-a6587db8ed08.png]]

You have the virtual machines shown in the following table.

| Name | IP address | Network interface | Connects to |
|---|---|---|---|
| Server1 | 10.10.0.4 | NIC1 | VNET1/Subnet1 |
| Server2 | 172.16.0.4 | NIC2 | VNET1/Subnet2 |
| Server3 | 192.168.0.4 | NIC3 | VNET2/Subnet3 |

![[507_3e9fa22b-e74e-41b5-9342-1ee178f6acbf.png]]

You have the virtual network interfaces shown in the following table.

| Name | DNS server |
|---|---|
| NIC1 | Inherit from virtual network |
| NIC2 | 10.10.0.4 |
| NIC3 | Inherit from virtual network |

![[506_9b5db82b-dfc1-4e56-a6f1-c0d26d089d05.png]]

Server1 is a DNS server that contains the resources shown in the following table.

| Name | Type | Value |
|---|---|---|
| contoso.com | Primary DNS zone | *Not applicable* |
| Host1.contoso.com | A record | 131.107.10.15 |

![[505_0d7d20d3-0e85-46b7-93dd-539043f1ad01.png]]

You have an Azure private DNS zone named contoso.com that has a virtual network link to VNET2 and the records shown in the following table.

| Name | Type | Value |
|---|---|---|
| Host1 | A record | 131.107.200.20 |
| Host2 | A record | 131.107.50.50 |

![[504_90b77b44-5449-47f6-9001-2c2243413824.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[296_735ea249-ea09-4b87-84b4-2ef43653608f.png]]

| Statements | Yes | No |
|---|---|---|
| Server2 resolves host2.contoso.com to 131.107.50.50. | ☐ | ☑ |
| Server2 resolves host1.contoso.com to 131.107.10.15. | ☑ | ☐ |
| Server3 resolves host2.contoso.com to 131.107.50.50. | ☐ | ☑ |

> Note: the dump's hot-area regions enumerate every cell of the answer area, so the correct cells above are derived from DNS-resolution analysis, not from the dump's marking.

**No; Yes; No**
**Why:**
- **Server2 → No.** Server2's NIC2 has an explicit DNS server **10.10.0.4 (Server1)**; a custom DNS setting overrides virtual-network defaults. Server1 hosts the *primary* zone **contoso.com** and is therefore **authoritative** for it — but it has **no host2 record**, so it answers NXDOMAIN. It never falls back to the Azure private DNS zone (which isn't linked to VNET1 anyway), so Server2 cannot resolve host2.contoso.com to 131.107.50.50.
- **Server2 → host1 — Yes.** Server1's primary zone contains `Host1.contoso.com = 131.107.10.15`, so Server2 (querying 10.10.0.4) resolves host1.contoso.com to **131.107.10.15** — not the private zone's 131.107.200.20.
- **Server3 → No.** NIC3 inherits VNET2's DNS setting, and VNET2 is configured with the custom DNS server **10.10.0.4 (Server1)**. Even though VNET2 is linked to the private contoso.com zone, a custom DNS setting overrides private-zone resolution — linked private zones are only resolved automatically by the Azure-provided DNS (168.63.129.16). Server3 therefore queries Server1, which has no host2 record → NXDOMAIN.

- **Statement 1 = Yes** — no resolution path reaches the private zone: VNET1 isn't linked, and Server2's explicit DNS (Server1) is authoritative for contoso.com without a host2 record.
- **Statement 2 = No** — Server1's authoritative answer for host1 is 131.107.10.15, exactly as the statement claims.
- **Statement 3 = Yes** — would be true only if Server3 used the Azure-provided DNS; the custom 10.10.0.4 setting on VNET2/NIC3 prevents private-zone resolution.

- https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

---

## Q431 - ping-vm2-dns-names

You have the Azure virtual machines shown in the following table.

| Name | IP address | Virtual network |
|---|---|---|
| VM1 | 10.0.0.4 | VNET1 |
| VM2 | 10.0.0.5 | VNET1 |

![[510_68fe7bc3-e7bd-4a7d-af5b-22b11c0d2f67.png]]

VNET1 is linked to a private DNS zone named contoso.com that contains the records shown in the following table.

| Name | Type | TTL | Value | Auto registered |
|---|---|---|---|---|
| comp1 | TXT | 3600 | 10.0.0.5 | False |
| comp2 | A | 3600 | 10.0.0.5 | False |
| comp3 | CNAME | 3600 | comp1.contoso.com | False |
| comp4 | PTR | 3600 | 10.0.0.5 | False |

![[509_0bb2ffcd-d4fd-41ed-806e-c3406164a391.png]]

You need to ping VM2 from VM1.
Which DNS names can you use to ping VM2?

- **A.** comp2.contoso.com and comp4.contoso.com only
- **B.** comp1.contoso.com, comp2.contoso.com, comp3.contoso.com, and comp4.contoso.com
- **C.** comp2.contoso.com only
- **D.** comp1.contoso.com and comp2.contoso.com only
- **E.** comp1.contoso.com, comp2.contoso.com, and comp4.contoso.com only

**C.** comp2.contoso.com only
**Why:** Pinging VM2 (10.0.0.5) requires a name that resolves to **10.0.0.5 via an A record**. Only **comp2.contoso.com** is an A record pointing to 10.0.0.5. The other record types don't produce a resolvable IPv4 address for a forward lookup: comp1 is a **TXT** record, comp3 is a **CNAME** chain that ends in a TXT record (no IP), and comp4 is a **PTR** record (used for reverse lookups only — a forward lookup of comp4.contoso.com returns no address).

- **comp1.contoso.com** — a TXT record holds descriptive text; ping cannot use it as an address.
- **comp3.contoso.com** — its CNAME target comp1.contoso.com is a TXT record, so resolution yields no IP.
- **comp4.contoso.com** — PTR records map IPs to names in reverse zones; they are not returned for forward name lookups.

- https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone
- https://learn.microsoft.com/en-us/azure/dns/dns-zones-records

---

## Q434 - dns-zone-delegation-ns-records

You have a registered DNS domain named contoso.com.
You create a public Azure DNS zone named contoso.com.
You need to ensure that records created in the contoso.com zone are resolvable from the internet.
What should you do?

- **A.** Create NS records in contoso.com.
- **B.** Modify the SOA record in the DNS domain registrar.
- **C.** Create the SOA record in contoso.com.
- **D.** Modify the NS records in the DNS domain registrar.

**D.** Modify the NS records in the DNS domain registrar.
**Why:** Azure DNS automatically creates the zone's **NS and SOA records** in the contoso.com zone, pointing to the four Azure DNS name servers assigned to the zone. For internet resolvers to find that zone, the *parent* — your **domain registrar** — must delegate to those name servers, which you accomplish by updating the **NS records at the registrar**. Delegation always happens one level up; nothing you create inside the zone itself changes internet-side resolution.

- **A. Create NS records in contoso.com** — the zone already has NS records (auto-created) pointing to Azure DNS's name servers; creating more in-zone doesn't delegate the domain from the registrar.
- **B. Modify the SOA record at the registrar** — registrars don't host SOA records for delegation; delegation is done with NS records.
- **C. Create the SOA record in contoso.com** — the SOA record is already auto-created in the Azure DNS zone; it plays no role in delegation.

- https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns
- https://learn.microsoft.com/en-us/azure/dns/dns-zones-records

---

## Q507 - dns-zone-auto-registration

You have two Azure virtual machines as shown in the following table.

![[535_821092e1-b931-4d9d-aede-22422bdbd632.png]]

| Name | Operating system | Private IP address | Public IP address | DNS suffix configured in the operating system | Connected to |
|---|---|---|---|---|---|
| vm1 | Windows Server 2019 | 10.0.1.4 | 131.107.50.20 | Contoso.com | vnet1 |
| vm2 | SUSE Linux Enterprise Server 15 (SLES) SP2 | 10.0.1.5 | 131.107.90.80 | None | vnet1 |

You create the Azure DNS zones shown in the following table.

![[328_44fc0e7f-b973-497b-bf21-31ce9c205234.png]]

| Name | Type |
|---|---|
| Contoso.com | DNS zone |
| Fabrikam.com | Private DNS zone |

You perform the following actions:
- To fabrikam.com, you add a virtual network link to vnet1 and enable auto registration.
- For contoso.com, you assign vm1 and vm2 the Owner role.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[528_d75382c5-0ea6-475e-9f7b-cc229e311cf7.png]]

Hot area — three statements with Yes/No radio cells:

| Statement | Yes | No |
|---|---|---|
| The DNS A record for vm1 is added to contoso.com and has the IP address of 131.107.50.20. | ☐ | ✅ |
| The DNS A record for vm1 is added to fabrikam.com and has the IP address of 10.0.1.4. | ✅ | ☐ |
| The DNS A record for vm2 is added to fabrikam.com and has the IP address of 10.0.1.5. | ✅ | ☐ |

> ⚠️ **Corrected answer** — the dump's explanation claims all three statements are Yes. Box 1 is **No**: contoso.com is a *public* DNS zone, and public zones have no auto-registration mechanism — assigning the Owner role grants RBAC management rights over the zone, but nothing (and no one) creates an A record for vm1. Only **private** DNS zones support auto-registration via a linked virtual network. Boxes 2 and 3 are correctly Yes.

**No / Yes / Yes.**

**Why:**
- **Box 1: No.** Auto-registration exists only for **private** DNS zones linked to a virtual network. Contoso.com is a **public** zone; assigning vm1/vm2 the Owner role grants management permissions but triggers no record creation, so no A record for vm1 is added to contoso.com.
- **Box 2: Yes.** Fabrikam.com is a private zone linked to vnet1 with auto-registration enabled — an A record is automatically created for every VM in vnet1 using its **private IP**. vm1 gets `vm1.fabrikam.com → 10.0.1.4`.
- **Box 3: Yes.** Auto-registration covers **all** VMs in the linked network regardless of guest OS or configured DNS suffix, so vm2 is registered with `10.0.1.5`.

- **Box 1 = Yes (dump's key):** assumes Owner-role assignment or the OS DNS suffix causes registration in the public zone. Neither happens — public zones never auto-register records.
- **Box 2 = No:** would assume the VM's public IP or Windows-only behavior is used; auto-registration uses private IPs and applies to every VM in the linked vNet.
- **Box 3 = No:** would assume Linux VMs or VMs without an OS-level DNS suffix are skipped. The guest OS is irrelevant — registration is driven by Azure networking.

- [Azure DNS zones and records overview](https://learn.microsoft.com/en-us/azure/dns/dns-zones-records)
- [Auto-registration for Azure DNS private zones](https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration)
- [Add virtual network links to private DNS zones](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links)

---

## Q582 - move-dc-to-azure-vnet

Your network contains an on-premises Active Directory Domain Services (AD DS) domain named contoso.com. The domain contains the servers shown in the following table.

![[367_7a258368-d3c3-40c0-bdfa-a6115cb7e601.png]]

| Name | IP address | Role |
|---|---|---|
| DC1 | 192.168.2.1/16 | Domain controller, DNS server |
| Server1 | 192.168.2.50/16 | Member server |

You plan to migrate contoso.com to Azure.
You create an Azure virtual network named VNET1 that has the following settings:
- Address space: 10.0.0.0/16
- Subnet: Name Subnet1, IPv4: 10.0.1.0/24

You need to move DC1 to VNET1. The solution must ensure that the member servers in contoso.com can resolve AD DS DNS names.
How should you configure DC1? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs):

![[569_dc402745-0b70-4a7c-bad3-2cd7dee34a77.png]]

**Box 1 — IP address**

| Option | Correct |
|---|---|
| Obtain an IP address automatically | |
| **Use 10.0.1.3** | ✅ |
| Use 10.0.2.1 | |
| Use 192.168.2.1 | |

**Box 2 — Name resolution**

| Option | Correct |
|---|---|
| **Configure VNET1 to use a custom DNS server** | ✅ |
| Configure VNET1 to use the default Azure-provided DNS server | |
| Create an Azure Private DNS zone named contoso.com | |
| Create an Azure public DNS zone named contoso.com | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Box 1: Use 10.0.1.3.** A domain controller must have a **stable (static) private IP** so member servers and the VNet DNS configuration can point at it reliably. 10.0.1.3 is the only offered static address inside the deployed subnet Subnet1 (10.0.1.0/24).
**Box 2: Configure VNET1 to use a custom DNS server.** AD DS name resolution (A records and the `_msdcs`/SRV records) is served by the **AD-integrated DNS service on DC1**. Setting VNET1's DNS servers to DC1's address (a custom DNS server) makes Azure VMs resolve AD names. The Azure-provided resolver or a Private DNS zone would not contain the AD SRV records.

Box 1:
- **Obtain an IP address automatically** — a dynamic lease can change, breaking the DNS configuration that points to the DC.
- **Use 10.0.2.1** — outside Subnet1 (10.0.1.0/24), so not assignable in this VNet.
- **Use 192.168.2.1** — DC1's old on-premises address; it's not within VNET1's address space.

Box 2:
- **Default Azure-provided DNS server** — resolves public names and VNet-integrated private zones only, not AD-integrated SRV records.
- **Azure Private DNS zone named contoso.com** — would hold hand-managed A records but none of the domain controller SRV records required for AD authentication.
- **Azure public DNS zone named contoso.com** — public internet DNS; cannot serve internal AD resolution at all.

- https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/identity/adds-extend-domain
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

---
