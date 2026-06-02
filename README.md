# graphvision-aasa

Static host for the GraphVision iOS app's Apple **app-site-association (AASA)** file,
which backs the Meta DAT universal-link registration callback.

- **File:** [`public/.well-known/apple-app-site-association`](public/.well-known/apple-app-site-association)
- **App identifier:** `263FKRHFQM.co.wildlifeai.graphvision` (`<TeamID>.<BundleID>`)
- **Claimed paths:** `/auth`, `/auth/*`
- **Target URL:** `https://dat.wildlifeai.co/.well-known/apple-app-site-association`

## Deploy

Deployed as a **Render static site** (free, always-on CDN). Render serves
`public/` at the site root, so the AASA is reachable at
`/.well-known/apple-app-site-association`. The custom domain `dat.wildlifeai.co`
is attached to the service.

`render.yaml` is a Render Blueprint that also pins the AASA `Content-Type` to
`application/json`; deploy it via **New → Blueprint** if you want those headers
applied (the Render API path used to create the service does not apply blueprint
headers).

## Verify

```sh
curl -sS -D - https://dat.wildlifeai.co/.well-known/apple-app-site-association | head
# expect: HTTP/2 200, valid JSON body, no redirect
```

Apple's `swcd` caches AASA, so allow time after the first deploy / reinstall the
app to refresh the association.
