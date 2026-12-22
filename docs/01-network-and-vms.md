# 1. Network and virtual machines

## Goal

Create a private network with separate app and database sub-nets, and three Ubuntu virtual machines: one database virtual machines and two identical app virtual machines.

## What was built

- Resource group `fca-rg` in **West US 2**.
- One virtual network with two sub-nets: `app-nsg` (app virtual machines) and `db-nsg` (database virtual machines). Each sub-net has its own network security group (NSG).
- Three virtual machines, size **B2ls_v2**, Ubuntu 22.04 x64 Gen2:
  - `db-vm`: Postgres in Docker
  - `app-vm-a`: Express back end (built first)
  - `app-vm-b`: created from an **image of `app-vm-a`**, stored in an Azure Compute Gallery
- The virtual machines own public IPs were later removed; all inbound traffic goes through the load balancer.

## Steps (summary)

1. Create the resource group and virtual network with the two sub-nets.
2. Create `db-vm` and `app-vm-a`, and install what each needs.
3. Capture `app-vm-a` as an image in a compute gallery, then create `app-vm-b` from it.
4. Check each virtual machines works on its own before adding the load balancer.

## NSG rules (final state)

| Sub-net | Allowed inbound | Purpose |
|---|---|---|
| app | TCP 443 from the internet | HTTPS through the load balancer |
| app | Azure default rules | Load balancer health probes |
| db | Postgres port from the app sub-net only | App to database |

The database is **not** reachable from the internet.

## Screenshots

![Resource group overview](../images/01-resource-group.png)


![Virtual Machine list](../images/03-vm-list.png)

![App NSG inbound rules](../images/04-nsg-rules.png)

## Notes

- A quota increase for the Bsv2 family was needed in West US 2.
- Capturing an image makes the second VM identical to the first, which is why both run the same code and service name.
