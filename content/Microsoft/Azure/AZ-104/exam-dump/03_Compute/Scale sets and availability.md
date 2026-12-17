---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "Scale sets and availability"
questions: 19
entries: 19
qnums: [97, 122, 175, 184, 187, 197, 204, 205, 219, 226, 233, 266, 377, 387, 417, 423, 464, 529, 565]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Scale sets and availability

**19 questions** · Dump Q97–Q565 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Incomplete source item: Q565
> The action list and marked answer are missing; the note provides a clearly labelled re-derived sequence.

---

## Q097 - proximity-placement-group

You have an Azure subscription that contains the resources shown in the following table.

![[42_fa80ff5c-9837-4e92-9473-b451f3584ff7.png]]

| Name | Type | Resource group | Location |
|---|---|---|---|
| RG1 | Resource group | *Not applicable* | Central US |
| RG2 | Resource group | *Not applicable* | West US |
| VMSS1 | Virtual machine scale set | RG2 | West US |
| Proximity1 | Proximity placement group | RG1 | West US |
| Proximity2 | Proximity placement group | RG2 | Central US |
| Proximity3 | Proximity placement group | RG1 | Central US |

You need to configure a proximity placement group for VMSS1.
Which proximity placement groups should you use?

- **A.** Proximity2 only
- **B.** Proximity1, Proximity2, and Proximity3
- **C.** Proximity1 only
- **D.** Proximity1 and Proximity3 only

**C.** Proximity1 only
**Why:** A proximity placement group (PPG) must be located in the **same Azure region** as the VMs/scale set that use it — it co-locates resources within a single datacenter region. VMSS1 is in **West US**, and only Proximity1 (RG1, West US) is in West US; Proximity2 and Proximity3 are in Central US and therefore cannot be used. Resource-group membership is irrelevant — a PPG in a different resource group (RG1 vs RG2) is fine as long as the region matches.

- **A.** Proximity2 is in Central US — different region than VMSS1 (West US).
- **B.** Proximity2 and Proximity3 are in Central US and cannot co-locate with a West US scale set.
- **D.** Proximity3 is in Central US, so only Proximity1 is actually usable.

