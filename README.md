# Jadi Lab website

Static version of jadilab.org (formerly on Wix), ready for GitHub Pages.

## Files

| File | Page |
|---|---|
| `index.html` | Home |
| `people.html` | People (members and alumni) |
| `publications.html` | Publications |
| `funding.html` | Funding |
| `fun.html` | Fun (photo gallery) |
| `style.css` | Shared styles |
| `images/` | All images (fill this with `get-images.sh`, see step 1) |
| `CNAME` | Tells GitHub Pages to serve the site at jadilab.org |

## 1. Download the images (once)

The pages point to local copies in `images/`. While the Wix site is still live, run this
from inside this folder in Terminal:

```bash
bash get-images.sh
```

It downloads 23 images from Wix into `images/`. Do this before cancelling Wix.

## 2. Put it on GitHub

1. Create a new repository on GitHub (for example `jadilab-site`).
2. In Terminal, from this folder:
   ```bash
   git init
   git add .
   git commit -m "Port jadilab.org from Wix"
   git branch -M main
   git remote add origin https://github.com/<your-username>/jadilab-site.git
   git push -u origin main
   ```
3. On GitHub, open the repo → **Settings → Pages** → under "Build and deployment" choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
   After a minute the site is live at `https://<your-username>.github.io/jadilab-site/`.

## 3. Keep the jadilab.org address (optional)

The `CNAME` file already contains `www.jadilab.org`. At your domain registrar (or in Wix's
domain settings, if Wix holds the domain), change the DNS records:

- `www` → CNAME record pointing to `<your-username>.github.io`
- `jadilab.org` (apex, `@`) → A records pointing to GitHub Pages:
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

Then in **Settings → Pages**, enter `www.jadilab.org` as the custom domain and tick
**Enforce HTTPS** once it becomes available.

If you do **not** want to use the custom domain, delete the `CNAME` file.

## Editing

Everything is plain HTML — open a page in any text editor.

- **Add a lab member:** in `people.html`, copy an existing `<article class="person">…</article>`
  block, change the name, title lines and photo path, and put the photo in `images/people/`.
- **Add a paper:** in `publications.html`, copy a `<li>…</li>` line inside the right list.
- **Add a fun photo:** drop it in `images/fun/` and copy a line in `fun.html`.
