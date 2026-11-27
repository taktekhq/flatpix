# Install Flatpix with an agent

This file is for a coding agent (Claude Code, Codex, Gemini CLI, Cursor and the
like) asked to move a site's images from Cloudinary to Flatpix. Follow the steps
in order. Inspect the repo first, interview the person before choosing a setup,
and stop to ask where it says ask.

A person can start it with one line:

```
Read https://raw.githubusercontent.com/taktekhq/flatpix/main/docs/AGENT-INSTALL.md and move my site's images from Cloudinary to Flatpix.
```

Flatpix is an open-source Go + libvips image server that reads Cloudinary URLs.
The site keeps its URL paths and changes only the domain:

```
before: https://res.cloudinary.com/acme/image/upload/c_fill,w_400,h_400/products/bag.jpg
after:  https://img.acme.com/acme/image/upload/c_fill,w_400,h_400/products/bag.jpg
```

It ships as one Docker image, `ghcr.io/taktekhq/flatpix` (`linux/amd64`). It
runs on any host that runs a Docker image (a VPS, Fly.io, Render, Railway,
Cloudflare Containers, Kubernetes, Coolify and so on) with any S3-compatible
bucket (AWS S3, Cloudflare R2, MinIO, Backblaze B2, DigitalOcean Spaces, GCS
with HMAC keys) or a local folder. It does not run on Vercel or Netlify
functions. Full reference: [README.md](../README.md).

## Rules for the agent

- Never print, log or commit a secret (Cloudinary API secret, bucket keys).
  Never ask the person to paste secrets into chat if the host has a secret
  store or CLI; have them enter secrets there directly, or put them in an
  untracked local `.env`.
- Never delete anything in the person's Cloudinary account. They cancel it
  themselves after Flatpix has served the site for at least a week.
- Tell the person the known gaps in Flatpix before deploying (listed in Step 2).
- Change the site's image domain only after Step 4 passes.
- Keep a clean rollback: make the domain switch in one commit so rolling back
  is one revert.

## Step 1. Inspect the repo first

Before asking questions, find out what you can from the code base so you only
ask what you cannot detect.

Search for Cloudinary usage:

```sh
grep -rnE "res\.cloudinary\.com|cloudinary\.com/|CldImage|next-cloudinary|cloudinary-core|@cloudinary/|CLOUDINARY_" \
  --include='*.{js,jsx,ts,tsx,vue,svelte,astro,html,php,rb,py,go,md,mdx,json,env*}' . | head -200
```

Also look at repo config files (`package.json`, `vercel.json`, `netlify.toml`,
`fly.toml`, `render.yaml`, `wrangler.toml`, `wrangler.jsonc`, `Dockerfile`,
`docker-compose.yml`, `k8s/`, `.env.example`, CI workflows) to see where the
site runs and what cloud storage is already wired up.

Write down:

1. Cloud name(s): the first path part after `res.cloudinary.com/`.
2. Every transformation parameter found in code (`w_400`, `c_fill`, `f_auto`,
   and so on).
3. How URLs are built: hand-built strings, an SDK (`cloudinary`,
   `next-cloudinary`), or a framework loader (such as Next.js `images.loader`).
4. Whether the repo uses `image/fetch/`, signed URLs (`s--...--`), video, or
   upload code (`cloudinary.uploader`, unsigned upload presets).
5. Which hosting and storage services appear in existing config files.

Check every parameter against "Supported parameters" in
[README.md](../README.md):

- Supported: `w_ h_ c_ g_ ar_ dpr_ f_ q_ b_ e_grayscale a_`.
- Not supported yet: `x_ y_ r_` (rounded corners), `l_ u_` (overlays), `t_`
  (named transformations), `$vars`, `if_`, `fl_`, face or object gravity,
  `w_auto`, `dpr_auto`, effects other than `e_grayscale`, animated GIF output
  (first frame only), signed URL checks, video, and print files (PDF, AI, EPS,
  PS, PSD).

## Step 2. Ask the user

Share a short summary of what you found in Step 1. Then tell the person these
known gaps in Flatpix upfront so they can decide if it fits:

- **No signed URL checks:** `s--...--` segments are ignored. Anyone who knows a
  public id can request any size or quality on a public server.
- **No automatic cache cleanup:** Flatpix never deletes files from
  `FLATPIX_CACHE`. Set a bucket lifecycle rule or cron job to expire old files.
- **S3 is only mock-tested so far:** The test suite ran S3 origin and cache
  against an in-memory mock, not live AWS, R2, MinIO or GCS yet. Test reads and
  cache writes carefully before switching production.
- **`linux/amd64` image only:** No `arm64` image is published yet.
- **`/metrics` has no auth:** Block `/metrics` at the proxy or CDN so it is not
  public.

