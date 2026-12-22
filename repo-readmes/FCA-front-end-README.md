# FCA-front-end

React (Vite) front end for the First Cloud App learning project, deployed to **Azure Static Web Apps** with GitHub Actions.

It calls a back-end API over HTTPS. The full story (network, load balancer, DNS, TLS, CORS) is documented in **[FCA-docs](https://github.com/<hamzaakram7478>/FCA-docs)**.

## Run locally

```bash
npm install
cp .env.example .env     # VITE_API_URL=http://localhost:3000
npm run dev
```

## Configuration

| Variable | Meaning |
|---|---|
| `VITE_API_URL` | Base URL of the back-end API. Read at **build time**. In production it is set in the GitHub Actions workflow to `https://api.bnodeapp.linkpc.net` |

## Deployment

Pushing to the main branch triggers `.github/workflows/azure-static-web-apps-*.yml`. The deployment token is stored as a GitHub secret and is not in the repository.

## Status

Learning project. The Azure resources have been deleted, so the live URLs no longer work.

## Licence

MIT
