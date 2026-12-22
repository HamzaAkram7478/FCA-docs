# 5. DNS and the HTTPS certificate

## Goal

Give the load balancer a real hostname and a trusted certificate, so a front end served over HTTPS can call it.

## Why

Browsers block an HTTPS page from calling a plain-HTTP API (mixed content). Public certificates are not issued for bare IP addresses, so the back end needs a hostname with a certificate.

## Steps

### 5.1 DNS record

In DNSExit, add an **A record** for host `api` pointing to the load balancer's public IP. The full name is `api.bnodeapp.linkpc.net`. Check it:

```bash
nslookup api.bnodeapp.linkpc.net
```

![DNS A record](../images/10-dns-a-record.png)

### 5.2 Certificate with the DNS challenge

With two VMs behind one name, the HTTP challenge is unreliable because the validation request lands on only one VM. The **DNS challenge** avoids this. Run in Azure Cloud Shell (Bash):

```bash
python3 -m venv ~/le/venv
~/le/venv/bin/pip install certbot
~/le/venv/bin/certbot certonly --manual --preferred-challenges dns \
  -d api.bnodeapp.linkpc.net \
  --config-dir ~/le/config --work-dir ~/le/work --logs-dir ~/le/logs \
  --agree-tos -m <your-email> --no-eff-email
```

Certbot prints a TXT record name (`_acme-challenge.api...`) and a value. Add it in DNSExit, check it is visible with `https://dns.google/resolve?name=_acme-challenge.api.bnodeapp.linkpc.net&type=TXT`, then press Enter in Cloud Shell.

![Certificate issued](../images/11-certbot-success.png)

### 5.3 Copy the certificate to both VMs

The certificate and key are pushed to `/etc/ssl/fca/` on each VM with `az vm run-command invoke`. The private key file has permissions `600`. **The private key is never shown or committed.**

## Notes

- Let's Encrypt certificates last 90 days. Renewal means repeating 5.2 and 5.3, then `systemctl reload nginx`.
- Free shared domains such as `linkpc.net` share Let's Encrypt's per-domain rate limit with every other user of that domain. If issuance fails, the Azure DNS label (`<label>.westus2.cloudapp.azure.com`) is a fallback.
- After testing, remove the `_acme-challenge` TXT record.
