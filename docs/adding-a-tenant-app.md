# Adding a tenant app

One registry entry, one build. The registry is embedded in the binary at compile
time (`src-tauri/src/tenant.rs`), so an entry that is not there does not exist as
far as the app is concerned.

## 1. Add the entry

In `tenants-registry.json`:

```json
{
  "id": "allama",
  "backend_url": "https://try.allama.online",
  "bundle_id": "com.dawwar.online.allama.try",
  "local_brand_path": "brands/allama",
  "description": "Allama trial platform",
  "appname": "العلّامة"
}
```

- `id` names the tenant in build logs and in `ALLAMA_TENANT`.
- `backend_url` is the site the app opens. It is baked into the shipped
  `moodle.config.json`, and the app allows no other site
  (`onlyallowlistedsites`).
- `bundle_id` is the Android application id. Two entries may not share one,
  and no segment may be a Java keyword: a tenant named `try` cannot have
  `com.dawwar.online.allama.try`, because `try` is a keyword in the generated
  Kotlin. The build fails on it before it compiles anything. This tenant is
  `com.dawwar.online.allama.trial`.
- `appname` is what the phone shows under the icon; `description` is the
  fallback when it is missing.
- `branding_api` is for a site that runs IOMAD and answers
  `local_iomad_get_company_branding`. Leave it out for a site that does not:
  the app then keeps the branding it ships with.

## 2. Build it

```
node scripts/build-tenants.mjs --only allama --platform android
```

The script rewrites `src-tauri/tauri.conf.json` for that tenant, passes
`ALLAMA_TENANT`, `ALLAMA_SITE_URL` and `ALLAMA_BUNDLE_ID` down to the build, and
restores the config afterwards even when the build fails.

`scripts/sync-frontend.mjs` reads those variables and writes the tenant's site
into `www/assets/moodle.config.json` — the application id, the name under the
icon, `siteurl`, `sitename` and the single allowed site. Without that step every
tenant build shipped the same site and opened the same platform.

## 3. What the build cannot decide

- **The site must exist before the app is installed.** `onlyallowlistedsites`
  with one entry means an app built for a domain that does not answer is an app
  that opens on an error page.
- **The Android application id is permanent.** A released bundle id cannot be
  reused for a different tenant: Play keeps it, and a phone treats the two as the
  same app.
