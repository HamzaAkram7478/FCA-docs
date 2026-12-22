# 6. nginx with TLS on each virtual machine

## Goal

Terminate HTTPS on each app virtual machine and forward plain HTTP to Express on `127.0.0.1:3000`.

## Steps (run on both virtual machines)

1. Install nginx:

   ```bash
   export DEBIAN_FRONTEND=noninteractive
   apt-get update -y
   apt-get install -y nginx openssl
   systemctl enable nginx
   ```

2. Install the site configuration from [`config/nginx-fca.conf`](../config/nginx-fca.conf) as `/etc/nginx/sites-available/fca`, then enable it:

   ```bash
   rm -f /etc/nginx/sites-enabled/default
   ln -sf /etc/nginx/sites-available/fca /etc/nginx/sites-enabled/fca
   nginx -t && systemctl restart nginx
   ```

3. Open TCP 443 in the app NSG (page 1) and add the load balancer rule and probe (page 4).

## What the config does

- Listens on 443 with the Let's Encrypt certificate.
- Adds an `X-Served-By` header with the virtual machine's host-name, which makes load balancing visible in tests.
- Proxies everything to Express and passes `X-Forwarded-*` headers.
- Does **not** add CORS headers, because Express handles CORS (page 7).

## Screenshots

![nginx and service status](../images/12-nginx-status.png)

![Certificate seen from outside](../images/13-openssl-certificate.png)

## Notes

- `ufw` is inactive on Azure's Ubuntu images. The NSG is the firewall here.
- A first `apt-get` failed because the VMs had no outbound internet access (page 9).
