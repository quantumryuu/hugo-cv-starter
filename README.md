# Your CV website (starter)

Make your own one-page CV website for free, without writing code.

- **All the text** (name, jobs, certifications…) lives in one file: `data/cv.yaml`.
- **Your photo** is one image file: `assets/img/avatar.jpg`.
- You change those files **in your web browser on GitHub**, and your website updates itself about a minute later.
- Design improvements arrive **automatically**. You never have to update anything yourself.

This guide walks you through:

1. [Create your own copy and put it online](#1-create-your-own-copy-and-put-it-online)
2. [Make it yours: name, photo, jobs](#2-make-it-yours-name-photo-jobs)
3. [Use your own web address, e.g. cv.yourname.com](#3-use-your-own-web-address-eg-cvyournamecom)
4. [Choose a different page layout](#4-choose-a-different-page-layout)
5. [How updates work](#5-how-updates-work)
6. [If something goes wrong](#6-if-something-goes-wrong)
7. [For developers](#7-for-developers)

---

## 1. Create your own copy and put it online

You need a free GitHub account. Sign up at <https://github.com> if you don't have one.

### Step 1: Copy this template

1. At the top of this page, click the green **Use this template** button, then **Create a new repository**.
2. **Repository name:** anything, e.g. `cv`.
3. Choose **Public**. Free GitHub Pages only works with public repositories.
4. Click **Create repository**.

You now have your own copy. **Everything from here on happens in your copy**, not on this page.

### Step 2: Turn on GitHub Pages

1. In your new repository, click **Settings** (top menu), then **Pages** (left menu).
2. Under **Build and deployment → Source**, choose **GitHub Actions**.

### Step 3: Publish for the first time

1. Click the **Actions** tab at the top. If you already see a failed run (red ✗) from when the copy was created, ignore it. It ran before Pages was turned on.
2. Click **Publish site** on the left, then the **Run workflow** button on the right, then the green **Run workflow** button.
3. Wait until the run shows a green ✓ (about 1 minute). Refresh the page if it doesn't change.
4. Go back to **Settings → Pages**. Your site's address is shown at the top, something like
   `https://your-username.github.io/cv/`.

🎉 Your site is online, showing the example person "Alex Example". Next, make it yours.

---

## 2. Make it yours: name, photo, jobs

> ⚠️ Your site is public. Replace **all** the example content (name, jobs, links) before you share the link.

Every change you save republishes your site automatically within about a minute. Watch for the green ✓ in the **Actions** tab.

### Changing text

1. In your repository, click the `data` folder, then `cv.yaml`.
2. Click the **pencil icon ✏️** (top right of the file) to edit.
3. Make your changes and click **Commit changes…**, then **Commit changes**.

The file has notes (lines starting with `#`) explaining every field. **The golden rules of `cv.yaml`:**

- **Indentation matters.** Use spaces, never tabs. Keep new lines lined up exactly like the ones around them.
- Lines starting with `#` are notes and are ignored.
- If a text contains a colon followed by a space (`: `), put it in quotes: `title: "Lead: Cloud Team"`.
- Easiest way to add a job or certificate: **copy an existing one**, paste it where you want it, and change the words.

Example, one job:

```yaml
      - title: Senior Cloud Engineer
        org: Example Corp
        dates: January 2024 - Current
        bullets:
          - First thing I did.
          - Second thing I did.
```

Optional extras for an item:
- `muted: true` greys it out (e.g. an expired certificate).
- `icon: microsoft` uses a different icon.
- `text: Some sentence` adds a paragraph instead of bullet points.

### Changing the photo

1. Prepare your photo and **name it `avatar.jpg`**. Any size works; it's cropped to a circle automatically. A square-ish photo with your face in the middle looks best.
2. In your repository, open the `assets` folder, then `img`.
3. Click **Add file → Upload files**, drag in your `avatar.jpg`, and click **Commit changes**. It replaces the example photo.

### Adding your CV as a PDF (the "Download CV" button)

1. Open the folder `static`, then `files`.
2. Click **Add file → Upload files**, upload your PDF (e.g. `My_CV.pdf`), and click **Commit changes**.
3. In `cv.yaml`, change the `cv:` line to the file name: `cv: /files/My_CV.pdf`.

The button only appears once this is filled in.

### Changing the browser-tab title and description

1. Open `config/_default/hugo.toml` and edit it with the pencil icon.
2. Change the text between the quotes after `title =` and `description =`.

### Adding a favicon (the little icon in the browser tab)

This one is optional.
1. Go to <https://realfavicongenerator.net>, upload a square image, and download the package.
2. Unzip it.
3. Upload these files into the `static` folder: `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png` and `site.webmanifest`.

They're picked up automatically.

---

## 3. Use your own web address, e.g. `cv.yourname.com`

This part is optional. You need a domain you already own (e.g. `yourname.com`) and access to the website where you bought it (GoDaddy, Namecheap, Papaki, Cloudflare, etc.).

### Step 1: Tell your domain where the site is

Log in where you bought the domain and find the **DNS settings** (sometimes called "DNS records" or "Manage DNS"). Add **one** new record:

| Type      | Name / Host | Value / Points to          |
| --------- | ----------- | -------------------------- |
| **CNAME** | `cv`        | `your-username.github.io`  |

- Replace `your-username` with your GitHub username.
- **Only the name, nothing after it.** Even though your site's address is `your-username.github.io/cv/`, the record must be just `your-username.github.io`: no `/cv/`, no `https://`. DNS can't hold a path. GitHub works out which repository to show from the custom domain you enter in Step 2.
- `cv` is the part before the dot. For `resume.yourname.com` you would write `resume`.
- If there is a "TTL" field, leave it on the default.

> **Using Cloudflare?** Set **Proxy status** to **DNS only** (grey cloud ☁️), not **Proxied** (orange cloud).
> While it's proxied, GitHub can't see the record. It shows "DNS check unsuccessful" and can't create the HTTPS certificate.
> You *can* switch the proxy on later, after **Enforce HTTPS** is ticked. If you do, set Cloudflare's **SSL/TLS** mode to **Full (strict)**, otherwise the page keeps reloading forever. For a CV site, leaving it on DNS only is simplest.

<details>
<summary>Using the main domain itself (e.g. <code>yourname.com</code>, nothing in front)?</summary>

Instead of the CNAME above, add these **four A records**, each with Name / Host `@`:

| Type | Name | Value             |
| ---- | ---- | ----------------- |
| A    | @    | `185.199.108.153` |
| A    | @    | `185.199.109.153` |
| A    | @    | `185.199.110.153` |
| A    | @    | `185.199.111.153` |

Then also add a CNAME with Name `www` pointing to `your-username.github.io`.
</details>

### Step 2: Tell GitHub about the address

1. In your repository, go to **Settings → Pages**.
2. Under **Custom domain**, type your address (e.g. `cv.yourname.com`) and click **Save**.
3. GitHub checks the DNS. A green "DNS check successful" can take **anywhere from a few minutes to 24 hours** after you added the record. That's normal; just come back later and click **Check again**. If you *corrected* a wrong record, GitHub may keep seeing the old one for 5–10 minutes.
4. When the check passes, tick **Enforce HTTPS**. If it's greyed out, GitHub is still preparing the security certificate; try again in an hour.
5. Go to the **Actions** tab, click **Publish site**, then **Run workflow**, so the site is rebuilt with the new address.

Your CV is now at `https://cv.yourname.com`.

---

## 4. Choose a different page layout

At the top of `data/cv.yaml` there is a line:

```yaml
layout: centered
```

Change `centered` to one of these and save:

| Layout     | What it looks like                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| `centered` | Round photo, name and links centred at the top; your CV below.                                         |
| `card`     | Your photo, links and "About me" in a box on the left; your jobs on the right. On phones they stack.  |
| `hero`     | A wide coloured banner across the top with your photo next to your name.                               |

**Banner picture for `hero`:**
1. Upload a wide image to `assets/img/` (e.g. `cover.jpg`).
2. In `cv.yaml`, remove the `# ` in front of the `cover:` line so it reads `  cover: img/cover.jpg`.

---

## 5. How updates work

The design of your site (the "theme") lives in a separate project, [hugo-cv-theme](https://github.com/quantumryuu/hugo-cv-theme). Your copy downloads the latest compatible version **every time it publishes**:

- whenever you save a change, and
- automatically **once a week**, even if you don't change anything.

**Your content is never touched by updates.** Updates only change how the page looks and works, never what it says.

Things to know:
- **Want an update right away?** Go to **Actions → Publish site → Run workflow**.
- **The weekly update pauses on inactive sites.** If you don't change anything for **60 days**, GitHub pauses the weekly run. Your site stays online; it just stops receiving design updates. To switch it back on, go to **Actions**, click **Publish site**, and click the **Enable workflow** button in the yellow notice. Any edit you save still publishes (with the latest design) even while the weekly run is paused.
- **Want to freeze the design** so it never changes?
  1. Open `.github/workflows/deploy.yml`.
  2. Change `THEME_VERSION: v1` to an exact version, e.g. `THEME_VERSION: v1.0.0`.

  The available versions are listed on the theme's [tags page](https://github.com/quantumryuu/hugo-cv-theme/tags).

---

## 6. If something goes wrong

**The Actions tab shows a red ✗ and the site didn't update.**
Your last change has a mistake, and the previous version of your site stays online, so nothing is broken for visitors.
1. Click the red run, then **build**, and look for the line starting with `ERROR`. Common ones:
   - `failed to load data: "…/data/cv.yaml:42:8"`: an indentation or quote mistake in `cv.yaml` around **line 42** (the first number). Compare that line's spacing with the lines around it.
   - `unknown layout "cards"`: a typo in the `layout:` line.
   - `photo "img/avatr.jpg" not found`: the file name in `cv.yaml` doesn't match the file you uploaded. Names are case-sensitive: `Avatar.JPG` ≠ `avatar.jpg`.
   - `Remote branch … not found` (in the **Get the theme** step): `THEME_VERSION` in `.github/workflows/deploy.yml` has a typo.
2. Fix the mistake the same way you edited it. Saving again triggers a new run.
3. If you're stuck, open `cv.yaml`, click **History**, and look at what changed in your last edit.

**GitHub says "DNS check unsuccessful" / "improperly configured" (InvalidDNSError).**
- Check the DNS record is exactly: type **CNAME**, name **`cv`**, value **`your-username.github.io`**. Nothing after `.io`: no `/cv/`, no `https://`, no repository name.
- **On Cloudflare:** the record must be **DNS only** (grey cloud), not **Proxied** (orange cloud).
- After fixing the record, wait 5–10 minutes and click **Check again**. New records can take up to 24 hours.

**My custom domain shows an error or "site not found".**
- Work through the DNS points just above.
- In **Settings → Pages**, make sure the custom domain is still filled in.

**On my custom domain the page has no colours or the photo is missing.**
The site was built before the custom domain was set, so it still points to the old address. Go to **Actions → Publish site → Run workflow** and wait for the green ✓.

**"Enforce HTTPS" is greyed out.**
GitHub creates the security certificate only after the DNS check passes. That usually takes a few minutes to an hour, so refresh the Settings → Pages page later. On Cloudflare, the record must be **DNS only** for this to work.

**I changed something but the site looks the same.**
Wait for the green ✓ in **Actions**, then refresh the page with `Ctrl + F5` (Windows) or `Cmd + Shift + R` (Mac).

**The page shows "Alex Example" or the grey placeholder photo.**
You still have example content. See [section 2](#2-make-it-yours-name-photo-jobs).

---

## 7. For developers

<details>
<summary>Local preview, structure, customisation</summary>

The site uses [Hugo](https://gohugo.io/) **0.158+** (standard edition is enough) with the [hugo-cv-theme](https://github.com/quantumryuu/hugo-cv-theme) theme. The theme is **not stored in this repository**. The workflow clones it into `themes/cv` at build time, and `themes/` is git-ignored.

**Local preview:**

```sh
git clone --depth 1 --branch v1 https://github.com/quantumryuu/hugo-cv-theme.git themes/cv
hugo server        # http://localhost:1313 with live reload
```

To refresh the local theme later: `git -C themes/cv pull`.

| Path                              | Purpose                                                           |
| --------------------------------- | ----------------------------------------------------------------- |
| `data/cv.yaml`                    | All content and the `layout` selector (field reference in the theme README) |
| `assets/img/`                     | Photo / cover. Hugo crops, resizes and converts them to WebP.     |
| `static/`                         | Served as-is: CV PDF, favicons, `site.webmanifest`                |
| `config/_default/hugo.toml`       | Title, description, `baseURL` (overridden in CI with the Pages URL) |
| `.github/workflows/deploy.yml`    | Build and deploy on push, weekly, or manually. `THEME_VERSION` picks the theme version. |

**Customising without forking the theme.** Hugo prefers site files over theme files, so you can override:
- **any partial or layout:** e.g. add your own `layouts/_partials/layouts/mine.html`, then set `layout: mine`
- **icons:** drop SVGs in `assets/icons/`
- **the stylesheet:** `assets/css/main.css` (overriding it stops CSS updates from the theme)

See the [theme README](https://github.com/quantumryuu/hugo-cv-theme#readme) for details.

**Other hosts (Netlify, Cloudflare Pages):**
- Build command: `git clone --depth 1 --branch v1 https://github.com/quantumryuu/hugo-cv-theme.git themes/cv && hugo --gc --minify`
- Output directory: `public`
- Environment variable: `HUGO_VERSION=0.161.1`
- Set `baseURL` in `hugo.toml` to your final address.
</details>
