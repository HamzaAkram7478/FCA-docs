# First Cloud App (FCA): a two-tier app on Azure with HTTPS and load balancing

A hands-on cloud learning project. A React front end on **Azure Static Web Apps** talks over **HTTPS** to an Express back end running on **two Azure virtual machines** behind an **Azure Load Balancer**, with a Postgres database on a third virtual machines.

> Learning project. The Azure resources have been deleted, so the live URLs no longer work. All secrets, subscription IDs and private details have been removed from this repository.

## Architecture

```mermaid
flowchart LR
  U[Browser] -->|HTTPS| S[Azure Static Web App<br/>React + Vite]
  U -->|HTTPS 443| D[api.bnodeapp.linkpc.net<br/>DNS A record]
  D --> L[Azure Load Balancer<br/>fca-lb :443]
  L --> A[app-vm-a<br/>nginx TLS + Express]
  L --> B[app-vm-b<br/>nginx TLS + Express]
  A --> P[(db-vm<br/>Postgres in Docker)]
  B --> P
```

## What was built

| Layer | Technology |
|---|---|
| Front end | React (Vite) on Azure Static Web Apps, deployed by GitHub Actions |
| Back end | Node.js + Express, run as a systemd service on two Ubuntu 22.04 virtual machines |
| TLS | nginx reverse proxy on each VM, Let's Encrypt certificate (DNS challenge) |
| DNS | Free domain from DNSExit (`api.bnodeapp.linkpc.net`) |
| Load balancing | Azure Standard Load Balancer (TCP 443, health probe, outbound rule) |
| Database | Postgres in Docker on a separate virtual machine, reachable only from the app sub-net |
| Region | West US 2, resource group `fca-rg` |

## Table of contents

1. [Network and virtual machines](docs/01-network-and-vms.md)
2. [Database](docs/02-database.md)
3. [Back-end service](docs/03-backend-service.md)
4. [Load balancer](docs/04-load-balancer.md)
5. [DNS and the HTTPS certificate](docs/05-dns-and-https.md)
6. [nginx with TLS on each VM](docs/06-nginx-tls.md)
7. [CORS and the front end](docs/07-cors-and-frontend.md)
8. [Testing and failover](docs/08-testing-and-failover.md)
9. [Troubleshooting: problems I hit and how I fixed them](docs/09-troubleshooting.md)
10. [Cleanup and costs](docs/10-cleanup-and-costs.md)

## Related repositories

- Front end: `https://github.com/<hamzaakram7478>/FCA-front-end`
- Back end: `https://github.com/<hamzaakram7478>/FCA-back-end`

## What I learned

- Why a front end served over HTTPS cannot call a plain-HTTP back end (mixed content), and how TLS termination, DNS names and CORS fit together.
- Azure Load Balancer works at layer 4: it passes TLS through, so each virtual machines terminates HTTPS itself.
- Removing public IPs from virtual machines also removes their outbound internet access unless an outbound rule or NAT gateway is added.
- With several virtual machines behind one name, the Let's Encrypt DNS challenge is simpler than the HTTP challenge.
- Health probes, network security group rules and load balancing rules must all agree on the port.

## Licence

MIT, see [LICENSE](LICENSE).
