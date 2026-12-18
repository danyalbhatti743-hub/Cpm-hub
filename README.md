# CPM1 HUB (with private Admin Dashboard)

Fan-made community site for Car Parking Multiplayer 1. Not affiliated with Olzhass Games.
The public site is still plain HTML/CSS/JS and needs no login. The owner manages content at **`/admin/`**.

```
index.html, css/, js/        public site (unchanged design)
js/data.js                   starter content, also the fallback if the API is unreachable
admin/                       dashboard (index.html, admin.css, admin.js)
netlify/functions/api.mjs    the whole backend: login, content, uploads, downloads
netlify.toml                 build settings, security headers, hides server files
package.json                 one dependency: @netlify/blobs (Netlify's free storage)
tools/hash-password.mjs      creates your password hash (run once on your computer)
```

## How it works
- **Content** (scripts, colors, updates, tutorials, links) is saved as JSON in **Netlify Blobs**, so it survives redeploys. The public site reads it from `/api/content`.
- **Uploads** (Lua files, images) are stored in Blobs and served publicly at `/uploads/<id>/<name>`. Downloads are served as attachments; images inline.
- **Login**: your password is never in the code. Only a salted scrypt *hash* lives in a Netlify environment variable. A correct login sets a signed, HttpOnly, SameSite=Strict cookie that lasts 8 hours. 5 wrong attempts lock that IP for 15 minutes. All changes also require a same-origin header, and the server validates every field (links must be https or your uploads; HEX codes are checked; only allowed file types are accepted).
- Once you save anything in the dashboard, **the dashboard content replaces `js/data.js`** on the public site. After that, edit through the dashboard, not `data.js`.

## Setup (about 10 minutes)

### 1. Make your password hash (on your computer)
Install Node.js LTS from nodejs.org if you don't have it, then in this folder run:
```
node tools/hash-password.mjs "type a long password here"
```
It prints two lines: `ADMIN_PASSWORD_HASH=...` and `SESSION_SECRET=...`. Keep that window open. The password needs 12+ characters.

### 2. Deploy from GitHub (recommended)
Netlify's drag-and-drop uploader does not install npm packages for functions, so use Git or the CLI.
1. Create a GitHub repository (private is fine) and upload everything in this folder.
2. In Netlify: **Add new site > Import an existing project > GitHub**, pick the repo.
3. Build command: leave empty. Publish directory: `.` (netlify.toml already sets this). Click **Deploy**.

Prefer the command line? Run `npm i -g netlify-cli`, `netlify login`, `netlify init`, then `netlify deploy --prod --build`.

### 3. Add the three environment variables
In Netlify open **Site configuration > Environment variables > Add a variable** and add:

| Key | Value |
|---|---|
| `ADMIN_USER` | the username you want (for example `owner`) |
| `ADMIN_PASSWORD_HASH` | the `scrypt....` value from step 1 |
| `SESSION_SECRET` | the random value from step 1 |

Tick "Contains secret values" if offered. Leave scopes on All (Functions must be included).

### 4. Redeploy
Environment variables only apply to new deploys: **Deploys > Trigger deploy > Deploy site**.

### 5. Sign in
Open `https://YOUR-SITE.netlify.app/admin/`. If you see "Admin setup needed", a variable is missing or you haven't redeployed yet.

## Using the dashboard
- **Scripts**: Add script, upload a file (up to 5 MB) or paste a full https link. Size fills in automatically; downloads are counted.
- **Car colors**: add brands, then colors with a picker or HEX code. RGB is calculated.
- **Updates**: title, date, label, text and an optional button link.
- **Tutorials**: paste a YouTube link (watch, youtu.be or Shorts). The thumbnail is automatic, or upload your own.
- **Social & site**: Discord, YouTube, Instagram, TikTok, store link, contact email and an optional home page hero image.
- **Media**: upload, copy links, and delete. Deleting a file that is in use asks for confirmation first.

## Good to know
- **Limits**: 5 MB per upload (Netlify functions accept about 6 MB per request). For larger files, host elsewhere and paste the https link into the script.
- **Free plan usage**: each public page view makes one small function call for content, and each download makes one. Check Netlify's current free-plan limits for functions and Blobs.
- **Backups**: content lives in Netlify, not in Git. There is no built-in export, so keep your own copy of important scripts.
- **No second factor**: use a long, unique password.
- **Change or reset the password**: run step 1 again, replace `ADMIN_PASSWORD_HASH` (you can keep `SESSION_SECRET`; a new hash already signs out old sessions), then redeploy.
- **Troubleshooting**: Netlify > Logs > Functions shows server errors. "Cannot reach the admin API" means the functions did not deploy (check you deployed via Git/CLI).

## Run locally
`npx netlify-cli dev` serves the site and functions on your computer. Put the three variables in a `.env` file (already git-ignored).