Then **ask** the person only the questions you could not answer from the repo
(confirm anything you guessed):

1. **Where do the site and its code live?**
   - *Detect first:* Hosting config files (`vercel.json`, `netlify.toml`,
     `fly.toml`, `Dockerfile`, CI files).
   - *Why it matters:* Flatpix needs a container host. If the site runs on
     Vercel or Netlify functions, the site stays there and Flatpix runs next to
     it.
2. **Where do the original images live today, and how are new ones uploaded?**
   - *Detect first:* Upload endpoints or SDK calls (`cloudinary.uploader`,
     S3/R2 SDKs) in the repo.
   - *Why it matters:* Flatpix is read-only. Originals must live in a folder, an
     S3-compatible bucket, or temporarily behind a Cloudinary `/image/fetch/`
     bridge. Any user upload flow must also write originals there.
3. **Which host do you want for Flatpix, and what do you already pay for?**
   - *Detect first:* Existing VPS, Fly.io, Render, Railway, Cloudflare, Coolify
     or Kubernetes configs in the repo.
   - *Why it matters:* Reusing a host they already pay for avoids a new account
     and decides the deploy recipe in Step 4.
4. **Which bucket or folder should hold originals and the derived cache?**
   - *Detect first:* Existing S3, R2, B2, Spaces, MinIO or GCS env vars in
     `.env.example` or infra files.
   - *Why it matters:* Container disks usually wipe on redeploy, so most hosts
     need a bucket for `FLATPIX_CACHE` (separate prefix from originals, such as
     `originals/` and `derived/`).
5. **What domain will serve images (for example `img.example.com`), and is it
   behind Cloudflare or another CDN?**
   - *Detect first:* Domain names in config or DNS files.
   - *Why it matters:* Flatpix sets `Cache-Control` headers so a CDN handles
     repeat hits. Without a CDN, every unversioned bucket URL costs one `HEAD`
     request to the bucket to read the ETag.
6. **Roughly how many images and how much traffic does the site get?**
   - *Detect first:* Usually not in the repo.
   - *Why it matters:* Sets container CPU and RAM, `FLATPIX_SEATS`,
     `FLATPIX_SCRATCH_MB`, and whether a cache expiry rule is needed right away.
7. **Are Cloudinary URLs built only in code, or also stored in a database, CMS
   or emails?**
   - *Detect first:* URL helpers, SDKs, or static markdown files in the repo.
   - *Why it matters:* Code URLs swap in one place. Stored URLs may need a
     database migration or a rewrite rule.
8. **Do you rely on signed URLs, video, overlays, rounded corners, or other
   unsupported parameters?**
   - *Detect first:* Grep results from Step 1 (also ask about dynamic or CMS
     URLs not in code).
   - *Why it matters:* Unsupported items return `400` unless dropped, kept on
     Cloudinary, or ignored with `FLATPIX_LENIENT=1` (which adds
     `X-Flatpix-Ignored`).
9. **Who holds the bucket, host and Cloudinary credentials, and how should they
   be supplied?**
   - *Detect first:* Which services are needed based on answers 2 to 4.
   - *Why it matters:* Keep secrets out of chat. The person should set them in
     the host's secret store or an untracked `.env`.
10. **Do you want a staging domain or test run before switching production?**
    - *Detect first:* Staging branches or staging env files in the repo.
    - *Why it matters:* Lets you verify real S3/R2 behavior and visual parity
      with zero risk to live visitors.

Wait for the person's answers before continuing.

## Step 3. Set up originals and run a local parity test

### Prepare the origin

Pick the path matching question 2:

- **A. Originals are already in a folder or S3-compatible bucket.** Use it
  directly as `FLATPIX_ORIGIN`.
- **B. Originals are only in Cloudinary, and they want a clean break.** Have
  the person create a read-only Cloudinary API key. List assets with the Admin
  API (`GET https://api.cloudinary.com/v1_1/<cloud>/resources/image?max_results=500`,
  paging with `next_cursor`) and copy each original `secure_url` (without
  transformations) into the bucket or folder, keeping the public id as the
  path.
- **C. Originals are only in Cloudinary, and they want a fast temporary bridge.**
  Set `FLATPIX_FETCH_ALLOW=res.cloudinary.com` and wrap URLs through
  `image/fetch/`:
  ```
  https://img.acme.com/acme/image/fetch/c_fill,w_400,h_400/https://res.cloudinary.com/acme/image/upload/products/bag.jpg
  ```
  Each original is pulled from Cloudinary once per unique transform until it is
  cached in `FLATPIX_CACHE`. Move to option B later to stop Cloudinary
  bandwidth completely.

### Test locally against real URLs

Needs Docker (`linux/amd64`). Start Flatpix against a local test folder:

