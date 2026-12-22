# Dr Rangaswamy D — personal academic website

This folder is a complete website. It belongs to whoever hosts it, and needs no one else's account. Setting it up takes about 20 minutes, once. After that, every change is made through simple forms.

Everything is free: GitHub hosts the site, and Pages CMS provides the editing forms.

---

## Part 1 — Put the website online (once)

### 1. Create your own GitHub account

1. Go to **github.com/signup** and sign up with your own email address.
2. Choose your username with care, because it becomes your web address.
   For example, the username `drrangaswamy` gives the address **https://drrangaswamy.github.io**.

### 2. Create the website's repository

1. When signed in, click **+** (top right) → **New repository**.
2. **Repository name:** type your username followed by `.github.io`, exactly.
   For example: `drrangaswamy.github.io`
3. Choose **Public**, tick **Add a README file**, and click **Create repository**.

### 3. Upload the website files

1. Unzip `rangaswamy-website.zip` on your computer.
2. In the repository, click **Add file** → **Upload files**.
3. Drag in **everything inside the unzipped folder**: `index.html`, `robots.txt`, `README.md`, `editor-settings.txt`, and the folders **data** and **media**. Use Chrome or Edge so the folders upload too.
4. Click **Commit changes**.

### 4. Add the editor settings file

Computers hide files whose names begin with a dot, so you create this one directly on GitHub.

1. Click **Add file** → **Create new file**.
2. For the name, type exactly: `.pages.yml`
3. Open `editor-settings.txt` (it was in the zip). Copy all of its text and paste it into the large box.
4. Click **Commit changes**.

### 5. Switch the website on

1. In the repository, click **Settings** → **Pages** (left menu).
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then **Branch** to *main* and the folder to */ (root)*. Click **Save**.
3. After 1–2 minutes, your site is live at `https://YOUR-USERNAME.github.io`.

---

## Part 2 — Editing your website (any time)

1. Go to **app.pagescms.org** and click **Sign in with GitHub**.
2. The first time, GitHub asks you to approve Pages CMS. Approve it for your `….github.io` repository.
3. Open the repository. The menu on the left lists every part of the site:

| Menu item | What it changes |
|---|---|
| **Profile and contact** | Name, position, introduction, main photo, email, teaching and research areas, Ph.D. scholar count |
| **Gallery photos** | The sliding photos at the top. Add a photo, a caption and when it was taken. The first photo in the list is shown first. |
| **Latest** | The four or more highlight cards near the top of the page |
| **Publications** | All journal articles, books, chapters and proceedings |
| **Conference papers** | International and national/state presentations |
| **Invited lectures, Research and supervision, Administration, Professional development, Events co-ordinated** | The matching sections of the page |

- **To add** something, click **Add an entry** at the end of a list, fill it in, and click **Save**.
- **To change or remove** an entry, edit it or click its delete button, then click **Save**.
- Use the drag handles to change the order. Publications and talks are sorted by year automatically.

Each save updates the live website within a minute or two. Refresh the page to see the change.

---

## Part 3 — Being found on Google

1. Go to **search.google.com/search-console** and sign in with a Google account.
2. Add a property using the **URL prefix** option, and type your site address.
3. To verify, choose **HTML file**. Download Google's file, then upload it to your repository (**Add file → Upload files**).
4. Back in Search Console, click **Verify**. Then type your address in the top search bar and click **Request indexing**.

New sites usually appear in Google within a few days to a few weeks. Linking to the site from your KSLU faculty page and your Google Scholar profile helps it appear sooner.

*Optional:* to use your own domain name (for example, `rangaswamy.in`), buy one from any registrar, then enter it under **Settings → Pages → Custom domain**.

---

## Good to know

- Opening `index.html` directly from your computer shows an error, because the page loads its content from the `data` folder. It works normally once it is online.
- Every change is saved in the repository's history. A mistake can always be undone from the **History** of the changed file on GitHub.
- Photos are stored in the `media` folder. Large phone photos work, but photos under 2 MB load faster for visitors.
