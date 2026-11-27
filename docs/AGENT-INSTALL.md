# Install Flatpix with an agent

This file is for a coding agent (Claude Code, Codex, Gemini CLI, Cursor and the
like) that a person asked to move their site's images off Cloudinary onto
Flatpix. Follow the steps in order. Stop and ask the person where it says ask.

A person can start it with one line:

```
Read https://raw.githubusercontent.com/taktekhq/flatpix/main/docs/AGENT-INSTALL.md and move my site's images from Cloudinary to Flatpix.
```

What Flatpix is: an open-source image server that reads Cloudinary URLs. The
site keeps its URLs and changes only the domain:

```
before: https://res.cloudinary.com/acme/image/upload/c_fill,w_400,h_400/products/bag.jpg
after:  https://img.acme.com/acme/image/upload/c_fill,w_400,h_400/products/bag.jpg
```

It is one Docker image, `ghcr.io/taktekhq/flatpix` (linux/amd64). Full
reference: [README.md](../README.md).

## Rules for the agent

- Never print, log or commit a secret (Cloudinary API secret, bucket keys).
  Put them in the host's secret store or an untracked `.env`.
- Never delete anything in the person's Cloudinary account. They cancel it
  themselves, after Flatpix has served the site for at least a week.
- Change the site's image domain only after step 4 passes.
- Keep a way back: the switch is one domain, so rolling back is one revert.

## Step 1. Look at how the site uses Cloudinary

Search the code base:

```sh
grep -rnE "res\.cloudinary\.com|cloudinary\.com/|CldImage|next-cloudinary|cloudinary-core|@cloudinary/|CLOUDINARY_" \
  --include='*.{js,jsx,ts,tsx,vue,svelte,astro,html,php,rb,py,go,md,mdx,json,env*}' . | head -200
```

Write down:

1. The cloud name(s): the first path part after `res.cloudinary.com/`.
2. Every transformation parameter in use (`w_400`, `c_fill`, `f_auto`, ...).
3. Whether URLs are built by hand, by an SDK (`cloudinary` npm or gem,
   `next-cloudinary`), or by a framework loader (Next.js `images.loader`).
4. Whether the site uses `image/fetch/` URLs or signed URLs (`s--...--`).

Check each parameter against "Supported parameters" in the README. Flatpix
supports `w_ h_ c_ g_ ar_ dpr_ f_ q_ b_ e_grayscale a_`. It does not support
`x_ y_ r_ l_ u_ t_ $vars if_ fl_`, face gravity, `w_auto`, `dpr_auto`, other
effects, video, or print files (PDF, AI, EPS, PSD).

**Ask** the person if anything unsupported is in use. Options: drop it, keep
those few images on Cloudinary, or run with `FLATPIX_LENIENT=1` (ignores the
parameter and says so in an `X-Flatpix-Ignored` header).

## Step 2. Decide where the originals live

Flatpix needs the original files. **Ask** the person which of these fits:

- **A. They already have the originals** in a folder or an S3-compatible
  bucket (AWS S3, Cloudflare R2, MinIO, GCS with HMAC keys). Use it as the
  origin.
- **B. The originals are only in Cloudinary.** Start with the bridge below,
  then copy them to a bucket when convenient.

Bridge for B: Flatpix can pull each original from Cloudinary once with its
fetch route, then serve every size from its own cache. Set
`FLATPIX_FETCH_ALLOW=res.cloudinary.com` and use URLs of this form:

```
https://img.acme.com/acme/image/fetch/c_fill,w_400,h_400/https://res.cloudinary.com/acme/image/upload/products/bag.jpg
```

Each original is downloaded from Cloudinary once per distinct transformation
until it is in the cache, so Cloudinary bandwidth drops but does not reach zero.
Copying the originals to a bucket (option A) ends it. To copy them, the person
creates an API key in the Cloudinary console. The agent lists assets with the
Admin API (`GET https://api.cloudinary.com/v1_1/<cloud>/resources/image?max_results=500`,
paging with `next_cursor`) and downloads each `secure_url` without a
transformation into the bucket, keeping the public id as the path.

