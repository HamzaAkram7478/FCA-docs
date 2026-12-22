# 9. Troubleshooting: problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `apt-get install nginx` timed out on a virtual machine | The virtual machines had no public IPs, and a Standard load balancer gives back-end virtual machines no outbound internet by default | Added an **outbound rule** to `fca-lb` (page 4). A NAT gateway or a temporary public IP would also work |
| HTTPS page could not call the API | Mixed content: an HTTPS site cannot call plain HTTP | Host-name + certificate + nginx TLS (pages 5 and 6) |
| Certificate for two virtual machines behind one name | The HTTP challenge reaches only one virtual machine | Used the **DNS challenge** with cert-bot, then copied the certificate to both virtual machines |
| `ufw status` said inactive | Azure's Ubuntu images ship with `ufw` off | Nothing to fix: the Network Security Group (NSG) is the firewall. Do not enable `ufw` without allowing the SSH port first |
| `az network nic list-effective-nsg` said "Missing required field: -n" | The command needs the resource group and NIC name | `az network nic list-effective-nsg -g fca-rg -n <nic-name>` |
| `az ... --query` gave "invalid jmespath_type" | I replaced the JMESPath field names with my virtual machine names | Field names such as `nic:name` are labels, not placeholders to replace |
| Run command printed "Enable: not found" | I pasted the previous output into the script box instead of the script | Paste only the script text |
| Pasted command failed with `/dev/null~: Permission denied` | The terminal's bracketed-paste markers (`^[[200~` and `~`) were added to the command | `bind 'set enable-bracketed-paste off'` |
| `git`: "detected dubious ownership" | The repository folder belongs to another user than the one running `git` | Harmless for read-only checks. Run `git` as the owner, or add a `safe.directory` entry |
| Front end still called the old URL | `VITE_API_URL` is baked in at build time | Change the workflow value, push, wait for the green build, hard refresh |

## Security checks done before publishing

- Searched Git history for `.env` files, keys and passwords: only `.env.example` was ever committed.
- Confirmed `.gitignore` excludes `.env`, `*.pem`, `*.key` and `node_modules`.
- Screenshots were cropped and blacked out for subscription IDs, account details and IP addresses.
