# 8. Testing and fail-over

Run these from Azure Cloud Shell (Bash).

## 8.1 TLS check

```bash
curl -vI https://api.bnodeapp.linkpc.net/ 2>&1 | grep -iE "SSL connection|subject:|issuer:|expire date|SSL certificate verify|^< HTTP|x-served-by"
```

Expect `SSL certificate verify ok` and an `HTTP/... 200`.

![TLS check](../images/19-tls-check.png)

## 8.2 Load balancing

```bash
for i in $(seq 1 10); do curl -s -o /dev/null -D - https://api.bnodeapp.linkpc.net/ | grep -i x-served-by; sleep 1; done
```

Both virtual machines host-names appear.

![Both virtual machines answering](../images/20-load-balancing.png)

## 8.3 Fail-over

Stop nginx on one virtual machine, wait for the health probe, and test again:

```bash
az vm run-command invoke -g fca-rg -n app-vm-a --command-id RunShellScript \
  --scripts "systemctl stop nginx" --query "value[0].message" -o tsv
sleep 30
for i in $(seq 1 10); do curl -s -o /dev/null -D - https://api.bnodeapp.linkpc.net/ | grep -iE "^HTTP|x-served-by"; sleep 1; done
```

All requests return 200 from `app-vm-b`. Restore afterwards:

```bash
az vm run-command invoke -g fca-rg -n app-vm-a --command-id RunShellScript \
  --scripts "systemctl start nginx" --query "value[0].message" -o tsv
```

![Fail-over: only app-vm-b answers](../images/21-failover.png)

## 8.4 Service status on both virtual machines

```bash
for VM in app-vm-a app-vm-b; do
  echo "===== $VM ====="
  az vm run-command invoke -g fca-rg -n $VM --command-id RunShellScript \
    --scripts 'hostname; nginx -t 2>&1; echo nginx: $(systemctl is-active nginx); echo FCA-back-end: $(systemctl is-active FCA-back-end)' \
    --query "value[0].message" -o tsv
done
```

## 8.5 Certificate details as an outside client sees them

```bash
echo | openssl s_client -connect api.bnodeapp.linkpc.net:443 -servername api.bnodeapp.linkpc.net 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```
