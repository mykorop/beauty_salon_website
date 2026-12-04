---
name: hetzner-deploy
description: Put a built bookme.md website on Hetzner Webhosting and check it. Covers the SFTP access, the public_html folder it shares with the admin panels, the upload order, the .htaccess in public/, SSL, the https and www redirects, and DNS. Use for the upload step of a website release, and when someone asks where or how bookme.md is hosted («опублікуй сайт», «залий лендінг», «куди заливати сайт», «чому сайт віддає 404/403»).
---

# The bookme.md website on Hetzner Webhosting

When the ksoft plugin is installed, its `bookme-deploy-web` skill runs the whole release: the preflight, the go and the deploy log. This skill covers only the hosting: where the files go, how they get there and what to check. `docs/deployment.md` stays the source for the artifact, the approvals and the smoke list.

## Where

| Target | URL | Folder on the server | Deploy log env |
| --- | --- | --- | --- |
| production | https://bookme.md (www.bookme.md redirects to it) | `public_html` | `production` |

There is no dev or staging host for the website.

The hosting is Hetzner Webhosting S, product «BOOKME HOSTING» in konsoleH (konsoleh.hetzner.com), server `www33.your-server.de`. `public_html` is the document root of bookme.md. The admin panels live inside it, in `public_html/admin` (admin.bookme.md) and `public_html/admin-dev` (admin-dev.bookme.md). A website upload never deletes, renames or overwrites those two folders.

## Access

- SFTP on port 22, with your own SSH key. The public key goes into konsoleH › BOOKME HOSTING › (S)FTP/SSH › Public SFTP Keys. The SSH shell on port 222 does not accept the key; use SFTP only.
- The SFTP login is on the same konsoleH page (FTP Login). This repository is public, so the login is not written here. Keep it in your SSH config:

  ```
  Host bookme-hetzner
    HostName www33.your-server.de
    Port 22
    User <the FTP login from konsoleH>
    IdentityFile ~/.ssh/<your key>
    IdentitiesOnly yes
  ```

  The commands below use `bookme-hetzner`. If that alias is missing, ask the person for the login. Never ask for a password.
- Only the main konsoleH login, which belongs to the customer, can change SSL, document roots and orders.

## Upload

The person publishes the website. Claude prepares the files and the batch file, hands them over, and checks the result once the person says the files are live.

1. Get the artifact of the approved commit as `docs/deployment.md` says (the CI artifact `bookme-static-site`, or a local `npm run build` and `npm run package:site` on Node from `.nvmrc`). Extract it into an empty folder, `SITE` below. Check that `SITE` has `index.html`, `404.html`, `.htaccess` and `_astro/.htaccess`. Never publish `dist-consent-test/`.
2. Write a batch file outside the repository, with the real path in place of `<SITE>`. The fingerprinted `_astro/` files go first, so pages that are already open keep their styles and scripts while the new HTML arrives:

   ```
   cd public_html
   -mkdir _astro
   cd _astro
   lcd <SITE>/_astro
   put -R . .
   cd ..
   lcd <SITE>
   put -R . .
   ls -la
   ```

   The person runs it with `sftp -b <batch file> bookme-hetzner`. sftp stops at the first command that fails; the `-` before `mkdir` lets it go on when `_astro` already exists. Read the listing at the end: `admin` and `admin-dev` must still be there.
3. Keep the `put -R . .` form. `put -R <dir>` fails when `<dir>` does not exist on the server yet.
4. `put` never deletes. Old `_astro/` files stay, which `docs/deployment.md` asks for. A page or image removed from the site stays online too: delete it on the server by hand, and only that file.

## Check

- The smoke list in `docs/deployment.md` («Operator smoke check after deployment»): real pages 200, the missing page 404, the http and www redirects, gzip, cache headers, MIME types.
- With the plugin: `web-check.mjs live https://bookme.md --dist <SITE>`, without `--dir` (it looks for Angular's `src/environments`, which this repository does not have). It must say «Same bundle … yes». Without the plugin: `curl -s https://bookme.md/ | cmp - <SITE>/index.html` must print nothing.
- `curl -s -o /dev/null -w '%{http_code}\n' https://bookme.md/admin/` gives 403: the panels answer only on their own hosts.
- Open the three languages in a browser and watch the console and the network tab, as `docs/deployment.md` describes.

Then record the release (`bookme-deploy-web`, step 7).

## Roll back

Upload the artifact of the previously live commit the same way. The deploy log names that commit (`bookme-deploy-web` «Roll back»).

## Server settings

- `public/.htaccess` is copied into `dist/` by every build. It sets the 404 page with status 404, MIME types for `.woff2`, `.webmanifest` and `.svg`, the block on `bookme.md/admin` and `bookme.md/admin-dev`, the www to bookme.md redirect, an http to https fallback, gzip, and `no-cache` for pages and unversioned files. `public/_astro/.htaccess` caches fingerprinted assets for a year. The admin folders do not take these settings; they have their own `.htaccess` from the admin repository.
- SSL: one Let's Encrypt certificate covers bookme.md and www.bookme.md. It is set in konsoleH › bookme.md › SSL/HTTPS › SSL Accounts (Certificate: Let's Encrypt, then the refresh icon). The first one runs until 2027-03-04. Check with `echo | openssl s_client -connect bookme.md:443 -servername bookme.md 2>/dev/null | openssl x509 -noout -subject -issuer -enddate -ext subjectAltName`.
- HTTPS redirect: the switch on the same page is On. It answers before `.htaccess`, so http://www.bookme.md takes two redirects to https://bookme.md.
- DNS: the Hetzner zone `bookme.md` (Hetzner Console › DNS; konsoleH edits the same zone). `@` and `www` point to A 213.133.104.33 and AAAA 2a01:4f8:d0a:23b4::2. Mail (`mail`, MX, SPF) still points to TheHost until the mail moves; do not touch those records in a website release.
