# FCA-back-end

Node.js + Express API for the First Cloud App learning project. It runs on two Azure VMs behind a load balancer and uses Postgres.

The full story (network, load balancer, DNS, TLS, CORS, failover tests) is documented in **[FCA-docs](https://github.com/hamzaakram7478/FCA-docs)**.

## Run locally

```bash
npm install
cp .env.example .env      # then set a real DATABASE_URL
node index.js             # listens on port 3000
```

## Configuration

| Variable | Meaning |
|---|---|
| `DATABASE_URL` | Postgres connection string, for example `postgres://postgres:<your-password>@localhost:5432/appdb` |

`.env` is ignored by Git and must never be committed.

## CORS

Only the front end's origin is allowed:

```js
app.use(cors({ origin: 'https://black-sky-0df43e31e.3.azurestaticapps.net' }));
```

## Deployment

On each virtual machine the app runs as a systemd service (`FCA-back-end`) behind nginx, which terminates HTTPS. See the docs repository for the nginx and service configuration.

## Status

Learning project. The Azure resources have been deleted, so the live URLs no longer work.

## Licence

MIT