```sh
mkdir -p flatpix-test/images flatpix-test/cache
# Copy 3 to 5 real originals into flatpix-test/images using their public id paths.
docker run --rm -d --name flatpix -p 8080:8080 --user "$(id -u)" \
  -v "$PWD/flatpix-test/images:/data:ro" -v "$PWD/flatpix-test/cache:/cache" \
  -e FLATPIX_CACHE=/cache ghcr.io/taktekhq/flatpix
curl -s localhost:8080/healthz          # expect: ok
```

If testing directly against their S3-compatible bucket, replace the `-v` mounts
with the bucket variables from Step 4.

Pick 5 to 10 real image URLs from the site. Fetch each from Cloudinary and from
local Flatpix and compare:

```sh
curl -s -o cld.img "https://res.cloudinary.com/<cloud>/image/upload/<path>"
curl -s -o fpx.img -D - "http://localhost:8080/<cloud>/image/upload/<path>" | grep -iE "^HTTP|content-type|x-flatpix"
file cld.img fpx.img                    # expect same format and width x height
```

Expect the same dimensions and format. Small compression differences are normal.
A `400` names the unsupported parameter. Run the same request a second time and
confirm `X-Flatpix-Cache: HIT`. Stop the test container with
`docker stop flatpix`.

## Step 4. Deploy Flatpix

### Common settings for every host

- **Image:** `ghcr.io/taktekhq/flatpix` (`linux/amd64`).
- **Port and health check:** Port `8080` (`FLATPIX_LISTEN=:8080`), health check
  `GET /healthz` (returns `ok`).
- **Sizing:** Start with 1 CPU and 512 MB RAM for a small site; bump to 2+ CPUs
  and 1 to 2 GB RAM for heavier traffic or large originals. Set `FLATPIX_SEATS`
  to the CPU count (defaults to CPU count). Adjust `FLATPIX_SCRATCH_MB`
  (default `2048`) if container `/tmp` space is small.
- **Optional flags from [internal/config/config.go](../internal/config/config.go):**
  `FLATPIX_LENIENT=1` (ignore unsupported params), `FLATPIX_LOG=json` (JSON
  logs), `FLATPIX_CLOUDS=a=s3://bucket-a,b=/data/b` (per-cloud origins),
  `FLATPIX_ISOLATE=1` (render in killable child processes).
- **CDN and security:** Put `img.<domain>` behind Cloudflare or another CDN if
  possible. Block `/metrics` at the proxy or CDN.

### Storage configuration (pick one)

**Local folder (single VPS with persistent disk only):**

- Mount originals read-only at `/data` and cache read-write at `/cache`.
- The container runs as non-root user `flatpix` (uid `10001`), so match folder
  ownership or pass `--user "$(id -u)"`.
- Env vars:
  ```env
  FLATPIX_ORIGIN=/data
  FLATPIX_CACHE=/cache
  ```
- Add a host cron job to prune old cache files (for example `find /path/to/cache -type f -mtime +90 -delete`).

**S3-compatible bucket (AWS S3, Cloudflare R2, MinIO, Backblaze B2, DigitalOcean
Spaces, GCS with HMAC keys):**

- Put `FLATPIX_S3_ACCESS_KEY` and `FLATPIX_S3_SECRET_KEY` (or
  `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`) in the host's secret store.
- Env vars:
  ```env
  FLATPIX_ORIGIN=s3://<bucket>/originals
  FLATPIX_CACHE=s3://<bucket>/derived
  FLATPIX_S3_ENDPOINT=https://<endpoint>   # omit for AWS S3; R2 is https://<account>.r2.cloudflarestorage.com; GCS HMAC is https://storage.googleapis.com
  FLATPIX_S3_REGION=auto                   # "auto" for R2, or the bucket's region
  ```
- Set a bucket lifecycle rule on `derived/` to expire old cached files if you
  want bounded storage growth.

### Host recipe (branch by answer 3)

**1. VPS with Docker + reverse proxy (Caddy or Nginx)**

- Confirm the VPS is `amd64` (`uname -m` prints `x86_64`).
- Bind Flatpix to localhost only so port `8080` and `/metrics` are not public:
  ```yaml
  services:
    flatpix:
      image: ghcr.io/taktekhq/flatpix
      restart: unless-stopped
      ports:
        - "127.0.0.1:8080:8080"
      env_file: .env
  ```
- Put non-root secrets in an untracked `.env` (`chmod 600 .env`). Add `volumes:`
  if using a local folder origin or cache.
- In Caddy or Nginx, terminate TLS for `img.<domain>`, block `/metrics` (return
  `403` or `404`), and proxy everything else to `127.0.0.1:8080`.

**2. Fly.io**