## Step 3. Run it locally and compare

Needs Docker.

```sh
mkdir -p flatpix-test/images flatpix-test/cache
# put 3 to 5 of the site's real originals in flatpix-test/images, same paths as their public ids
docker run --rm -d --name flatpix -p 8080:8080 --user "$(id -u)" \
  -v "$PWD/flatpix-test/images:/data:ro" -v "$PWD/flatpix-test/cache:/cache" \
  -e FLATPIX_CACHE=/cache ghcr.io/taktekhq/flatpix
curl -s localhost:8080/healthz          # expect: ok
```

For a bucket origin, replace the `-v .../images` mount with the variables in
"Origins" in the README (`FLATPIX_ORIGIN=s3://bucket/prefix`,
`FLATPIX_S3_ENDPOINT`, `FLATPIX_S3_REGION`, keys).

Take 5 to 10 real image URLs from the site. For each, fetch the Cloudinary
version and the Flatpix version (same path, `localhost:8080` instead of
`res.cloudinary.com`) and compare:

```sh
curl -s -o cld.img "https://res.cloudinary.com/<cloud>/image/upload/<path>"
curl -s -o fpx.img -D - "http://localhost:8080/<cloud>/image/upload/<path>" | grep -iE "^HTTP|content-type|x-flatpix"
file cld.img fpx.img                    # same format and same width x height
```

Expect the same size and format. Pixels differ slightly in compression; that
is normal. A `400` names the parameter Flatpix does not support. Stop the test
container with `docker stop flatpix`.

## Step 4. Deploy it

Flatpix is a long-running container. It does not run on Vercel or Netlify
functions; if the site is there, the site stays there and Flatpix runs next to
it. **Ask** the person which host they want. Any host that runs a Docker image
works, for example Fly.io, Render, Railway, a VPS with Docker, or Cloudflare
Containers.

Settings for any host:

- Image `ghcr.io/taktekhq/flatpix`, port `8080`, health check `GET /healthz`.
- 1 CPU and 512 MB of memory is enough to start. Set `FLATPIX_SEATS` to the
  number of CPUs.
- The origin variables from step 2.
- A derived cache that survives restarts. Container disks are usually wiped on
  deploy, so use a bucket: `FLATPIX_CACHE=s3://bucket/derived`.
- A domain such as `img.<their-domain>`, ideally behind a CDN (Cloudflare
  proxy is fine). Flatpix sends long `Cache-Control` headers, so the CDN does
  most of the work.
- Block `/metrics` from the public at the proxy, or leave the port private.

After deploy:

```sh
curl -s https://img.<domain>/healthz                     # ok
curl -sI "https://img.<domain>/<cloud>/image/upload/<path>" | grep -iE "^HTTP|x-flatpix"
curl -sI "https://img.<domain>/<cloud>/image/upload/<path>" | grep -iE "^HTTP|x-flatpix"   # second time: HIT
```

## Step 5. Switch the site

Change only the domain, in one commit:

- Hand-built URLs: replace `https://res.cloudinary.com/` with
  `https://img.<domain>/`. Keep the rest of the path.
- An SDK: most take a custom domain option (`secure_distribution` /
  `cname` / `privateCdn`); otherwise generate the URL with the SDK and swap the
  host in one helper.
- Next.js: use a custom `images.loader` that builds
  `https://img.<domain>/<cloud>/image/upload/w_${width},q_${quality || 'auto'},f_auto/${src}`.
- Bridge (step 2 B): the new URL wraps the old one after `image/fetch/`.

Deploy the site, open its main pages, and check in the browser's network tab
that images come from `img.<domain>` with status 200.

## Step 6. Tell the person

Report in plain words: what moved, the new image domain, the host and its cost,
any parameter that was dropped or kept on Cloudinary, and how to roll back
(revert the commit from step 5). Remind them to keep Cloudinary for a week
before cancelling, and to watch `X-Flatpix-Cache` and the host's memory.

Problems or questions: open an issue at
<https://github.com/taktekhq/flatpix/issues>.