- [Proximity placement groups for virtual machines and scale sets](https://learn.microsoft.com/azure/virtual-machines/windows/proximity-placement-groups)
- [Create and use proximity placement groups](https://learn.microsoft.com/azure/virtual-machines/windows/proximity-placement-groups)

---

## Q122 - availability-set-vm-resize-deallocate

You have an Azure subscription that contains three virtual machines named VM1, VM2, and VM3. All the virtual machines are in an availability set named AVSet1.
You need to scale up VM1 to a new virtual machine size, but the intended size is unavailable.
What should you do first?

- **A.** Create a proximity placement group.
- **B.** Deallocate VM1.
- **C.** Convert AVSet1 into a managed availability set.
- **D.** Shut down VM2 and VM3.

**B.** Deallocate VM1
**Why:** When the target size is not available in the hardware cluster that hosts the running VM, Azure cannot resize the VM while it is running. The documented procedure is to **Stop (Deallocate)** the VM first — deallocation releases the VM from its current host/cluster, which makes sizes available from other clusters, and then you change the size and start the VM again. Deallocate is explicitly the first step in Microsoft's resize guidance.

- **A.** A proximity placement group controls how VMs are placed relative to each other for low latency; it does not unlock unavailable sizes for an existing VM in an availability set.
- **C.** Availability sets (Azure Resource Manager) are already "managed"; converting anything is not a documented resize step.
- **D.** Shutting down (stopping without deallocating) VM2 and VM3 does not release VM1 from its host and does not make new sizes available — only deallocation (Full stop) frees the VM's placement.

- [Resize a Windows VM in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/resize-vm)
- [Availability sets overview](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)

---

## Q175 - scalesetvm-orchestration

You need to deploy an Azure virtual machine scale set that contains **five instances** as **quickly as possible**.

What should you do?

- **A.** Deploy five virtual machines. Modify the Availability Zones settings for each virtual machine.
- **B.** Deploy five virtual machines. Modify the Size setting for each virtual machine.
- **C.** Deploy one virtual machine scale set that is set to VM (virtual machines) orchestration mode.
- **D.** Deploy one virtual machine scale set that is set to ScaleSetVM orchestration mode.

**D.** Deploy one virtual machine scale set that is set to ScaleSetVM orchestration mode.
**Why:** In **ScaleSetVM** (the classic scale-set) orchestration mode, all instances are created from a single scale-set model in one deployment — the VMs are implicitly identical, placed across fault/update domains, and provisioned together. That is the fastest way to stand up five identical VMs. **VM orchestration mode**, by contrast, is an "attach" mode: you must first create five individual VMs and then bring them under the scale set, which is slower.

- **A.** Creating five separate VMs (and tweaking Availability Zones on each) is manual work — five separate deployments, and not a scale set at all.
- **B.** Same as A — individual VMs plus size changes; no scale set, no single-template deployment, slower.
- **C.** VM orchestration mode manages **individually created** VMs; the five VMs must exist first, so the end-to-end deployment is slower than ScaleSetVM mode.

- [Orchestration modes for Virtual Machine Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)
- [Virtual Machine Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)

---

## Q184 - vmss-custom-script-extension

You plan to **automate** the deployment of a virtual machine scale set that uses the Windows Server 2016 Datacenter image.

You need to ensure that when the scale set virtual machines are provisioned, they have **web server components installed**.

Which two actions should you perform? Each correct answer presents part of the solution.

- **A.** Upload a configuration script
- **B.** Create an automation account
- **C.** Create an Azure policy
- **D.** Modify the extensionProfile section of the Azure Resource Manager template
- **E.** Create a new virtual machine scale set in the Azure portal

**A and D.**
**Why:** The scale set template's **`extensionProfile`** section is where post-deployment software installation is automated — add the **Custom Script Extension** (or DSC extension) there, referencing a configuration script (e.g., one that installs IIS/web server components). The script itself must first be **uploaded** to an accessible location (e.g., blob storage or a GitHub URL) so the extension can download and run it on each provisioned instance.

- **B.** An Automation account hosts runbooks/DSC configurations as a management service; it is not required to install components during scale-set provisioning via a template.
- **C.** Azure Policy audits, denies, or deploys resources — it cannot install web server components into scale-set instances.
- **E.** Creating the scale set manually in the portal is not automation and doesn't add the web server components; the requirement is a template-based, automated deployment.

- [Custom Script Extension for Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows)
- [Virtual Machine Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)

---

## Q187 - vmss-ten-instances

You plan to move a distributed on-premises app named App1 to an Azure subscription.

After the planned move, App1 will be hosted on several Azure virtual machines.

You need to ensure that **App1 always runs on at least eight virtual machines during planned Azure maintenance**.

What should you create?

- **A.** one virtual machine scale set that has 10 virtual machine instances
- **B.** one Availability Set that has three fault domains and one update domain
- **C.** one Availability Set that has 10 update domains and one fault domain
- **D.** one virtual machine scale set that has 12 virtual machine instances

**A.** one virtual machine scale set that has 10 virtual machine instances
**Why:** A virtual machine scale set automatically distributes its instances across **fault and update domains**, and during planned maintenance only a **subset (by default ~20%) of instances** is taken down at a time for the rolling update. With 10 instances, at most 2 are offline simultaneously — App1 keeps running on **at least 8** VMs. 10 instances is also the minimum count that satisfies the guarantee, keeping cost lower than 12.

- **B.** With only **one update domain**, all VMs can be updated together during planned maintenance — no availability guarantee at all.
- **C.** 10 update domains spread VMs, but with only **one fault domain** the set protects against nothing; more importantly an availability set doesn't guarantee 8 VMs remain available during maintenance (it depends on how many VMs you place in each domain).
- **D.** 12 instances would also keep ≥8 available, but it provisions more VMs than necessary — A meets the requirement with fewer resources.

- [Virtual Machine Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)
- [Manage the availability of Windows VMs (fault/update domains)](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)

---

## Q197 - two-update-domains

You have an app named App1 that runs on two Azure virtual machines named VM1 and VM2.

You plan to implement an Azure **Availability Set** for App1. The solution must ensure that App1 is available during **planned maintenance** of the hardware hosting VM1 and VM2.

What should you include in the Availability Set?

- **A.** one update domain
- **B.** two fault domains
- **C.** one fault domain
- **D.** two update domains

**D.** two update domains
**Why:** **Update domains** control how VMs are grouped for **planned** maintenance: VMs in different update domains are never taken down at the same time. Placing VM1 and VM2 in an availability set with (at least) two update domains guarantees they land in different update domains — so when planned maintenance hits, only one VM is offline and App1 remains available.

- **A.** One update domain would place both VMs in the same maintenance window — both can go down together during planned maintenance.
- **B.** Fault domains protect against **unplanned** hardware failures (separate power/network racks), not planned maintenance.
- **C.** One fault domain provides no hardware-failure protection at all, and it doesn't address planned maintenance either.

- [Manage the availability of Windows VMs — availability sets, fault and update domains](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)

---

## Q204 - vm-availability-zone-managed-disks

You plan to create an Azure virtual machine named VM1 that will be configured as shown in the following exhibit.

![[104_a92a22cf-6eb1-44e1-8316-4e5280a44442.png]]

The planned disk configurations for VM1 are shown in the following exhibit.

![[105_bf73d10a-37ed-457f-9776-fcd90c583aca.png]]

You need to ensure that VM1 can be created in an Availability Zone.

Which two settings should you modify? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- **A.** Use managed disks
- **B.** OS disk type
- **C.** Availability options
- **D.** Size
- **E.** Image

**A, C.** Use managed disks; Availability options.

**Why:** The exhibits show **Use managed disks: No** (unmanaged disks in a storage account) and **Availability options: No infrastructure redundancy required**. Two changes are required: (1) availability zones are supported **only with managed disks**, so Use managed disks must be set to Yes; (2) Availability options must be changed from *No infrastructure redundancy required* to *Availability zone* so a zone (1, 2, or 3) can be selected. The size (Standard DS1 v2), OS disk type, and image do not prevent a zone deployment.

- **B.** OS disk type — all supported OS disk types (Standard HDD/SSD, Premium) work with availability zones; changing the type is not required.
- **D.** Size — Standard DS1 v2 is available in availability zones in West US 2; no modification needed.
- **E.** Image — the marketplace image (Windows Server 2016 Datacenter) is zone-agnostic; it does not block zone deployment.

- https://learn.microsoft.com/en-us/azure/virtual-machines/availability
- https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview

---

## Q205 - vmss-vm-mode-resource-group

You have an Azure subscription that contains the resources shown in the following table.

![[106_702bf15b-7504-4415-abdc-395cbb587a53.png]]

| Name | Type | Resource group | Location |
|---|---|---|---|
| RG1 | Resource group | *Not applicable* | Central US |
| RG2 | Resource group | *Not applicable* | West US |
| RG3 | Resource group | *Not applicable* | East US |
| VMSS1 | Virtual machine scale set | RG1 | West US |

VMSS1 is set to VM (virtual machines) orchestration mode.

You need to deploy a new Azure virtual machine named VM1, and then add VM1 to VMSS1.

Which resource group and location should you use to deploy VM1? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: RG1, RG2, or RG3.** In VM orchestration mode, scale-set members are standalone VMs that can be created in any resource group in the subscription and then explicitly added to the scale set. The resource group's location only determines where the resource **metadata** is stored — it does not constrain the VM.

**Box 2: West US only.** VMs that are added to a scale set in VM orchestration mode must be in the **same region as the scale set**. VMSS1 is in West US, so VM1 must be deployed in West US.

- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview

---

## Q219 - vmss-upgrade-policy-automatic

You have an Azure subscription that contains a virtual machine scale set. The scale set contains four instances that have the following configurations:

Operating system: Windows Server 2016
Size: Standard_D1_v2

You run the `get-azvmss` cmdlet as shown in the following exhibit:

![[114_124ada2f-29e6-4363-8b7d-1469435e0285.png]]

The exhibit shows: `ProvisionVMAgent: True`, `EnableAutomaticUpdates: False`, and `UpgradePolicy Mode: Automatic`.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: 4.** The upgrade policy is **Automatic**. When the scale set model changes (for example, the VM size), the change is applied to the instances automatically, and with automatic mode the scale set "makes no guarantees about the order of VMs being brought down … the scale set may take down all VMs at the same time when performing upgrades." With 4 instances, up to **4** VMs can be resized simultaneously.

**Box 2: 0.** A new platform image build is **not** automatically deployed by the Automatic upgrade policy — automatic mode only reflects model changes; automatic OS image upgrades are a separate, explicitly-enabled feature. In addition, `EnableAutomaticUpdates: False` disables in-guest automatic Windows updates. Therefore **0** VMs receive the new build automatically.

- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-scale-set
- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes

---

## Q226 - proximity-placement-group-region

You have an Azure subscription that contains the resources shown in the following table.

![[116_0797b2b6-e92c-497e-99f5-13d12cd8e1d9.png]]

| Name | Type | Resource group | Location |
|---|---|---|---|
| RG1 | Resource group | *Not applicable* | Central US |
| RG2 | Resource group | *Not applicable* | West US |
| VMSS1 | Virtual machine scale set | RG2 | West US |
| Proximity1 | Proximity placement group | RG1 | Central US |
| Proximity2 | Proximity placement group | RG2 | West US |
| Proximity3 | Proximity placement group | RG1 | Central US |

You need to configure a proximity placement group for VMSS1.

Which proximity placement groups should you use?

- **A.** Proximity2 only
- **B.** Proximity1, Proximity2, and Proximity3
- **C.** Proximity1 only
- **D.** Proximity1 and Proximity3 only

**A.** Proximity2 only

**Why:** A proximity placement group can only be assigned to resources deployed in the **same region** as the group. VMSS1 is in West US; only **Proximity2** is a West US proximity placement group (it is also conveniently in RG2, the scale set's resource group). Proximity1 and Proximity3 are in Central US and cannot be attached to a West US scale set.

- **B.** Proximity1, Proximity2, and Proximity3 — Proximity1 and Proximity3 are in Central US; region mismatch disqualifies them.
- **C.** Proximity1 only — Proximity1 is in Central US, not the scale set's region.
- **D.** Proximity1 and Proximity3 only — both are in Central US and are invalid for VMSS1; also omits the only valid group (Proximity2).

- https://learn.microsoft.com/en-us/azure/virtual-machines/co-location
- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview

---

## Q233 - vmss-autoscale-scaling

You create a virtual machine scale set named Scale1. Scale1 is configured as shown in the following exhibit.

![[126_17b36e03-ed97-4f37-8d26-a5a0a173e768.png]]

The exhibit shows: **Initial instance count 4**; Scaling policy: Custom; **Minimum number of VMs: 2**; **Maximum number of VMs: 20**; Scale out: CPU threshold 80%, Duration 5 minutes, **Number of VMs to increase by: 2**; Scale in: CPU threshold 30%, **Number of VMs to decrease by: 4**.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: 6 virtual machines.** CPU at 85% exceeds the 80% scale-out threshold for 6 minutes (longer than the 5-minute duration), so one scale-out action adds **2** instances: 4 + 2 = **6**.

**Box 2: 2 virtual machines.** CPU at 25% is below the 30% scale-in threshold for six minutes, so the scale-in rule fires and reduces the count by **4** (4 − 4 = 0), but the count is clamped at the configured **minimum of 2**. The subsequent 50% load is below the 80% scale-out threshold, so nothing is added — Scale1 stays at **2** VMs.

- https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-best-practices

---

## Q266 - availability-set-domains

You have an Azure subscription that contains an Azure Availability Set named WEBPROD-AS-USE2 as shown in the following exhibit.

Exhibit: `az vm availability-set list -g RG1` shows WEBPROD-AS-USE2 in eastus2 with **platformFaultDomainCount: 2** and **platformUpdateDomainCount: 10**.

![[166_2c85a871-153e-47c6-8f96-65df056b39d0.png]]

You add 14 virtual machines to WEBPROD-AS-USE2.
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[167_bd6d0b28-c2a3-4875-9154-8585bb408b37.png]]

**Box 1 — "When Microsoft performs planned maintenance in East US 2, the maximum number of unavailable virtual machines will be [answer choice]":**

| Option | Correct |
| --- | --- |
| **2** | ✅ |
| 7 | ❌ |
| 10 | ❌ |
| 14 | ❌ |

**Box 2 — "If the server rack in the Azure datacenter that hosts WEBPROD-AS-USE2 experiences a power failure, the maximum number of unavailable virtual machines will be [answer choice]":**

| Option | Correct |
| --- | --- |
| 2 | ❌ |
| **7** | ✅ |
| 10 | ❌ |
| 14 | ❌ |

**Box 1: 2. Box 2: 7.**
**Why:** The set has **10 update domains**: during planned maintenance, only **one update domain** is taken down at a time. 14 VMs spread across 10 update domains → four update domains hold 2 VMs, six hold 1 VM — so the maximum number of VMs offline at once is **2**. The set has **2 fault domains**, which map VMs onto separate racks/power units. A rack failure takes down a single fault domain: 14 ÷ 2 = **7** VMs offline.

- **Box 1 – 7:** that is the fault-domain (rack failure) figure, not the planned-maintenance (update-domain) figure.
- **Box 1 – 10:** counts the number of update domains, not VMs lost during maintenance.
- **Box 1 – 14:** all VMs are never rebooted simultaneously — only one update domain is affected at a time.
- **Box 2 – 2:** that is the planned-maintenance figure; a rack failure affects a whole fault domain.
- **Box 2 – 10/14:** a rack failure is isolated to one fault domain — never all VMs or a maintenance-related count.

- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/manage-availability
- https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview

---

## Q377 - stop-all-vms-to-resize

Your company has three virtual machines (VMs) that are included in an availability set.
You try to resize one of the VMs, which returns an allocation failure message.
It is imperative that the VM is resized.
Which of the following actions should you take?

- **A.** You should only stop one of the VMs.
- **B.** You should stop two of the VMs.
- **C.** You should stop all three VMs.
- **D.** You should remove the necessary VM from the availability set.

**C.** You should stop all three VMs.

**Why:** Microsoft's guidance for allocation failures when resizing a VM that belongs to an availability set is to **stop (deallocate) all VMs in the availability set**, then resize the required VM and restart the others. Deallocation releases the capacity reservations tied to the fault/update domain configuration of the set, which lets the resize request find available hardware in the region. Stopping only some VMs does not release the set's deployment configuration.

- **A. / B.** Partial deallocation does not free the availability set's placement configuration — the resize typically continues to fail.
- **D.** A VM cannot simply be "removed" from an availability set; it would have to be deleted and recreated outside the set, which is disruptive and defeats the purpose of the set.

- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/allocation-failure
- https://learn.microsoft.com/en-us/azure/virtual-machines/availability

---

## Q387 - fault-domain-count-max

Your company has an Azure subscription.
You need to deploy a number of Azure virtual machines (VMs) using Azure Resource Manager (ARM) templates. You have been informed that the VMs will be included in a single availability set.
You are required to make sure that the ARM template you configure allows for as many VMs as possible to remain accessible in the event of fabric failure or maintenance.
Which of the following is the value that you should configure for the platformFaultDomainCount property?

- **A.** 10
- **B.** 30
- **C.** Min Value
- **D.** Max Value

**D.** Max Value

**Why:** Fault domains separate VMs onto different racks/power units so a fabric (hardware) failure does not take all VMs down at once. Setting `platformFaultDomainCount` to the **maximum** supported value spreads the VMs across the greatest number of fault domains, keeping as many VMs as possible accessible during a hardware failure or maintenance event. For an availability set the maximum is **3** fault domains (with managed disks; 2 with unmanaged disks) — "Max Value" is the answer, "Min Value" (1) would put all VMs on the same rack.

- **A. (10) / B. (30)** These exceed the supported maximum for availability sets — the values are invalid and the deployment would fail.
- **C. (Min Value)** 1 fault domain means every VM shares a single hardware rack — a single fabric failure would affect all VMs, the opposite of the goal.

- https://learn.microsoft.com/en-us/azure/virtual-machines/availability
- https://learn.microsoft.com/en-us/azure/templates/microsoft.compute/virtualmachines

---

## Q417 - update-domain-count-max

Your company has an Azure subscription.
You need to deploy a number of Azure virtual machines (VMs) using Azure Resource Manager (ARM) templates. You have been informed that the VMs will be included in a single availability set.
You are required to make sure that the ARM template you configure allows for as many VMs as possible to remain accessible in the event of fabric failure or maintenance.
Which of the following is the value that you should configure for the platformUpdateDomainCount property?

- **A.** 10
- **B.** 20
- **C.** 30
- **D.** 40

**B.** 20
**Why:** Azure assigns each VM in an availability set to an **update domain** so that planned maintenance only touches one group at a time. The platform supports a **maximum of 20 update domains** per availability set — spreading 50 VMs across 20 update domains means at most 1/20th of the fleet reboots during any maintenance window, maximizing availability. (For fabric *failures* the related property platformFaultDomainCount tops out at 3 with managed disks.)

- **A. 10** — valid but only half the maximum; more VMs would reboot together during maintenance than necessary.
- **C. 30** — exceeds the platform maximum of 20 update domains; the deployment would fail.
- **D. 40** — exceeds the platform maximum of 20 update domains; invalid value.

- https://learn.microsoft.com/en-us/azure/virtual-machines/manage-availability
- https://learn.microsoft.com/en-us/azure/reliability/availability-set-overview

---

## Q423 - availability-set-fault-update-domains

You have an Azure subscription.
You plan to use Azure Resource Manager templates to deploy 50 Azure virtual machines that will be part of the same availability set.
You need to ensure that as many virtual machines as possible are available if the fabric fails or during servicing.
How should you configure the template? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[494_87b515a9-075c-4d63-aadc-5333a66ce281.png]]

**platformFaultDomainCount: 3  |  platformUpdateDomainCount: 20**
**Why:**
- **platformFaultDomainCount = 3:** fault domains separate VMs from shared power/network switches; a fabric (rack) failure then affects only the VMs in one fault domain. With managed disks, most regions support a **maximum of 3 fault domains** (value 4 would fail deployment), so 3 provides the best resilience.
- **platformUpdateDomainCount = 20:** update domains control how VMs are grouped during planned (servicing) maintenance; **20 is the platform maximum**. Spreading 50 VMs across 20 update domains minimizes the number of VMs rebooting simultaneously.

- **platformFaultDomainCount 0–2** — fewer fault domains concentrate more VMs on shared hardware, reducing survival chances during fabric failure. **4** exceeds the managed-disk maximum and fails deployment.
- **platformUpdateDomainCount 10/25/30/40/50** — 10 is suboptimal; any value above 20 is invalid (maximum is 20).

- https://learn.microsoft.com/en-us/azure/virtual-machines/manage-availability
- https://learn.microsoft.com/en-us/azure/reliability/availability-set-overview

---

## Q464 - vmss-autoscale-instances

You have an Azure subscription.
You deploy a virtual machine scale set that is configured as shown in the following exhibit:

- Initial instance count: **2**
- Scaling policy: Custom
- Minimum number of VMs: **1** | Maximum number of VMs: **10**
- Scale out: CPU threshold **75%**, Duration **10 minutes**, increase by **1** VM
- Scale in: CPU threshold **25%**, decrease by **1** VM
- Diagnostic logs from Autoscale: Disabled
- Scale-in policy: Default

Use the drop-down menus to select the answer choice that answers each question based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[309_175df0f4-2038-4ab7-b59f-a622c95e4c06.png]] ![[516_a337aef3-a41b-4f46-bcdf-830efd22e9ce.png]]