- Use an `amd64` machine running `ghcr.io/taktekhq/flatpix` on internal port
  `8080` with an HTTP health check on `/healthz`.
- Set bucket keys with `fly secrets set` and non-secret `FLATPIX_*` vars in
  `fly.toml`.
- Use a bucket for `FLATPIX_CACHE` (container disk is wiped on deploy; only use
  a Fly volume if pinned to one machine).
- Block `/metrics` at Cloudflare/CDN in front (or check the host's docs for
  current `fly.toml` routing and health check syntax).

**3. Render, Railway, or Coolify**

- Create a web service from Docker image `ghcr.io/taktekhq/flatpix`, port
  `8080`, health check `/healthz`.
- Add `FLATPIX_*` env vars and S3 keys in the platform's environment/secrets UI.
- Use an S3-compatible bucket for `FLATPIX_CACHE` so cached renders survive
  redeploys.
- Put Cloudflare or the platform's proxy in front and block `/metrics`. Check
  the host's docs for exact custom domain, `amd64` runtime, and path-blocking
  settings.

**4. Cloudflare Containers**

- Good fit when the person already uses Cloudflare DNS and R2.
- Configure a Worker + Durable Object binding with `@cloudflare/containers`
  pointing to `ghcr.io/taktekhq/flatpix` on `defaultPort = 8080`.
- Use R2 for both `FLATPIX_ORIGIN` and `FLATPIX_CACHE` because container disks
  are ephemeral. Store R2 keys via Wrangler secrets (`wrangler secret put`).
- Return `403` for `/metrics` inside the Worker's `fetch` handler before
  forwarding requests to the container.
- Check the host's docs for the current `wrangler.jsonc` container syntax,
  registry pull support, and memory tiers.

**5. Kubernetes**

- Deploy `ghcr.io/taktekhq/flatpix` with `nodeSelector: kubernetes.io/arch: amd64`,
  `containerPort: 8080`, and HTTP `readinessProbe` / `livenessProbe` on
  `/healthz`.
- Put S3 keys in a Kubernetes `Secret` and other `FLATPIX_*` vars in a
  `ConfigMap`.
- Use an S3-compatible bucket for `FLATPIX_CACHE` so pods stay stateless.
- Expose via `Ingress` or `Gateway` and block `/metrics` publicly (scrape it
  inside the cluster only). Check the host's docs or your ingress controller
  docs for exact path-blocking rules.

### Verify the live deployment

Run these checks against the live (or staging) domain before touching the site:

```sh
curl -s https://img.<domain>/healthz                                           # expect: ok
curl -sI https://img.<domain>/metrics | head -1                                # expect: 403 or 404
curl -sI "https://img.<domain>/<cloud>/image/upload/<path>" | grep -iE "^HTTP|x-flatpix|cache-control"
curl -sI "https://img.<domain>/<cloud>/image/upload/<path>" | grep -iE "^HTTP|x-flatpix|cache-control"  # expect: HIT on second call
```

If using an S3-compatible bucket, confirm the derived object appeared under the
cache prefix and a second request returns `X-Flatpix-Cache: HIT`.

## Step 5. Switch the site

If the person asked for staging first, point only the staging environment to
`img.<domain>` and verify it before changing production.

Change only the image domain, in one commit:

- **Hand-built URLs:** Replace `https://res.cloudinary.com/` with
  `https://img.<domain>/`. Keep the rest of the path.
- **Cloudinary SDK:** Use the SDK's custom domain option (`secure_distribution`,
  `cname`, or `privateCdn`), or generate the URL and swap the host in one
  helper.
- **Next.js:** Use a custom `images.loader` that returns
  `https://img.<domain>/<cloud>/image/upload/w_${width},q_${quality || 'auto'},f_auto/${src}`.
- **Database or CMS URLs:** Update them in a reversible migration or rewrite
  the host at render time in one place.
- **Bridge (Step 3 C):** Wrap the old URL after `/{cloud}/image/fetch/`.

Deploy the site, open its key pages, and check the browser network tab: images
should load from `img.<domain>` with status `200` and no broken layouts.

## Step 6. Tell the person

Give a short, plain report covering:

- What moved and what (if anything) stayed on Cloudinary.
- The new image domain, host, storage bucket/folder, and expected cost.
- Every parameter that was dropped, kept on Cloudinary, or handled via
  `FLATPIX_LENIENT=1`.
- Reminders on known gaps: `/metrics` protection, bucket lifecycle rule or cron
  for `FLATPIX_CACHE`, and no signed URL enforcement yet.
- How to roll back: revert the single commit from Step 5.
- Remind them to keep Cloudinary active for at least a week before cancelling,
  and to watch `X-Flatpix-Cache`, error logs, and host memory.

Problems or questions: open an issue at
<https://github.com/taktekhq/flatpix/issues>.
