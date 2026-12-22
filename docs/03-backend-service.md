# 3. Back-end service

## Goal

Run the Express app on both app virtual machines as a service that starts at boot and restarts on failure.

## What was built

- Code in `/opt/FCA-back-end`, started with `node index.js` as the user `FCA`.
- Managed by **systemd** as `FCA-back-end.service`. No pm2 or Docker is used on the app virtual machines, only Node.js and npm.
- Express listens on port **3000** on the virtual machine. It is reached through nginx (see page 6), not directly from the internet.

## Useful commands

```bash
systemctl status FCA-back-end
systemctl restart FCA-back-end
journalctl -u FCA-back-end -n 50 --no-pager
```

## Example unit file

See [`config/FCA-back-end.service.example`](../config/FCA-back-end.service.example). It is a typical example, and your VM's file may differ slightly.

## Notes

- Service names on Linux are case-sensitive: `FCA-back-end`, not `fca-back-end`.
- `.env` holds the database connection string and is readable only by the service user.