The answer area contains two drop-downs (the exhibit's regions mark the option rows under each drop-down):

**Box 1 — "At 9:00 AM, the scale set starts and CPU utilization is 90 percent for 15 minutes. How many virtual machine instances will be running at 9:15 AM?"**

| # | Option | Correct? |
|---|--------|----------|
| 1 | 2 | |
| 2 | **3** | ✅ |
| 3 | 4 | |
| 4 | 5 | |

**Box 2 — "At 10:00 AM, the scale set has five virtual machine instances running and CPU utilization falls to less than 15 percent for 60 minutes. How many virtual machine instances will be running at 11:00 AM?"**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **1** | ✅ |
| 2 | 2 | |
| 3 | 3 | |
| 4 | 4 | |

**Box 1: 3. Box 2: 1.**
**Why:**
- **Box 1: 3** — The scale set starts with its initial count of 2. CPU at 90% exceeds the 75% scale-out threshold, but the rule needs 10 minutes of data; the first scale-out fires at ~9:10 adding one instance → **3** running at 9:15. A second scale-out needs another full evaluation/cooldown cycle, so it cannot have completed by 9:15.
- **Box 2: 1** — CPU below 15% is under the 25% scale-in threshold, and it stays there for the full hour. The scale-in rule removes one instance per evaluation cycle, repeatedly, until autoscale reaches the configured **minimum of 1 instance**, which happens well before 11:00 AM.

- **Box 1: 2** — ignores the scale-out that triggers after the 10-minute metric window.
- **Box 1: 4** — assumes two scale-outs happened in 15 minutes; the metric duration (10 min) plus cooldown between actions prevents that.
- **Box 1: 5** — same, plus it would need multiple rapid scale-outs.
- **Box 2: 2 / 3 / 4** — these assume only one or two scale-ins occur; sustained low CPU keeps triggering scale-in (one VM per cycle) until the minimum count of 1 is reached.

- [Autoscale with virtual machine scale sets (portal rules, duration and cooldown)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-portal)
- [Get started with Azure Monitor autoscale](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started)

---

## Q529 - dcr-sources-destinations

You have an Azure subscription that contains the resources shown in the following table.

You plan to create a data collection rule named DCR1 in Azure Monitor.

Which resources can you set as data sources in DCR1, and which resources can you set as destinations in DCR1?

To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Data sources: VM1 only. Destinations: Workspace1 only.**

**Why:**
- **Data sources:** In the Resources tab of a data collection rule you add **machines that can run the Azure Monitor Agent** — Azure virtual machines, virtual machine scale sets, and Arc-enabled servers. Storage accounts and Azure SQL databases are not agent-capable resources, so only VM1 can be a data source.
- **Destinations:** On the Destination tab, VM performance/Event/syslog data collected via AMA is sent to a **Log Analytics workspace** (multiple workspaces, i.e., multi-homing, are supported; Azure Monitor Metrics also works for Windows). Storage accounts and SQL databases are not destinations for this AMA data flow, so Workspace1 only.

- [Create and manage a data collection rule (Azure Monitor Agent)](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-azure-monitor-agent)
- [Data collection rules overview](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-overview)

---

## Q565 - backup-vm-zrs-sequence

> [!warning] Incomplete source item
> The decrypted question is missing its action list and marked answer. The sequence below is re-derived from Azure Backup requirements; recover the original options before treating this as an independently verified key.

**Re-derived sequence:**
1. **Create a Recovery Services vault with ZRS storage replication** in the VM's region.
2. **Create/select a backup policy** in that vault (schedule + retention; Enhanced if the VM requires it).
3. **Enable backup protection for VM1** using that vault and policy.

You have an Azure subscription that contains a virtual machine named VM1.
You need to back up VM1. The solution must ensure that backups are stored across three availability zones in the primary region.
Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.



- **Configure a replication policy** — replication policies belong to **Azure Site Recovery** (VM replication/failover), not Azure Backup. Backup redundancy is set via the vault's storage replication type.
- **Set Replication to Locally-redundant storage (LRS)** — LRS keeps three copies within a single zone of the primary region; it does not span availability zones, so it fails the requirement.

- https://learn.microsoft.com/en-us/azure/backup/quick-backup-vm-portal
- https://learn.microsoft.com/en-us/azure/backup/backup-create-recovery-services-vault
- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy

---
