# 7. CORS and the front end

## Goal

Allow only the Static Web App to call the API, then point the front end at the new HTTPS address.

## 7.1 Restrict CORS in Express

In `index.js`, change the open setting

```js
app.use(cors());
```

to

```js
app.use(cors({ origin: 'https://black-sky-0df43e31e.3.azurestaticapps.net' }));
```

Make the change in the repository, commit it, and update both virtual machines, then:

```bash
systemctl restart FCA-back-end
curl -si -H "Origin: https://black-sky-0df43e31e.3.azurestaticapps.net" http://127.0.0.1:3000/ | grep -i access-control-allow-origin
```

The header should name your Static Web App.

## 7.2 Point the front end at HTTPS

The React app reads `VITE_API_URL` at **build time** (`src/App.jsx`, with `http://localhost:3000` as the local fallback). In `.github/workflows/azure-static-web-apps-*.yml`, set:

```yaml
env:
  VITE_API_URL: https://api.bnodeapp.linkpc.net
```

Commit and push, then wait for the GitHub Actions run to turn green.

![Green GitHub Actions run](../images/14-github-actions-green.png)

## 7.3 Check in the browser

Open the site, press F12, and look at **Network** and **Console**: requests go to `https://api.bnodeapp.linkpc.net/...` with status 200, and there are no CORS or mixed-content errors.

![Site showing the serving machine's name](../images/15-site-working.png)

![Network tab, 200 on the API](../images/16-network-tab.png)

![Front-end certificate (Azure managed)](../images/17-front-end-certificate.png)

![Back-end certificate (Let's Encrypt)](../images/18-back-end-certificate.png)

## Notes

- The front end uses a Microsoft-managed certificate. The back end uses a Let's Encrypt certificate that I issued and installed myself.
- Because Vite embeds the variable at build time, changing it requires a new build, not just a browser refresh.
