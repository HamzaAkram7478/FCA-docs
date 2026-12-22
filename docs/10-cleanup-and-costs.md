# 10. Cleanup and costs

## Cost notes

- **Application Gateway Standard_v2** (the managed alternative for TLS termination) costs roughly $180 a month in fixed charges at East US list prices, so it was **not** used. Terminating TLS on the VMs behind the free-to-run layer-4 load balancer is much cheaper for a learning project.
- Billable while running: VMs, managed disks, the Standard load balancer and its public IP, and the compute gallery storage.
- Check current prices with the Azure pricing calculator, because they change.

## Cleanup checklist

1. Delete the NSG rule for port 3000 once HTTPS works (Express should only be reached through nginx).
2. Delete any old HTTP load balancing rule and probe.
3. In DNSExit, delete the `_acme-challenge.api` TXT record and unused A records.
4. Note the certificate expiry date: `openssl x509 -in /etc/ssl/fca/fullchain.pem -noout -enddate`.
5. Delete the resource group to remove everything in it: **Resource groups, then `fca-rg`, then Delete resource group**.
6. Check whether the Static Web App sits in a different resource group, and delete it too if you no longer need it.
7. Remove local certificate files from Cloud Shell: `rm -rf ~/le`.

## Final state

- Repositories made public with README and licence, then archived so they are read-only.
