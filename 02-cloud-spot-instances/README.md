# Cloud Spot Instances: AWS and Azure

Requested and launched discounted spot capacity in both AWS and Azure, documented the process so it can be repeated, and evaluated where spot compute fits for a fictional defense manufacturer.

## Instance choices

| Cloud | Size | OS | Why |
|-------|------|----|-----|
| AWS | t3.micro (2 vCPU, 1 GiB) | Amazon Linux 2023 | Cheapest general-purpose size, no OS license fee, built for EC2 |
| Azure | Standard_D2s_v5 (2 vCPU, 8 GiB) | Ubuntu Server 24.04 LTS | B-series burstable sizes aren't supported for Spot VMs; Linux on both sides makes the comparison fair |

## AWS steps

1. EC2 > Launch instance > Amazon Linux 2023 AMI > t3.micro.
2. New key pair, SSH allowed only from my IP, default 8 GiB gp3 volume.
3. **Advanced details > Purchasing option > Spot instances** (capped at the On-Demand price, one-time request, terminate on interruption).
4. Launch, then confirm under **Spot Requests** (active, fulfilled) and **Instances** (Lifecycle: spot).

**Result:** the Spot savings summary showed about **80% savings** versus On-Demand.

## Azure steps

1. Virtual machines > Create > new resource group > Ubuntu Server 24.04 LTS.
2. Check **Run with Azure Spot discount**. Eviction type: Capacity only. Eviction policy: Stop / Deallocate.
3. Size Standard_D2s_v5, priced at about **$0.018/hour** with the spot discount.
4. SSH key authentication, then Review + create, and confirm the VM is Running.

## Screenshots

| AMI and instance type | Spot purchasing option |
|---|---|
| ![](screenshots/spot-01-aws-ami-instance-type.png) | ![](screenshots/spot-02-aws-purchasing-option.png) |

| Spot request fulfilled | Instance lifecycle: spot |
|---|---|
| ![](screenshots/spot-03-aws-spot-request.png) | ![](screenshots/spot-04-aws-instance-details.png) |

| Azure Spot settings | Azure VM running |
|---|---|
| ![](screenshots/spot-05-azure-spot-settings.png) | ![](screenshots/spot-06-azure-vm-overview.png) |

## Cleanup

- AWS: terminated the instances and confirmed the spot request closed.
- Azure: deleted the whole resource group, which removes the VM, disk, NIC, and public IP together.

## Benefits and drawbacks

- **Benefit:** large discounts on spare capacity.
- **Drawback:** AWS can reclaim a spot instance with a two-minute warning, and Azure can evict with 30 seconds' notice and no SLA.
- **Recommended use case:** overnight engineering simulations and stress analyses. These are batch jobs that can checkpoint and restart, with no customer waiting on them in real time.
- **Not suitable for:** order systems, customer portals, or anything that needs to stay available.

## Lessons learned

- T3 spot instances default to Unlimited CPU credits. Set Credit specification to Standard for longer runs to avoid surplus credit charges.
- Watch for duplicate launches: I accidentally created a second On-Demand instance while recreating a screenshot and caught it during cleanup.
