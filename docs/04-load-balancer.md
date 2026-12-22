# 4. Load balancer

## Goal

Put one public address in front of both app VMs, spread HTTPS traffic across them, and stop sending traffic to a VM that is down.

## What was built

Azure **Standard Load Balancer** `fca-lb` with one static public IP.

| Setting | Value |
|---|---|
| Backend pool | `app-vm-a`, `app-vm-b` |
| Health probe | TCP, port 443, 5 s interval |
| Load balancing rule | TCP 443 to backend port 443, session persistence None, TCP reset on |
| Outbound rule | All protocols, manual port allocation (1000 ports per instance), same backend pool |

Azure Load Balancer works at layer 4, so it **passes TLS through**. It cannot terminate HTTPS. That is why each VM runs nginx with the certificate (page 6).

## Steps

1. Load balancers, then `fca-lb`, then **Health probes**, then **Add**: name `probe-https-443`, TCP, port 443.
2. **Load balancing rules**, then **Add**: frontend IP, backend pool, TCP 443 to 443, the probe above.
3. **Outbound rules**, then **Add**: see the table. This restores outbound internet access for VMs without public IPs, which is needed for `apt` and updates.
4. Check **Metrics**, then **Health Probe Status**: both backends should show 100%.

## Screenshots

![Frontend IP configuration](../images/05-lb-frontend.png)

![Backend pool with both VMs](../images/06-lb-backend-pool.png)

![Health probe](../images/07-lb-health-probe.png)

![Load balancing rule on 443](../images/08-lb-rule-443.png)

![Outbound rule](../images/09-lb-outbound-rule.png)

## Notes

- If an old HTTP rule is no longer needed, delete it together with its probe.
- Because the VMs have no public IPs, the load balancer is their only way in and out.
